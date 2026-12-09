---
id: subagents-and-planning
title: Subagents and Planning
slug: /coding-cli/subagents-and-planning
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Subagents and Planning

For large repository changes, `ish` hands isolated sub-tasks to child agents
and tracks multi-step progress in a structured plan.

## CLI child agents and planning

In `ish-code`, subagents and planning are on by default (`--subagents`,
`--planner`). Use `/plan` in the REPL to see the plan:

```bash
ish-code code --workspace . --subagents --planner
```

For a simpler single-agent loop, turn either off with `--no-subagents` or
`--no-planner`.

## Programmatic subagents and plans across SDKs

Every SDK pairs a structured plan with Rust-owned subagent delegation:

| SDK | Plan | `update_plan` tool | Subagents |
| --- | --- | --- | --- |
| Python | `Plan` | host `@tool` that calls `plan.update_steps` | `Agent(subagents=[...])` |
| TypeScript | `Plan` | `plan.agentTools()` | `subagents` run option |
| Rust | `PlanState` | `PlanState::update_steps` | `prepare_task_prompt` for child tasks |
| Go, C#, Java | `PlanHandle` from `PlanCreateHandle` | `plan.AgentTools()` | `AgentRunRequest` subagents |

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio
from ish import Agent, OpenAICompatibleModel, Plan, tool

plan = Plan(
    steps=[
        {"id": "1", "description": "Review auth diff", "status": "in_progress"},
        {"id": "2", "description": "Run test suite", "status": "pending"},
    ]
)
print(plan.to_markdown())

@tool(
    name="update_plan",
    description="Replace the plan steps (id, description, status).",
    parameters_schema={
        "type": "object",
        "properties": {"steps": {"type": "array", "items": {"type": "object"}}},
        "required": ["steps"],
    },
)
async def update_plan(steps: list[dict]) -> str:
    plan.update_steps(steps)
    return plan.to_markdown()

async def main() -> None:
    reviewer = Agent(
        name="reviewer",
        model=OpenAICompatibleModel(model="gpt-4o-mini"),
        instructions="Check proposed edits for edge cases.",
    )
    coordinator = Agent(
        name="lead",
        model=OpenAICompatibleModel(model="gpt-4o-mini"),
        instructions="Maintain a plan and delegate code reviews.",
        tools=[update_plan],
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
const coordinator = new Agent();

try {
  const markdown = plan.update([
    { id: "1", title: "Review auth diff", status: "in_progress" },
    { id: "2", title: "Run test suite", status: "pending" },
  ]);
  console.log(markdown);

  const result = await coordinator.run("Plan a security review for src/auth.ts.", {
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
  console.log(result.content);
} finally {
  coordinator.close();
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
	"encoding/json"
	"fmt"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.Open("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	plan, _, err := c.PlanCreateHandle(ish.PlanCreateRequest{})
	if err != nil {
		panic(err)
	}
	defer plan.Close()

	updated, _ := plan.Update(ish.PlanUpdateRequest{Steps: []ish.PlanUpdateRequestStepsItem{
		{Id: new("1"), Title: new("Review auth diff"), Status: new("in_progress")},
		{Id: new("2"), Title: new("Run test suite"), Status: new("pending")},
	}})
	fmt.Println(updated.Markdown)

	// update_plan descriptor, already bound to this plan's handle.
	planTools, _ := plan.AgentTools(ish.PlanAgentToolsRequest{})
	var tools []ish.AgentRunRequestToolsItem
	raw, _ := json.Marshal(planTools.Tools)
	_ = json.Unmarshal(raw, &tools)

	res, err := c.Run(context.Background(), ish.AgentRequest{Request: ish.AgentRunRequest{
		Model:        &ish.AgentRunRequestModel{Provider: new(ish.AgentRunRequestModelProviderOpenaiChat), Name: new("gpt-4o-mini")},
		SystemPrompt: new("Maintain a plan and delegate code reviews."),
		UserPrompt:   new("Plan a security review for auth.go."),
		Tools:        tools,
		Subagents: []ish.AgentRunRequestSubagentsItem{{
			Name:         "reviewer",
			Description:  new("Review proposed edits for edge cases."),
			Instructions: new("Inspect diffs carefully and list bugs."),
			MaxTurns:     new(int64(4)),
		}},
	}})
	if err != nil {
		panic(err)
	}
	fmt.Println(res.Content)
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();
using var plan = client.PlanCreateHandle();

var updated = plan.Update(new PlanUpdateRequest
{
    Steps =
    [
        new() { Id = "1", Title = "Review auth diff", Status = "in_progress" },
        new() { Id = "2", Title = "Run test suite", Status = "pending" }
    ]
});
Console.WriteLine(updated.Markdown);

var result = client.Run(new AgentRunRequest
{
    Model = new AgentModel { Provider = "openai_chat", Name = "gpt-4o-mini" },
    SystemPrompt = "Maintain a plan and delegate code reviews.",
    UserPrompt = "Plan a security review for Auth.cs.",
    Tools = AgentTool.FromDescriptors(plan.AgentTools().Tools),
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
import io.github.ishharness.*;
import java.util.List;

public class SubagentsAndPlanExample {
  public static void main(String[] args) {
    try (var client = IshClient.load();
        var plan = client.ops().planCreateHandle()) {
      var updated =
          plan.update(
              PlanUpdateRequest.builder()
                  .steps(
                      List.of(
                          PlanUpdateRequestStepsItem.builder()
                              .id("1").title("Review auth diff").status("in_progress").build(),
                          PlanUpdateRequestStepsItem.builder()
                              .id("2").title("Run test suite").status("pending").build()))
                  .build());
      System.out.println(updated.markdown());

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
      for (var tool : plan.agentTools().tools()) {
        request.operationTool(IshJson.MAPPER.<JsonNode>valueToTree(tool));
      }

      JsonNode result = client.runAgent(request);
      System.out.println(result.path("content").asText());
    }
  }
}
```

</TabItem>
</Tabs>
