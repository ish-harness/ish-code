---
id: headless-and-ci
title: Headless Execution and JSON Output
slug: /coding-cli/headless-and-ci
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Headless Execution and JSON Output

Run a non-interactive task in CI with `ish-code run`. This example uses every
option that `run` accepts:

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

## Options

| Option | Default | Notes |
| --- | --- | --- |
| `"<prompt>"` or `--task-file PATH` | none | Use one, not both. `--task-file -` reads standard input. |
| `--workspace`, `-w` | current directory | Root for the workspace tools. |
| `--model` | `ISH_MODEL`, `OPENAI_MODEL`, `AZURE_AI_MODEL`, then `gpt-4o-mini` | Any OpenAI-compatible model name. |
| `--mode` | `auto` | `auto`, `ask` or `readonly`. |
| `--output-format` | `text` | `json` prints the serialized `AgentResult`. |
| `--subagents` / `--no-subagents` | on | Child-agent delegation. |
| `--planner` / `--no-planner` | on | Structured plan tool. |
| `--max-turns` | `25` | Turn limit for the run. |
| `--db` | none | SQLite persistence file for the run. |

## Modes in CI

- `auto` allows writes and host-shell execution without asking. Use a disposable workspace.
- `ask` declines gated operations in a headless run, because no reviewer can answer.
- `readonly` does not mount mutation or process tools.

## Provider settings

- `OPENAI_BASE_URL` selects another OpenAI-compatible endpoint.
- The CLI reads the key from `OPENAI_API_KEY` or `AZURE_AI_API_KEY`.

## JSON output

`--output-format json` writes one machine-readable JSON payload to stdout for
CI logs and later steps. It includes `"budget_exceeded"` errors when a budget
limit is reached. Diagnostics go to stderr, and failures exit nonzero.

## Programmatic headless runs across SDKs

Each SDK can run one bounded agent task and print JSON:

- `max_turns` caps the turn count.
- `max_cost_usd` caps spend. The Rust core accepts it only with the model's
  per-token prices and a `cost_rate_provenance` record (source, revision,
  expiry), so the examples set both.

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
import json
import time
from ish import Agent, AgentRequest, filesystem_tools

async def main() -> None:
    with filesystem_tools(root_dir=".") as tool_set:
        agent = Agent(request=AgentRequest(
            agent_name="ci_runner",
            model="gpt-4o-mini",
            instructions="Inspect the repo and respond concisely.",
            tools=tool_set.tools,
            max_turns=6,
            # A cost budget needs prices plus their provenance; stale prices are rejected.
            max_cost_usd=0.50,
            prompt_cost_per_million_tokens=0.15,
            completion_cost_per_million_tokens=0.60,
            cost_rate_provenance={
                "source": "openai-pricing", "revision": "2026-12", "expires_at_unix": time.time() + 86400,
            },
        ))
        result = await agent.run_async("Summarize repository status and open TODOs.")
        print(json.dumps({"content": result.content}))

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { Agent, filesystemTools, IshClient } from "ish-harness";

const client = new IshClient();
const toolSet = filesystemTools(".");
const agent = new Agent(client, {
  agent_name: "ci_runner",
  model: "gpt-4o-mini",
  instructions: "Inspect the repo and respond concisely.",
  tools: [...toolSet.tools],
  max_turns: 6,
  // A cost budget needs prices plus their provenance; stale prices are rejected.
  max_cost_usd: 0.50,
  prompt_cost_per_million_tokens: 0.15,
  completion_cost_per_million_tokens: 0.60,
  cost_rate_provenance: {
    source: "openai-pricing", revision: "2026-12", expires_at_unix: Date.now() / 1000 + 86400,
  },
});

try {
  const result = await agent.runAsync("Summarize repository status and open TODOs.");
  console.log(JSON.stringify({ content: result.content }));
} finally {
  toolSet.close();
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
        std::env::var("OPENAI_BASE_URL").unwrap_or_else(|_| "https://api.openai.com/v1".to_string()),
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
	"time"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.NewClient("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	toolSet, err := ish.FilesystemTools(".", nil)
	if err != nil {
		panic(err)
	}
	defer toolSet.Close()
	tools, err := ish.ToolFromDescriptors(toolSet.Tools())
	if err != nil {
		panic(err)
	}

	res, err := c.Run(context.Background(), ish.AgentRequest{
		Model:        ish.ModelConfigFromName("gpt-4o-mini"),
		Instructions: new("Inspect the repo and respond concisely."),
		UserPrompt:   new("Summarize repository status and open TODOs."),
		Tools:        tools,
		MaxTurns:     new(int64(6)),
		// A cost budget needs prices plus their provenance; stale prices are rejected.
		MaxCostUsd:                     new(0.50),
		PromptCostPerMillionTokens:     new(0.15),
		CompletionCostPerMillionTokens: new(0.60),
		CostRateProvenance: &ish.AgentRunRequestCostRateProvenance{
			Source: "openai-pricing", Revision: "2026-12", ExpiresAtUnix: float64(time.Now().Add(24 * time.Hour).Unix()),
		},
	})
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
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();
using var toolSet = Functions.FilesystemTools(".");

// A cost cap needs per-token prices plus where they came from and when they expire.
var rateCard = JsonSerializer.SerializeToElement(new
{
    source = "openai-pricing",
    revision = "2026-12",
    expires_at_unix = DateTimeOffset.UtcNow.AddDays(30).ToUnixTimeSeconds()
});

var agent = new Agent(client, new AgentRequest
{
    AgentName = "ci_runner",
    Model = "gpt-4o-mini",
    Instructions = "Inspect the repo and respond concisely.",
    Tools = Tool.FromDescriptors(toolSet.Tools),
    MaxTurns = 6,
    MaxCostUsd = 0.50,
    PromptCostPerMillionTokens = 0.15,
    CompletionCostPerMillionTokens = 0.60,
    CostRateProvenance = rateCard
});
var result = await agent.RunAsync("Summarize repository status and open TODOs.");
Console.WriteLine(result.GetRawText());
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.Functions;
import io.github.ishharness.IshClient;
import java.time.Duration;
import java.time.Instant;

public class HeadlessCiExample {
  public static void main(String[] args) {
    var mapper = new ObjectMapper();
    try (var client = new IshClient();
        var toolSet = Functions.filesystemTools(".")) {
      // A cost cap needs per-token prices plus where they came from and when they expire.
      var rateCard =
          mapper.createObjectNode()
              .put("source", "openai-pricing")
              .put("revision", "2026-12")
              .put("expires_at_unix", Instant.now().plus(Duration.ofDays(30)).getEpochSecond());
      var request =
          new IshClient.AgentRequest("Summarize repository status and open TODOs.")
              .agentName("ci_runner")
              .model("gpt-4o-mini")
              .instructions("Inspect the repo and respond concisely.")
              .promptCostPerMillionTokens(0.15)
              .completionCostPerMillionTokens(0.60)
              .costRateProvenance(rateCard)
              .maxTurns(6)
              .maxCostUsd(0.50);
      request.addTools(IshClient.Tool.fromDescriptors(mapper.valueToTree(toolSet.tools())));

      JsonNode result = client.runAsync(request).join();
      System.out.println(result.toString());
    }
  }
}
```

</TabItem>
</Tabs>
