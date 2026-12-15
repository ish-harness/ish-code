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

from ish import (
    AgentHandlers, AgentRunRequest, AgentRunRequestCostRateProvenance, ClientOptions, IshClient, ModelConfig,
    Sandbox, SandboxCreateRequest, SandboxToolsRequest, ToolDescriptor,
)


async def main() -> None:
    client = await IshClient.open_async(ClientOptions())
    # Read-only repository tools: the sandbox's tools that never mutate the workspace.
    async with await Sandbox.create_async(client, SandboxCreateRequest(root_dir=".")) as sandbox:
        tools = (await sandbox.agent_tools_async(SandboxToolsRequest())).tools
        response = await client.agent_run_async(
            AgentRunRequest(
                agent_name="ci_runner",
                model=ModelConfig(name="gpt-4o-mini"),
                system_prompt="Inspect the repo and respond concisely.",
                user_prompt="Summarize repository status and open TODOs.",
                tools=[ToolDescriptor(**tool) for tool in tools if tool["read_only"]],
                max_turns=6,
                # A cost budget needs prices plus their provenance; stale prices are rejected.
                max_cost_usd=0.50,
                prompt_cost_per_million_tokens=0.15,
                completion_cost_per_million_tokens=0.60,
                cost_rate_provenance=AgentRunRequestCostRateProvenance(
                    source="openai-pricing", revision="2026-12", expires_at_unix=time.time() + 86400,
                ),
            ),
            AgentHandlers(),
        )
        print(json.dumps({"content": response.content}))
    await client.close_async()


asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, Sandbox, type ToolDescriptor } from "ish-harness";

const noHandlers = { tools: [], workflows: [], hostSubagents: [], hostPersistence: {} };
const client = IshClient.open({});
// Read-only repository tools: the sandbox's tools that never mutate the workspace.
const sandbox = Sandbox.create(client, { root_dir: "." });
try {
  const tools = sandbox.agentTools({}).tools.filter((tool) => tool.read_only) as ToolDescriptor[];
  const response = await client.agentRunAsync(
    {
      agent_name: "ci_runner",
      model: { name: "gpt-4o-mini" },
      system_prompt: "Inspect the repo and respond concisely.",
      user_prompt: "Summarize repository status and open TODOs.",
      tools,
      max_turns: 6,
      // A cost budget needs prices plus their provenance; stale prices are rejected.
      max_cost_usd: 0.5,
      prompt_cost_per_million_tokens: 0.15,
      completion_cost_per_million_tokens: 0.6,
      cost_rate_provenance: {
        source: "openai-pricing", revision: "2026-12", expires_at_unix: Date.now() / 1000 + 86400,
      },
    },
    noHandlers,
  );
  console.log(JSON.stringify({ content: response.content }));
} finally {
  sandbox.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    AgentHandlers, AgentRunRequest, AgentRunRequestCostRateProvenance, ClientOptions, IshClient, ModelConfig,
    Sandbox, SandboxCreateRequest, SandboxToolsRequest, ToolDescriptor,
};
use serde_json::{from_value, json, to_value};
use std::time::{SystemTime, UNIX_EPOCH};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = IshClient::open_async(ClientOptions::default()).await?;
    // Read-only repository tools: the sandbox's tools that never mutate the workspace.
    let sandbox = Sandbox::create_async(
        &client,
        SandboxCreateRequest { root_dir: Some(".".into()), ..Default::default() },
    )
    .await?;
    let tools = sandbox.agent_tools_async(SandboxToolsRequest::default()).await?.tools;
    let tools = tools
        .into_iter()
        .filter(|tool| tool.get("read_only") == Some(&json!(true)))
        .map(|tool| from_value::<ToolDescriptor>(to_value(tool)?))
        .collect::<Result<Vec<_>, _>>()?;

    let expires = SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs_f64() + 86_400.0;
    let response = client
        .agent_run_async(
            AgentRunRequest {
                agent_name: Some("ci_runner".into()),
                model: Some(ModelConfig { name: Some("gpt-4o-mini".into()), ..Default::default() }),
                system_prompt: Some("Inspect the repo and respond concisely.".into()),
                user_prompt: Some("Summarize repository status and open TODOs.".into()),
                tools: Some(tools),
                max_turns: Some(6),
                // A cost budget needs prices plus their provenance; stale prices are rejected.
                max_cost_usd: Some(0.50.into()),
                prompt_cost_per_million_tokens: Some(0.15.into()),
                completion_cost_per_million_tokens: Some(0.60.into()),
                cost_rate_provenance: Some(AgentRunRequestCostRateProvenance {
                    source: Some("openai-pricing".into()),
                    revision: Some("2026-12".into()),
                    expires_at_unix: Some(expires.into()),
                    ..Default::default()
                }),
                ..Default::default()
            },
            AgentHandlers::default(),
            None,
        )
        .await?;
    println!("{}", json!({ "content": response.content }));
    sandbox.close_async().await?;
    client.close_async().await?;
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
	client, err := ish.OpenIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	// Read-only repository tools: the sandbox's tools that never mutate the workspace.
	sandbox, err := ish.CreateSandbox(client, ish.SandboxCreateRequest{RootDir: new(".")})
	if err != nil {
		panic(err)
	}
	defer sandbox.Close()
	sandboxTools, err := sandbox.AgentTools(ish.SandboxToolsRequest{})
	if err != nil {
		panic(err)
	}
	var tools []ish.ToolDescriptor
	for _, tool := range sandboxTools.Tools {
		if readOnly, _ := tool["read_only"].(bool); !readOnly {
			continue
		}
		encoded, _ := json.Marshal(tool)
		var descriptor ish.ToolDescriptor
		if err := json.Unmarshal(encoded, &descriptor); err != nil {
			panic(err)
		}
		tools = append(tools, descriptor)
	}

	res, err := client.AgentRun(context.Background(), ish.AgentRunRequest{
		AgentName:    new("ci_runner"),
		Model:        &ish.ModelConfig{Name: new("gpt-4o-mini")},
		SystemPrompt: new("Inspect the repo and respond concisely."),
		UserPrompt:   new("Summarize repository status and open TODOs."),
		Tools:        tools,
		MaxTurns:     new(int64(6)),
		// A cost budget needs prices plus their provenance; stale prices are rejected.
		MaxCostUsd:                     new(0.50),
		PromptCostPerMillionTokens:     new(0.15),
		CompletionCostPerMillionTokens: new(0.60),
		CostRateProvenance: &ish.AgentRunRequestCostRateProvenance{
			Source:        new("openai-pricing"),
			Revision:      new("2026-12"),
			ExpiresAtUnix: new(float64(time.Now().Add(24 * time.Hour).Unix())),
		},
	}, ish.AgentHandlers{})
	if err != nil {
		panic(err)
	}
	encoded, _ := json.Marshal(map[string]string{"content": res.Content})
	fmt.Println(string(encoded))
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System.Text.Json;
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());

// Read-only repository tools: the sandbox's tools that never mutate the workspace.
using var sandbox = Sandbox.Create(client, new SandboxCreateRequest { RootDir = "." });
var tools = sandbox.AgentTools(new SandboxToolsRequest()).Tools
    .Where(tool => tool.TryGetValue("read_only", out var readOnly) && readOnly.ValueKind == JsonValueKind.True)
    .Select(tool => JsonSerializer.SerializeToElement(tool).Deserialize<ToolDescriptor>()!)
    .ToList();

var response = await client.AgentRunAsync(new AgentRunRequest
{
    AgentName = "ci_runner",
    Model = new ModelConfig { Name = "gpt-4o-mini" },
    SystemPrompt = "Inspect the repo and respond concisely.",
    UserPrompt = "Summarize repository status and open TODOs.",
    Tools = tools,
    MaxTurns = 6,
    // A cost budget needs prices plus their provenance; stale prices are rejected.
    MaxCostUsd = 0.50,
    PromptCostPerMillionTokens = 0.15,
    CompletionCostPerMillionTokens = 0.60,
    CostRateProvenance = new AgentRunRequestCostRateProvenance
    {
        Source = "openai-pricing",
        Revision = "2026-12",
        ExpiresAtUnix = DateTimeOffset.UtcNow.AddDays(1).ToUnixTimeSeconds(),
    },
}, new AgentHandlers());
Console.WriteLine(JsonSerializer.Serialize(new { content = response.Content }));
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.AgentHandlers;
import io.github.ishharness.AgentRunRequest;
import io.github.ishharness.AgentRunRequestCostRateProvenance;
import io.github.ishharness.ClientOptions;
import io.github.ishharness.IshClient;
import io.github.ishharness.ModelConfig;
import io.github.ishharness.Sandbox;
import io.github.ishharness.SandboxCreateRequest;
import io.github.ishharness.SandboxToolsRequest;
import io.github.ishharness.ToolDescriptor;
import java.time.Duration;
import java.time.Instant;
import java.util.List;
import java.util.Map;

public class HeadlessCi {
  public static void main(String[] args) {
    var mapper = new ObjectMapper();
    try (var client = IshClient.open(new ClientOptions());
        // Read-only repository tools: the sandbox's tools that never mutate the workspace.
        var sandbox = Sandbox.create(client, new SandboxCreateRequest().withRootDir("."))) {
      List<ToolDescriptor> tools =
          sandbox.agentTools(new SandboxToolsRequest()).tools().stream()
              .filter(tool -> tool.get("read_only").asBoolean())
              .map(
                  tool ->
                      new ToolDescriptor()
                          .withName(tool.get("name").asText())
                          .withOperation(tool.get("operation").asText())
                          .withDescription(tool.get("description").asText())
                          .withParameters(
                              mapper.convertValue(
                                  tool.get("parameters"), new TypeReference<Map<String, JsonNode>>() {}))
                          .withBasePayload(
                              mapper.convertValue(
                                  tool.get("base_payload"), new TypeReference<Map<String, JsonNode>>() {}))
                          .withResultTextField(tool.get("result_text_field").asText()))
              .toList();

      var request =
          new AgentRunRequest()
              .withAgentName("ci_runner")
              .withModel(new ModelConfig().withName("gpt-4o-mini"))
              .withSystemPrompt("Inspect the repo and respond concisely.")
              .withUserPrompt("Summarize repository status and open TODOs.")
              .withTools(tools)
              .withMaxTurns(6L)
              // A cost budget needs prices plus their provenance; stale prices are rejected.
              .withMaxCostUsd(0.50)
              .withPromptCostPerMillionTokens(0.15)
              .withCompletionCostPerMillionTokens(0.60)
              .withCostRateProvenance(
                  new AgentRunRequestCostRateProvenance()
                      .withSource("openai-pricing")
                      .withRevision("2026-12")
                      .withExpiresAtUnix((double) Instant.now().plus(Duration.ofDays(1)).getEpochSecond()));

      var response = client.agentRunAsync(request, new AgentHandlers(), null).join();
      System.out.println(mapper.createObjectNode().put("content", response.content()));
    }
  }
}
```

</TabItem>
</Tabs>
