---
id: headless-and-ci
title: Headless Execution and JSON Output
slug: /coding-cli/headless-and-ci
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Headless Execution and JSON Output

Run a non-interactive task in CI with `ish-code run`. This example spells out
all options accepted by the headless `run` command:

```bash
export OPENAI_API_KEY="..."
ish-code run \
  --task-file ./task.md \
  --workspace ./workspace \
  --model gpt-4o-mini \
  --mode auto \
  --output-format json \
  --subagents \
  --planner \
  --max-turns 25 \
  --db ./ish-run.sqlite
```

You can pass the task inline instead of using `--task-file`; use `--task-file -`
to read from standard input. The inline task and `--task-file` cannot be used
together. The workspace defaults to the current directory. Model selection
defaults to `ISH_MODEL`, `OPENAI_MODEL`, `AZURE_AI_MODEL`, then `gpt-4o-mini`.
The default mode is `auto`; subagents and planning are enabled by default, and
the maximum is 25 turns. Use `--no-subagents` or `--no-planner` to turn those
features off. `--db` is optional and selects a SQLite persistence file. Output
defaults to text; `json` emits the serialized agent result.

`auto` permits writes and host-shell execution without asking first, so use a
disposable workspace. In headless `ask` mode, gated operations are declined
because there is no terminal reviewer. `readonly` does not mount mutation or
process tools. Set `OPENAI_BASE_URL` to use another OpenAI-compatible endpoint;
the CLI reads credentials from `OPENAI_API_KEY` or `AZURE_AI_API_KEY`.

## JSON output

Passing `--output-format json` outputs a machine-readable JSON payload suitable for CI logs and downstream steps, including `"budget_exceeded"` errors when configured budget limits are reached.

## Programmatic non-interactive execution across SDKs

Execute bounded single-shot agent runs (`max_turns` and `max_cost_usd`) and emit structured JSON across all six SDKs:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
import json
from ish import Agent, OpenAICompatibleModel, filesystem_tools

async def main() -> None:
    agent = Agent(
        name="ci_runner",
        model=OpenAICompatibleModel(model="gpt-4o-mini"),
        instructions="Inspect the repo and respond concisely.",
        tools=filesystem_tools(root_dir="."),
        max_turns=6,
        max_cost_usd=0.50,
    )
    result = await agent.run("Summarize repository status and open TODOs.")
    print(json.dumps({"content": result.content}))

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { Agent, IshClient, Sandbox } from "ish-harness";

const client = new IshClient();
const sandbox = new Sandbox(client, ".");

try {
  const agent = new Agent({
    name: "ci_runner",
    model: { provider: "openai_chat", name: "gpt-4o-mini" },
    instructions: "Inspect the repo and respond concisely.",
    tools: sandbox.agentTools(),
    max_turns: 6,
    max_cost_usd: 0.50,
  });
  const result = await agent.run("Summarize repository status and open TODOs.");
  console.log(JSON.stringify({ content: result.content }));
} finally {
  sandbox.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use std::sync::Arc;
use ish_harness::{Agent, OpenAIModel};
use serde_json::json;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let api_key = std::env::var("OPENAI_API_KEY")?;
    let model = Arc::new(OpenAIModel::new(
        "gpt-4o-mini".to_string(),
        "https://api.openai.com/v1".to_string(),
        api_key,
        0.0,
    ));

    let agent = Agent::builder(model)
        .name("ci_runner")
        .instructions("Inspect the repo and respond concisely.")
        .max_turns(6)
        .build()?;

    let result = agent.run("Summarize repository status and open TODOs.").await?;
    println!("{}", json!({ "content": result.content }));
    Ok(())
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"

	ish "github.com/ish-harness/ish-harness/sdks/go"
)

func main() {
	client, err := ish.NewClient()
	if err != nil {
		panic(err)
	}
	defer client.Close()

	sandbox, err := ish.NewSandbox(client, ".")
	if err != nil {
		panic(err)
	}
	defer sandbox.Close()

	tools, _ := sandbox.AgentTools()
	agent := ish.NewAgent(client, ish.AgentRunRequest{
		Model:        &ish.AgentModel{Provider: "openai_chat", Name: "gpt-4o-mini"},
		SystemPrompt: ish.StringPtr("Inspect the repo and respond concisely."),
		Tools:        tools,
		MaxTurns:     ish.IntPtr(6),
		MaxCostUsd:   ish.Float64Ptr(0.50),
	})
	res, err := agent.Run(context.Background(), "Summarize repository status and open TODOs.")
	if err != nil {
		panic(err)
	}
	encoded, _ := json.Marshal(res)
	fmt.Println(string(encoded))
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();
using var sandbox = new Sandbox(client, ".");

var result = client.Run(new AgentRunRequest
{
    Model = new AgentModel { Provider = "openai_chat", Name = "gpt-4o-mini" },
    SystemPrompt = "Inspect the repo and respond concisely.",
    UserPrompt = "Summarize repository status and open TODOs.",
    Tools = sandbox.AgentTools(),
    MaxTurns = 6,
    MaxCostUsd = 0.50
});
Console.WriteLine(result.GetRawText());
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import io.github.ishharness.IshClient;
import io.github.ishharness.Sandbox;
import java.nio.file.Path;

public class HeadlessCiExample {
  public static void main(String[] args) {
    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")));
        var sandbox = new Sandbox(client, ".")) {
      var request =
          new IshClient.AgentRequest(
                  "gpt-4o-mini",
                  "Inspect the repo and respond concisely.",
                  "Summarize repository status and open TODOs.")
              .provider("openai_chat")
              .maxTurns(6)
              .maxCostUsd(0.50);
      for (JsonNode tool : sandbox.agentTools()) {
        request.operationTool(tool);
      }

      JsonNode result = client.runAgent(request);
      System.out.println(result.toString());
    }
  }
}
```

</TabItem>
</Tabs>
