---
id: sandboxing-and-safety
title: Sandboxing and Permissions
slug: /coding-cli/sandboxing-and-safety
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Sandboxing and Permissions

Coding agents operate inside workspace boundaries, enforce explicit allow/deny file rules, verify outbound domain access, and mask secrets before payloads leave the runtime or reach logs.

## CLI permission modes

Choose a permission mode when starting `ish-code code` or `ish-code run`:

```bash
ish-code code --workspace ./repo --mode ask
```

- **`ask`**: Prompts before mutating files or running shell commands.
- **`readonly`**: Permits reading and inspecting files only.
- **`auto`**: Executes workspace-scoped operations without interactive prompts.

For a headless `ask` run, mutations are declined because there is no terminal reviewer.

## Workspace file tools

All file tools (`read_file`, `write_file`, `edit_file`, `delete_file`, `list_dir`, `glob`, `grep`) resolve paths strictly inside the configured workspace root via `LocalSandbox` / `Sandbox`.

## Network and secrets

`NetworkPolicy` / `SecurityClient.checkDomain` validates hostnames against allowlists before outbound requests, and `SecretMasker` redacts registered secrets in text outputs.

## Programmatic safety controls across SDKs

Combine `PermissionsManager`, domain checks (`NetworkPolicy` / `SecurityClient` / `check_network_domain`), and `SecretMasker` across all six SDKs:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish import NetworkPolicy, PermissionRule, PermissionsManager, SecretMasker

permissions = PermissionsManager(
    rules=[PermissionRule(paths=[".env*", "secrets/**"], operations=["read", "write"], mode="deny")],
    default_mode="allow",
)
network = NetworkPolicy(allowed_domains=["api.github.com"], default_action="deny")
masker = SecretMasker()
masker.register("ghp_example_token", provenance="env")

print("Read .env allowed:", permissions.check("read", ".env"))
print("Domain allowed:", network.is_allowed("https://api.github.com/repos/org/app"))
print("Masked:", masker.mask("Authorization: Bearer ghp_example_token"))
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, PermissionsManager, SecretMasker, SecurityClient } from "ish-harness";

const client = new IshClient();
const permissions = new PermissionsManager(
  client,
  [{ paths: [".env*", "secrets/**"], operations: ["read", "write"], mode: "deny" }],
  "allow",
);
const security = new SecurityClient(client);
const masker = new SecretMasker(client, ["ghp_example_token"]);

try {
  console.log("Read .env allowed:", permissions.check("read", ".env"));
  console.log(
    "Domain allowed:",
    security.checkDomain("https://api.github.com/repos/org/app", ["api.github.com"], false),
  );
  console.log("Masked:", masker.mask("Authorization: Bearer ghp_example_token"));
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

	ish "github.com/ish-harness/ish-harness/sdks/go"
)

func main() {
	client, err := ish.NewClient()
	if err != nil {
		panic(err)
	}
	defer client.Close()

	permissions, err := ish.NewPermissionsManager(
		client,
		[]ish.PermissionRule{{Paths: []string{".env*", "secrets/**"}, Operations: []string{"read", "write"}, Mode: "deny"}},
		"allow",
	)
	if err != nil {
		panic(err)
	}
	defer permissions.Close()

	security := ish.NewSecurityClient(client)
	masker, err := ish.NewSecretMasker(client, []string{"ghp_example_token"}, "", "", 3600)
	if err != nil {
		panic(err)
	}
	defer masker.Close()

	allowed, _ := permissions.Check("read", ".env")
	domainOK, _ := security.CheckDomain("https://api.github.com/repos/org/app", []string{"api.github.com"}, false)
	masked, _ := masker.Mask("Authorization: Bearer ghp_example_token", "cli")
	fmt.Println("Read .env allowed:", allowed, "Domain allowed:", domainOK, "Masked:", masked)
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();
using var permissions = new PermissionsManager(
    client,
    [new PermissionRule([".env*", "secrets/**"], ["read", "write"], "deny")],
    defaultMode: "allow");
var security = new SecurityClient(client);
using var masker = new SecretMasker(client, ["ghp_example_token"]);

Console.WriteLine("Read .env allowed: " + permissions.Check("read", ".env"));
Console.WriteLine("Domain allowed: " + security.CheckDomain("https://api.github.com/repos/org/app", ["api.github.com"], defaultAllow: false));
Console.WriteLine("Masked: " + masker.Mask("Authorization: Bearer ghp_example_token"));
```

</TabItem>
<TabItem value="java" label="Java">

```java
import io.github.ishharness.IshClient;
import io.github.ishharness.PermissionsManager;
import io.github.ishharness.SecretMasker;
import io.github.ishharness.SecurityClient;
import java.nio.file.Path;
import java.util.List;

public class SafetyControlsExample {
  public static void main(String[] args) {
    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")));
        var permissions =
            new PermissionsManager(
                client,
                List.of(
                    new PermissionsManager.Rule(
                        List.of(".env*", "secrets/**"), List.of("read", "write"), "deny")),
                "allow");
        var masker = new SecretMasker(client, List.of("ghp_example_token"))) {
      var security = new SecurityClient(client);
      System.out.println("Read .env allowed: " + permissions.check("read", ".env"));
      System.out.println(
          "Domain allowed: "
              + security.checkDomain(
                  "https://api.github.com/repos/org/app", List.of("api.github.com"), false));
      System.out.println("Masked: " + masker.mask("Authorization: Bearer ghp_example_token"));
    }
  }
}
```

</TabItem>
</Tabs>
