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

- `ACPServer` in every SDK, created with `ACPServer.create(client, request)` (`ACPServer{}.Create` in Go).
- Each line read from stdin is one JSON-RPC message; `serve_rpc` answers it with one reply to write as one line.
- Rust answers the protocol itself. For a `session/prompt` turn it calls the `agent_prompt` handler you pass,
  with the prompt and session id, and sends the string you return back as the turn's response. A handler that
  fails ends only that turn, as a JSON-RPC error; the loop keeps serving.

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import json
import sys

from ish import (
    AcpCreateRequest, AcpServeRpcRequest, ACPServer, AgentHandlers, AgentRunRequest, ClientOptions, IshClient,
    ModelConfig, ToolHandler,
)

client = IshClient.open(ClientOptions())


def agent_prompt(_name, arguments, _cancellation):
    # Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
    response = client.agent_run(
        AgentRunRequest(
            agent_name="ide_agent",
            model=ModelConfig(name="gpt-4o-mini"),
            user_prompt=arguments["prompt"],
        ),
        AgentHandlers(),
    )
    return response.content


with ACPServer.create(client, AcpCreateRequest()) as server:
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        reply = server.serve_rpc(AcpServeRpcRequest(request=line), {"agent_prompt": ToolHandler.blocking(agent_prompt)})
        print(json.dumps(reply.response), flush=True)
client.close()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { createInterface } from "node:readline";
import { ACPServer, IshClient, ToolHandler } from "ish-harness";

const noHandlers = { tools: [], workflows: [], hostSubagents: [], hostPersistence: {} };
const client = IshClient.open({});
const server = ACPServer.create(client, {});
// Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
const agentPrompt = ToolHandler.asynchronous(async (_name, args) => {
  const response = await client.agentRunAsync(
    { agent_name: "ide_agent", model: { name: "gpt-4o-mini" }, user_prompt: (args as { prompt: string }).prompt },
    noHandlers,
  );
  return response.content;
});

try {
  for await (const line of createInterface({ input: process.stdin })) {
    if (!line.trim()) continue;
    const reply = await server.serveRpcAsync({ request: line.trim() }, { agent_prompt: agentPrompt });
    console.log(JSON.stringify(reply.response));
  }
} finally {
  server.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    AcpCreateRequest, AcpServeRpcRequest, ACPServer, AgentHandlers, AgentRunRequest, ClientOptions, Error, IshClient,
    ModelConfig, ToolHandler,
};
use std::collections::BTreeMap;
use std::io::BufRead;

fn main() -> Result<(), Error> {
    let client = IshClient::open(ClientOptions::default())?;
    let server = ACPServer::create(&client, AcpCreateRequest::default())?;

    // Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
    let runner = client.clone();
    let agent_prompt = ToolHandler::blocking(move |_name, arguments, _cancel| {
        let response = runner.agent_run(
            AgentRunRequest {
                agent_name: Some("ide_agent".into()),
                model: Some(ModelConfig { name: Some("gpt-4o-mini".into()), ..Default::default() }),
                user_prompt: arguments["prompt"].as_str().map(str::to_owned),
                ..Default::default()
            },
            AgentHandlers::default(),
            None,
        )?;
        Ok(serde_json::Value::String(response.content.unwrap_or_default()))
    });

    for line in std::io::stdin().lock().lines() {
        let line = line.expect("stdin is readable");
        if line.trim().is_empty() {
            continue;
        }
        let handlers = BTreeMap::from([("agent_prompt".to_string(), agent_prompt.clone())]);
        let reply = server.serve_rpc(
            AcpServeRpcRequest { request: Some(line.trim().into()), ..Default::default() },
            handlers,
            None,
        )?;
        println!("{}", reply.response.unwrap_or_default());
    }
    server.close()?;
    client.close()
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"bufio"
	"encoding/json"
	"fmt"
	"os"
	"strings"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	client, err := ish.NewIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	server, err := ish.ACPServer{}.Create(client, ish.AcpCreateRequest{})
	if err != nil {
		panic(err)
	}
	defer server.Close()

	// Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
	agentPrompt := ish.ToolHandler{}.Blocking(func(_ string, arguments any, cancellation *ish.Cancellation) (any, error) {
		prompt, _ := arguments.(map[string]any)["prompt"].(string)
		response, err := client.AgentRun(ish.AgentRunRequest{
			AgentName:  new("ide_agent"),
			Model:      &ish.ModelConfig{Name: new("gpt-4o-mini")},
			UserPrompt: &prompt,
		}, ish.AgentHandlers{}, cancellation)
		if err != nil {
			return nil, err
		}
		return response.Content, nil
	})

	scanner := bufio.NewScanner(os.Stdin)
	scanner.Buffer(make([]byte, 0, 1<<20), 16<<20)
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		if line == "" {
			continue
		}
		reply, err := server.ServeRpc(ish.AcpServeRpcRequest{Request: &line},
			map[string]ish.ToolHandler{"agent_prompt": agentPrompt}, nil)
		if err != nil {
			panic(err)
		}
		encoded, _ := json.Marshal(reply.Response)
		fmt.Println(string(encoded))
	}
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System.Text.Json;
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());
using var server = ACPServer.Create(client, new AcpCreateRequest());

// Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
var agentPrompt = ToolHandler.Asynchronous(async (_, arguments, cancellationToken) =>
{
    var response = await client.AgentRunAsync(new AgentRunRequest
    {
        AgentName = "ide_agent",
        Model = new ModelConfig { Name = "gpt-4o-mini" },
        UserPrompt = arguments.GetProperty("prompt").GetString(),
    }, new AgentHandlers(), cancellationToken);
    return JsonSerializer.SerializeToElement(response.Content);
});

string? line;
while ((line = Console.ReadLine()) is not null)
{
    if (string.IsNullOrWhiteSpace(line)) continue;
    var reply = await server.ServeRpcAsync(
        new AcpServeRpcRequest { Request = line.Trim() },
        new Dictionary<string, ToolHandler> { ["agent_prompt"] = agentPrompt });
    Console.WriteLine(reply.Response?.GetRawText());
}
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.ACPServer;
import io.github.ishharness.AcpCreateRequest;
import io.github.ishharness.AcpServeRpcRequest;
import io.github.ishharness.AgentHandlers;
import io.github.ishharness.AgentRunRequest;
import io.github.ishharness.ClientOptions;
import io.github.ishharness.IshClient;
import io.github.ishharness.ModelConfig;
import io.github.ishharness.ToolHandler;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Map;

public class IdeServer {
  public static void main(String[] args) throws IOException {
    var mapper = new ObjectMapper();
    try (var client = IshClient.open(new ClientOptions());
        var server = ACPServer.create(client, new AcpCreateRequest());
        var input = new BufferedReader(new InputStreamReader(System.in))) {
      // Rust hands over the prompt of each ACP `session/prompt` turn; the answer is the turn's text.
      ToolHandler agentPrompt =
          ToolHandler.blocking(
              (name, arguments, cancel) -> {
                var response =
                    client.agentRun(
                        new AgentRunRequest()
                            .withAgentName("ide_agent")
                            .withModel(new ModelConfig().withName("gpt-4o-mini"))
                            .withUserPrompt(arguments.get("prompt").asText()),
                        new AgentHandlers(),
                        cancel);
                return mapper.valueToTree(response.getContent());
              });

      String line;
      while ((line = input.readLine()) != null) {
        if (line.isBlank()) {
          continue;
        }
        var reply =
            server.serveRpc(
                new AcpServeRpcRequest().withRequest(line.trim()), Map.of("agent_prompt", agentPrompt), null);
        System.out.println(reply.getResponse());
      }
    }
  }
}
```

</TabItem>
</Tabs>
