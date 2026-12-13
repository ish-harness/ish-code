---
id: sandboxing-and-safety
title: Sandboxing and Permissions
slug: /coding-cli/sandboxing-and-safety
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Sandboxing and Permissions

Coding agents can apply file-operation rules and mask values that the
application has registered. These controls do not turn an ordinary shell
command into a filesystem or network sandbox.

## CLI permission modes

Choose a permission mode when starting `ish-code code` or `ish-code run`:

```bash
ish-code code --workspace ./repo --mode ask
```

- **`ask`**: Prompts before mutating files or running shell commands.
- **`readonly`**: Permits reading and inspecting files only.
- **`auto`**: Executes workspace-scoped operations without interactive prompts.

In a headless `ask` run, mutations are declined because no terminal reviewer
can approve them.

## Workspace file tools

- `read_file`, `write_file`, `edit_file`, `delete_file`, `list_dir`, `glob`
  and `grep` resolve paths inside the configured workspace root.
- The ordinary `execute` tool only sets the working directory and limits the
  run. The process can still read other host files and use the network.
- For stronger isolation use a kernel sandbox (`KernelSandbox` in Python). For
  untrusted code, use a container or VM with a minimal filesystem.

## Network and secrets

### Hostname decisions

| SDK | Call |
| --- | --- |
| TypeScript | `SecurityClient.checkDomain` |
| Go, C# | `Client.SecurityCheckDomain` |
| Java | `ops().securityCheckDomain` |
| Rust | `check_network_domain` |

- The result is a hostname allowlist decision, not an egress boundary.
- It does not intercept requests, resolve DNS, constrain redirects or filter
  traffic. Ports are not part of the decision.
- The Python SDK has no typed `NetworkPolicy`; do not import one.

### Secret masking

- `SecretMasker` (Python, TypeScript) and the security masker handle
  (`SecurityMaskerCreateHandle` in Go, C# and Java) redact values that the
  application registered.
- They do not discover secrets automatically.

### `web.fetch_page`

The Rust-managed `web.fetch_page` operation is a separate HTTP path:

- It resolves and pins each destination.
- It rejects non-public addresses by default.
- It disables automatic redirects and validates every redirect target.
- It has no configurable public-host allowlist and does not constrain shell
  traffic.

When untrusted code needs restricted network access, enforce egress at the
container or VM boundary and block direct connections around the gateway.

## Programmatic safety controls across SDKs

Combine `PermissionsManager`, secret masking and the Rust-backed hostname
decision where your SDK exposes it. A hostname decision alone does not secure
outbound traffic.

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish import PermissionRule, PermissionsManager, SecretMasker

permissions = PermissionsManager(
    rules=[PermissionRule(paths=[".env*", "secrets/**"], operations=["read", "write"], mode="deny")],
    default_mode="allow",
)
masker = SecretMasker()
masker.register(secret="ghp_example_token", provenance="env")

print("Read .env allowed:", permissions.check(operation="read", path=".env"))
print("Masked:", masker.mask(text="Authorization: Bearer ghp_example_token"))
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, PermissionsManager, SecretMasker, SecurityClient } from "ish-harness";

const client = new IshClient();
const permissions = new PermissionsManager(
  client,
  { rules: [{ paths: [".env*", "secrets/**"], operations: ["read", "write"], mode: "deny" }], defaultMode: "allow" },
);
const security = new SecurityClient(client);
const masker = new SecretMasker(client, { knownSecrets: ["ghp_example_token"] });

try {
  console.log("Read .env allowed:", permissions.check({ operation: "read", path: ".env" }));
  console.log(
    "Domain allowed (decision only):",
    security.checkDomain({ url: "https://api.github.com/repos/org/app", allowedDomains: ["api.github.com"], defaultAllow: false }),
  );
  console.log("Masked:", masker.mask({ text: "Authorization: Bearer ghp_example_token" }));
} finally {
  masker.close();
  permissions.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{check_network_domain, PermissionRule, PermissionsManager, SecretMasker};

fn main() {
    let permissions = PermissionsManager::new(
        vec![PermissionRule {
            paths: vec![".env*".into(), "secrets/**".into()],
            operations: vec!["read".into(), "write".into()],
            mode: "deny".into(),
        }],
        "allow",
    );
    let domain_allowed = check_network_domain(
        "https://api.github.com/repos/org/app",
        &["api.github.com".to_string()],
        false,
    );
    let masker = SecretMasker::new(vec!["ghp_example_token".to_string()]);

    println!("Read .env allowed: {}", permissions.check("read", ".env"));
    println!("Domain allowed: {domain_allowed}");
    println!("Masked: {}", masker.mask("Authorization: Bearer ghp_example_token"));
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"fmt"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.NewClient("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	permissions, err := ish.NewPermissionsManager(c, ish.PermissionsCreateRequest{
		Rules: []ish.PermissionRule{
			{Paths: []string{".env*", "secrets/**"}, Operations: []string{"read", "write"}, Mode: new("deny")},
		},
		DefaultMode: new("allow"),
	})
	if err != nil {
		panic(err)
	}
	defer permissions.Close()

	masker, err := ish.NewSecretMasker(c, ish.SecurityMaskerCreateRequest{
		KnownSecrets:   []string{"ghp_example_token"},
		DefaultTtlSecs: new(3600.0),
	})
	if err != nil {
		panic(err)
	}
	defer masker.Close()

	security := ish.NewSecurityClient(c)
	allowed, _ := permissions.Check(ish.PermissionsCheckRequest{Operation: new("read"), Path: new(".env")})
	domainAllowed, _ := security.CheckDomain(ish.SecurityCheckDomainRequest{
		Url:            new("https://api.github.com/repos/org/app"),
		AllowedDomains: []string{"api.github.com"},
		DefaultAllow:   new(false),
	})
	masked, _ := masker.Mask(ish.SecurityMaskerMaskRequest{Text: new("Authorization: Bearer ghp_example_token"), Provenance: new("cli")})
	fmt.Println("Read .env allowed:", allowed, "Domain allowed:", domainAllowed, "Masked:", masked)
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();
using var permissions = new PermissionsManager(client, new PermissionsCreateRequest
{
    DefaultMode = "allow",
    Rules = [new PermissionRule { Paths = [".env*", "secrets/**"], Operations = ["read", "write"], Mode = "deny" }]
});
var masker = client.SecurityMaskerCreate(new SecurityMaskerCreateRequest { KnownSecrets = ["ghp_example_token"] });

var readEnv = permissions.Check(new PermissionsCheckRequest { Operation = "read", Path = ".env" });
var domain = client.SecurityCheckDomain(new SecurityCheckDomainRequest
{
    Url = "https://api.github.com/repos/org/app",
    AllowedDomains = ["api.github.com"],
    DefaultAllow = false
});
var masked = client.SecurityMaskerMask(new SecurityMaskerMaskRequest { Handle = masker.Handle, Text = "Authorization: Bearer ghp_example_token" });

Console.WriteLine("Read .env allowed: " + readEnv);
Console.WriteLine("Domain allowed: " + domain.Allowed);
Console.WriteLine("Masked: " + masked.Text);

client.HandleClose(new HandleCloseRequest { Handle = masker.Handle });
```

</TabItem>
<TabItem value="java" label="Java">

```java
import io.github.ishharness.*;
import java.util.List;

public class SafetyControlsExample {
  // The masker's Rust handle, released on close.
  record MaskerHandle(IshClient client, String handle) implements AutoCloseable {
    @Override
    public void close() {
      client.handleClose(HandleCloseRequest.builder().handle(handle).build());
    }
  }

  public static void main(String[] args) {
    try (var client = new IshClient();
        var permissions =
            new PermissionsManager(
                client,
                PermissionsCreateRequest.builder()
                    .defaultMode("allow")
                    .rules(
                        List.of(
                            PermissionRule.builder()
                                .paths(List.of(".env*", "secrets/**"))
                                .operations(List.of("read", "write"))
                                .mode("deny")
                                .build()))
                    .build());
        var masker =
            new MaskerHandle(
                client,
                client
                    .securityMaskerCreate(
                        SecurityMaskerCreateRequest.builder().knownSecrets(List.of("ghp_example_token")).build())
                    .handle())) {
      System.out.println("Read .env allowed: "
          + permissions.check(PermissionsCheckRequest.builder().operation("read").path(".env").build()));
      System.out.println("Domain allowed: "
          + client.securityCheckDomain(SecurityCheckDomainRequest.builder()
                  .url("https://api.github.com/repos/org/app")
                  .allowedDomains(List.of("api.github.com"))
                  .defaultAllow(false)
                  .build())
              .allowed());
      System.out.println("Masked: "
          + client.securityMaskerMask(SecurityMaskerMaskRequest.builder()
                  .handle(masker.handle).text("Authorization: Bearer ghp_example_token").build())
              .text());
    }
  }
}
```

</TabItem>
</Tabs>
