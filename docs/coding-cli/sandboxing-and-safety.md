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
- For stronger isolation create the `Sandbox` with `kernel_isolation` set
  (`SandboxCreateRequest`, in every SDK). For untrusted code, use a container
  or VM with a minimal filesystem.

## Network and secrets

### Hostname decisions

| SDK | Call |
| --- | --- |
| Python | `IshClient.security_check_domain` |
| TypeScript | `IshClient.securityCheckDomain` |
| Rust | `IshClient::security_check_domain` |
| Go, C# | `IshClient.SecurityCheckDomain` |
| Java | `IshClient.securityCheckDomain` |

- The result is a hostname allowlist decision, not an egress boundary.
- It does not intercept requests, resolve DNS, constrain redirects or filter
  traffic. Ports are not part of the decision.

### Secret masking

- `SecretMasker` (in every SDK) redacts values that the application
  registered with `register`.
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
from ish import (
    ClientOptions, IshClient, PermissionRule, PermissionsCheckRequest, PermissionsCreateRequest, PermissionsManager,
    SecretMasker, SecurityMaskerCreateRequest, SecurityMaskerMaskRequest, SecurityMaskerRegisterRequest,
)

client = IshClient.open(ClientOptions())
with PermissionsManager.create(client, PermissionsCreateRequest(
    rules=[PermissionRule(paths=[".env*", "secrets/**"], operations=["read", "write"], mode="deny")],
    default_mode="allow",
)) as permissions, SecretMasker.create(client, SecurityMaskerCreateRequest()) as masker:
    masker.register(SecurityMaskerRegisterRequest(secret="ghp_example_token", provenance="env"))

    decision = permissions.explain(PermissionsCheckRequest(operation="read", path=".env"))
    print("Read .env allowed:", decision.allowed)
    print("Masked:", masker.mask(SecurityMaskerMaskRequest(text="Authorization: Bearer ghp_example_token")).text)
client.close()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, PermissionsManager, SecretMasker } from "ish-harness";

const client = IshClient.open({});
const permissions = PermissionsManager.create(client, {
  rules: [{ paths: [".env*", "secrets/**"], operations: ["read", "write"], mode: "deny" }],
  default_mode: "allow",
});
const masker = SecretMasker.create(client, {});
try {
  masker.register({ secret: "ghp_example_token", provenance: "env" });

  const decision = permissions.explain({ operation: "read", path: ".env" });
  console.log("Read .env allowed:", decision.allowed);
  console.log("Masked:", masker.mask({ text: "Authorization: Bearer ghp_example_token" }).text);
} finally {
  masker.close();
  permissions.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    ClientOptions, Error, IshClient, PermissionRule, PermissionsCheckRequest, PermissionsCreateRequest,
    PermissionsManager, SecretMasker, SecurityMaskerCreateRequest, SecurityMaskerMaskRequest,
    SecurityMaskerRegisterRequest,
};

fn main() -> Result<(), Error> {
    let client = IshClient::open(ClientOptions::default())?;
    let permissions = PermissionsManager::create(
        &client,
        PermissionsCreateRequest {
            default_mode: Some("allow".into()),
            rules: Some(vec![PermissionRule {
                paths: Some(vec![".env*".into(), "secrets/**".into()]),
                operations: Some(vec!["read".into(), "write".into()]),
                mode: Some("deny".into()),
            }]),
        },
    )?;
    let masker = SecretMasker::create(&client, SecurityMaskerCreateRequest::default())?;
    masker.register(SecurityMaskerRegisterRequest {
        secret: Some("ghp_example_token".into()),
        provenance: Some("env".into()),
        ..Default::default()
    })?;

    let decision = permissions.explain(PermissionsCheckRequest {
        operation: Some("read".into()),
        path: Some(".env".into()),
        ..Default::default()
    })?;
    println!("Read .env allowed: {}", decision.allowed.unwrap_or_default());
    let masked = masker.mask(SecurityMaskerMaskRequest {
        text: Some("Authorization: Bearer ghp_example_token".into()),
        ..Default::default()
    })?;
    println!("Masked: {}", masked.text.unwrap_or_default());

    masker.close()?;
    permissions.close()?;
    client.close()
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
	client, err := ish.NewIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	permissions, err := ish.PermissionsManager{}.Create(client, ish.PermissionsCreateRequest{
		Rules: []ish.PermissionRule{{
			Paths:      []string{".env*", "secrets/**"},
			Operations: []string{"read", "write"},
			Mode:       new("deny"),
		}},
		DefaultMode: new("allow"),
	})
	if err != nil {
		panic(err)
	}
	defer permissions.Close()

	masker, err := ish.SecretMasker{}.Create(client, ish.SecurityMaskerCreateRequest{})
	if err != nil {
		panic(err)
	}
	defer masker.Close()
	if _, err := masker.Register(ish.SecurityMaskerRegisterRequest{
		Secret:     new("ghp_example_token"),
		Provenance: new("env"),
	}); err != nil {
		panic(err)
	}

	decision, err := permissions.Explain(ish.PermissionsCheckRequest{Operation: new("read"), Path: new(".env")})
	if err != nil {
		panic(err)
	}
	fmt.Println("Read .env allowed:", *decision.Allowed)
	masked, err := masker.Mask(ish.SecurityMaskerMaskRequest{Text: new("Authorization: Bearer ghp_example_token")})
	if err != nil {
		panic(err)
	}
	fmt.Println("Masked:", *masked.Text)
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());
using var permissions = PermissionsManager.Create(client, new PermissionsCreateRequest
{
    Rules = [new PermissionRule { Paths = [".env*", "secrets/**"], Operations = ["read", "write"], Mode = "deny" }],
    DefaultMode = "allow",
});
using var masker = SecretMasker.Create(client, new SecurityMaskerCreateRequest());
masker.Register(new SecurityMaskerRegisterRequest { Secret = "ghp_example_token", Provenance = "env" });

var decision = permissions.Explain(new PermissionsCheckRequest { Operation = "read", Path = ".env" });
Console.WriteLine($"Read .env allowed: {decision.Allowed}");
Console.WriteLine($"Masked: {masker.Mask(new SecurityMaskerMaskRequest { Text = "Authorization: Bearer ghp_example_token" }).Text}");
```

</TabItem>
<TabItem value="java" label="Java">

```java
import io.github.ishharness.ClientOptions;
import io.github.ishharness.IshClient;
import io.github.ishharness.PermissionRule;
import io.github.ishharness.PermissionsCheckRequest;
import io.github.ishharness.PermissionsCreateRequest;
import io.github.ishharness.PermissionsManager;
import io.github.ishharness.SecretMasker;
import io.github.ishharness.SecurityMaskerCreateRequest;
import io.github.ishharness.SecurityMaskerMaskRequest;
import io.github.ishharness.SecurityMaskerRegisterRequest;
import java.util.List;

public class SafetyControls {
  public static void main(String[] args) {
    try (var client = IshClient.open(new ClientOptions());
        var permissions =
            PermissionsManager.create(
                client,
                new PermissionsCreateRequest()
                    .withRules(
                        List.of(
                            new PermissionRule()
                                .withPaths(List.of(".env*", "secrets/**"))
                                .withOperations(List.of("read", "write"))
                                .withMode("deny")))
                    .withDefaultMode("allow"));
        var masker = SecretMasker.create(client, new SecurityMaskerCreateRequest())) {
      masker.register(new SecurityMaskerRegisterRequest().withSecret("ghp_example_token").withProvenance("env"));

      var decision = permissions.explain(new PermissionsCheckRequest().withOperation("read").withPath(".env"));
      System.out.println("Read .env allowed: " + decision.getAllowed());
      System.out.println(
          "Masked: "
              + masker.mask(new SecurityMaskerMaskRequest().withText("Authorization: Bearer ghp_example_token")).getText());
    }
  }
}
```

</TabItem>
</Tabs>
