---
id: ide-integration
title: IDE Integration (ACP)
slug: /coding-cli/ide-integration
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# IDE Integration (ACP)

Connect editors and IDE extensions to `ish` through the **Agent Client
Protocol (ACP)**: newline-delimited JSON-RPC over stdio.

## Launch the ACP stdio server (CLI)

`ish-code` provides an ACP server entrypoint:

```bash
ish-code serve-acp --workspace . --model gpt-4o-mini
```

## Programmatic ACP stdio loop

Embed the same Rust-backed ACP session protocol in your own stdio daemon or
editor bridge:

- `ACPServer` in every SDK; Python also has `AcpSessionManager`.
- Each line read from stdin is one JSON-RPC message; write each reply as one line.

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
import json
import sys
from ish import ACPServer, Agent, AgentRequest

async def main() -> None:
    agent = Agent(request=AgentRequest(agent_name="ide_agent", model="gpt-4o-mini"))
    server = ACPServer()
    server.set_runner(lambda prompt, _session_id: agent.run_async(prompt))

    try:
        for line in sys.stdin:
            line = line.strip()
            if not line:
                continue
            response = await server.handle_rpc_async(line)
            if response is not None:
                print(json.dumps(response), flush=True)
    finally:
        server.close()

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import * as readline from "node:readline";
import { ACPServer, Agent, IshClient } from "ish-harness";

const client = new IshClient();
const agent = new Agent(client, { agent_name: "ide_agent", model: "gpt-4o-mini" });
const server = new ACPServer(client);
server.setRunner(async (prompt) => (await agent.runAsync(prompt)).content);

const rl = readline.createInterface({ input: process.stdin, crlfDelay: Infinity });
for await (const line of rl) {
  if (!line.trim()) continue;
  const response = await server.handleRpcAsync(line);
  if (response !== null && response !== undefined) {
    process.stdout.write(JSON.stringify(response) + "\n");
  }
}

server.close();
client.close();
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use std::io::{self, BufRead, Write};
use ish_harness::data_plane::protocols::AcpSessionManager;
use serde_json::json;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let manager = AcpSessionManager::new();
    let stdin = io::stdin();
    let mut stdout = io::stdout();

    for line in stdin.lock().lines() {
        let line = line?;
        if line.trim().is_empty() {
            continue;
        }
        let (needs_prompt, resp_or_id, _sid, prompt) = manager.handle_rpc(&line);
        if needs_prompt {
            let reply = json!({
                "jsonrpc": "2.0",
                "id": serde_json::from_str::<serde_json::Value>(&resp_or_id)?,
                "result": { "response": format!("Handled: {prompt}") }
            });
            writeln!(stdout, "{reply}")?;
        } else if !resp_or_id.is_empty() {
            writeln!(stdout, "{resp_or_id}")?;
        }
        stdout.flush()?;
    }
    Ok(())
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"bufio"
	"context"
	"encoding/json"
	"fmt"
	"os"
	"strings"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.NewClient("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	model := ish.ModelConfigFromName("gpt-4o-mini")
	server, err := ish.NewACPServer(c)
	if err != nil {
		panic(err)
	}
	server.SetRunner(func(ctx context.Context, prompt, sessionID string) (string, error) {
		res, err := c.Run(ctx, ish.AgentRequest{Model: model, AgentName: new("ide_agent"), UserPrompt: new(prompt)})
		if err != nil {
			return "", err
		}
		return res.Content, nil
	})
	defer server.Close()

	scanner := bufio.NewScanner(os.Stdin)
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		if line == "" {
			continue
		}
		resp, err := server.HandleRPC(context.Background(), line)
		if err == nil && resp != nil {
			out, _ := json.Marshal(resp)
			fmt.Println(string(out))
		}
	}
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();
var agent = new Agent(client, new AgentRequest
{
    AgentName = "ide_agent",
    Model = "gpt-4o-mini"
});
using var server = new ACPServer(client);
server.SetRunner((prompt, sessionId, cancellationToken) =>
    agent.Run(prompt, cancellationToken).GetProperty("content").GetString() ?? "");

string? line;
while ((line = Console.ReadLine()) is not null)
{
    if (string.IsNullOrWhiteSpace(line)) continue;
    if (server.HandleRPC(line) is { } response)
    {
        Console.WriteLine(response.GetRawText());
    }
}
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.ACPServer;
import io.github.ishharness.Agent;
import io.github.ishharness.IshClient;
import java.io.BufferedReader;
import java.io.InputStreamReader;

public class IdeAcpBridgeExample {
  public static void main(String[] args) throws Exception {
    var mapper = new ObjectMapper();
    try (var client = new IshClient();
        var server = new ACPServer(client);
        var reader = new BufferedReader(new InputStreamReader(System.in))) {
      var agent = new Agent(client, new IshClient.AgentRequest("placeholder")
          .agentName("ide_agent").model("gpt-4o-mini"));
      server.setRunner((prompt, sessionId) -> agent.run(prompt).path("content").asText());
      String line;
      while ((line = reader.readLine()) != null) {
        if (line.isBlank()) continue;
        var response = server.handleRPC(line);
        if (response != null) {
          System.out.println(mapper.writeValueAsString(response));
        }
      }
    }
  }
}
```

</TabItem>
</Tabs>
