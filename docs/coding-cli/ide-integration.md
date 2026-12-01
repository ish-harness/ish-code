---
id: ide-integration
title: IDE Integration (ACP)
slug: /coding-cli/ide-integration
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# IDE Integration (ACP)

Connect editors and IDE extensions to `ish` via the **Agent Client Protocol (ACP)** over newline-delimited JSON-RPC over stdio.

## Launch the ACP stdio server (CLI)

`ish-code` provides an ACP server entrypoint:

```bash
ish-code serve-acp --workspace . --model gpt-4o-mini
```

## Programmatic ACP stdio loop

Embed the same Rust-backed ACP session protocol (`ACPServer` or `AcpSessionManager`) inside a custom stdio daemon or editor bridge in any of the six languages:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
import json
import sys
from ish import Agent, OpenAICompatibleModel
from ish.integrations.protocols import ACPServer

async def main() -> None:
    agent = Agent(name="ide_agent", model=OpenAICompatibleModel(model="gpt-4o-mini"))
    server = ACPServer(agent_runner=agent)

    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        response = await server.handle_message(line)
        if response is not None:
            print(json.dumps(response), flush=True)

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import * as readline from "node:readline";
import { ACPServer, Agent, IshClient } from "ish-harness";

const client = new IshClient();
const agent = new Agent({
  name: "ide_agent",
  model: { provider: "openai_chat", name: "gpt-4o-mini" },
});
const server = new ACPServer(client, async (prompt) => (await agent.run(prompt)).content);

const rl = readline.createInterface({ input: process.stdin, crlfDelay: Infinity });
for await (const line of rl) {
  if (!line.trim()) continue;
  const response = await server.handleMessage(line);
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

	ish "github.com/ish-harness/ish-harness/sdks/go"
)

func main() {
	client, err := ish.NewClient()
	if err != nil {
		panic(err)
	}
	defer client.Close()

	agent := ish.NewAgent(client, ish.AgentRunRequest{
		Model: &ish.AgentModel{Provider: "openai_chat", Name: "gpt-4o-mini"},
	})
	server, err := ish.NewAcpServer(client, func(ctx context.Context, prompt string) (string, error) {
		res, err := agent.Run(ctx, prompt)
		if err != nil {
			return "", err
		}
		return fmt.Sprint(res["content"]), nil
	})
	if err != nil {
		panic(err)
	}
	defer server.Close()

	scanner := bufio.NewScanner(os.Stdin)
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		if line == "" {
			continue
		}
		resp, err := server.HandleMessage(context.Background(), line)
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
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();
using var server = new ACPServer(client, prompt =>
{
    var result = client.Run(new AgentRunRequest
    {
        Model = new AgentModel { Provider = "openai_chat", Name: "gpt-4o-mini" },
        UserPrompt = prompt
    });
    return System.Threading.Tasks.Task.FromResult(result.GetProperty("content").GetString() ?? "");
});

string? line;
while ((line = Console.ReadLine()) is not null)
{
    if (string.IsNullOrWhiteSpace(line)) continue;
    var response = await server.HandleMessageAsync(line);
    if (response.ValueKind != JsonValueKind.Null && response.ValueKind != JsonValueKind.Undefined)
    {
        Console.WriteLine(response.GetRawText());
    }
}
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import io.github.ishharness.AgentProtocols;
import io.github.ishharness.IshClient;
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.nio.file.Path;
import java.util.concurrent.CompletableFuture;

public class IdeAcpBridgeExample {
  public static void main(String[] args) throws Exception {
    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")));
        var server =
            new AgentProtocols.ACPServer(
                client,
                prompt ->
                    CompletableFuture.supplyAsync(
                        () ->
                            client
                                .runAgent(
                                    new IshClient.AgentRequest("gpt-4o-mini", "Be concise.", prompt)
                                        .provider("openai_chat"))
                                .path("content")
                                .asText()));
        var reader = new BufferedReader(new InputStreamReader(System.in))) {
      String line;
      while ((line = reader.readLine()) != null) {
        if (line.isBlank()) continue;
        JsonNode response = server.handleMessage(line).toCompletableFuture().join();
        if (response != null && !response.isNull()) {
          System.out.println(response.toString());
        }
      }
    }
  }
}
```

</TabItem>
</Tabs>
