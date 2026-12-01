---
id: subagents-and-planning
title: Subagents and Planning
slug: /coding-cli/subagents-and-planning
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Subagents and Planning

For large repository changes, `ish` delegates isolated sub-tasks to child agents and tracks multi-step progress in a structured `Plan`.

## CLI child agents and planning

In `ish-code`, subagents and planning are enabled by default (`--subagents`, `--planner`) and the plan can be inspected interactively with `/plan`:

```bash
ish-code code --workspace . --subagents --planner
```

Disable either feature for simpler single-agent loops with `--no-subagents` or `--no-planner`.

## Programmatic subagents and plans across SDKs

Wire structured plans (`Plan` / `PlanState` and `update_plan` tools) alongside Rust-owned child `Subagent` delegation across all six SDKs:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
from ish import Agent, OpenAICompatibleModel, PlanningInterceptor
from ish.primitives.interceptors import Plan

async def main() -> None:
    plan = Plan(
        steps=[
            {"id": "1", "description": "Review auth diff", "status": "in_progress"},
            {"id": "2", "description": "Run test suite", "status": "pending"},
        ]
    )
    print(plan.to_markdown())

    reviewer = Agent(
        name="reviewer",
        model=OpenAICompatibleModel(model="gpt-4o-mini"),
        instructions="Check proposed edits for edge cases.",
    )
    planner_hook = PlanningInterceptor()
    coordinator = Agent(
        name="lead",
        model=OpenAICompatibleModel(model="gpt-4o-mini"),
        instructions="Maintain a plan and delegate code reviews.",
        tools=[planner_hook.get_tool()],
        subagents=[reviewer],
    )
    result = await coordinator.run("Plan a security review for src/auth.py.")
    print(result.content)

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { Agent, IshClient, Plan } from "ish-harness";

const client = new IshClient();
const plan = new Plan(client);

try {
  const markdown = plan.update([
    { id: "1", title: "Review auth diff", status: "in_progress" },
    { id: "2", title: "Run test suite", status: "pending" },
  ]);
  console.log(markdown);

  const coordinator = new Agent({
    name: "lead",
    model: { provider: "openai_chat", name: "gpt-4o-mini" },
    instructions: "Maintain a plan and delegate code reviews.",
    tools: plan.agentTools(),
    subagents: [
      {
        name: "reviewer",
        description: "Review proposed edits for edge cases.",
        instructions: "Inspect diffs carefully and list bugs.",
        max_turns: 4,
      },
    ],
  });
  const result = await coordinator.run("Plan a security review for src/auth.ts.");
  console.log(result.content);
} finally {
  plan.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::engine::plan::PlanState;
use ish_harness::engine::subagents::prepare_task_prompt;

fn main() {
    let plan = PlanState::new();
    plan.update_steps(vec![
        ("1".into(), "Review auth diff".into(), "in_progress".into(), None),
        ("2".into(), "Run test suite".into(), "pending".into(), None),
    ]);
    println!("{}", plan.to_markdown());

    let source_data = vec![("auth_rs".into(), "fn verify_token() -> bool { true }".into())];
    let task_payload = prepare_task_prompt(
        "Review auth_rs for token validation bugs",
        &source_data,
        true,
        "Inspect security edge cases.",
    );
    println!("Delegation payload: {task_payload}");
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"context"
	"fmt"

	ish "github.com/ish-harness/ish-harness/sdks/go"
)

func main() {
	client, err := ish.NewClient()
	if err != nil {
		panic(err)
	}
	defer client.Close()

	plan, err := ish.NewPlan(client)
	if err != nil {
		panic(err)
	}
	defer plan.Close()

	markdown, _ := plan.Update([]ish.PlanStep{
		{ID: "1", Title: "Review auth diff", Status: "in_progress"},
		{ID: "2", Title: "Run test suite", Status: "pending"},
	})
	fmt.Println(markdown)

	planTools, _ := plan.AgentTools()
	agent := ish.NewAgent(client, ish.AgentRunRequest{
		Model:        &ish.AgentModel{Provider: "openai_chat", Name: "gpt-4o-mini"},
		SystemPrompt: ish.StringPtr("Maintain a plan and delegate code reviews."),
		Tools:        planTools,
		Subagents: []ish.AgentSubagent{
			{
				Name:         "reviewer",
				Description:  "Review proposed edits for edge cases.",
				Instructions: "Inspect diffs carefully and list bugs.",
				MaxTurns:     ish.IntPtr(4),
			},
		},
	})
	res, err := agent.Run(context.Background(), "Plan a security review for auth.go.")
	if err != nil {
		panic(err)
	}
	fmt.Println(res["content"])
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();
using var plan = new Plan(client);

var markdown = plan.Update(
[
    JsonDocument.Parse("""{"id":"1","title":"Review auth diff","status":"in_progress"}""").RootElement,
    JsonDocument.Parse("""{"id":"2","title":"Run test suite","status":"pending"}""").RootElement
]);
Console.WriteLine(markdown);

var result = client.Run(new AgentRunRequest
{
    Model = new AgentModel { Provider = "openai_chat", Name = "gpt-4o-mini" },
    SystemPrompt = "Maintain a plan and delegate code reviews.",
    UserPrompt = "Plan a security review for Auth.cs.",
    Tools = plan.AgentTools(),
    Subagents =
    [
        new AgentSubagent
        {
            Name = "reviewer",
            Description = "Review proposed edits for edge cases.",
            Instructions = "Inspect diffs carefully and list bugs.",
            MaxTurns = 4
        }
    ]
});
Console.WriteLine(result.GetProperty("content").GetString());
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.IshClient;
import io.github.ishharness.Plan;
import java.nio.file.Path;
import java.util.List;

public class SubagentsAndPlanExample {
  public static void main(String[] args) throws Exception {
    var mapper = new ObjectMapper();
    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")));
        var plan = new Plan(client)) {
      String markdown =
          plan.update(
              List.of(
                  mapper.readTree("{\"id\":\"1\",\"title\":\"Review auth diff\",\"status\":\"in_progress\"}"),
                  mapper.readTree("{\"id\":\"2\",\"title\":\"Run test suite\",\"status\":\"pending\"}")));
      System.out.println(markdown);

      var reviewer =
          new IshClient.AgentSubagent("reviewer", "Inspect diffs carefully and list bugs.")
              .description("Review proposed edits for edge cases.")
              .maxTurns(4);
      var request =
          new IshClient.AgentRequest(
                  "gpt-4o-mini",
                  "Maintain a plan and delegate code reviews.",
                  "Plan a security review for Auth.java.")
              .provider("openai_chat")
              .subagents(List.of(reviewer));
      for (JsonNode tool : plan.agentTools()) {
        request.operationTool(tool);
      }

      JsonNode result = client.runAgent(request);
      System.out.println(result.path("content").asText());
    }
  }
}
```

</TabItem>
</Tabs>
