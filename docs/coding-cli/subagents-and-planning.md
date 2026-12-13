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
from ish import Agent, AgentRequest, Plan, SubagentDefinition

plan = Plan()
plan.update_steps([
    {"id": "1", "title": "Review auth diff", "status": "in_progress"},
    {"id": "2", "title": "Run test suite", "status": "pending"},
])
print(plan.to_markdown())

async def main() -> None:
    reviewer = SubagentDefinition(
        name="reviewer",
        description="Review proposed edits for edge cases.",
        instructions="Check proposed edits for edge cases.",
        max_turns=4,
    )
    coordinator = Agent(request=AgentRequest(
        agent_name="lead",
        model="gpt-4o-mini",
        instructions="Maintain a plan and delegate code reviews.",
        tools=plan.agent_tools(),
        subagents=[reviewer],
    ))
    result = await coordinator.run_async("Plan a security review for src/auth.py.")
    print(result.content)
    plan.close()

asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { Agent, IshClient, Plan, SubagentDefinition } from "ish-harness";

const client = new IshClient();
const plan = new Plan(client);
const coordinator = new Agent(client, {
  agent_name: "lead",
  model: "gpt-4o-mini",
  instructions: "Maintain a plan and delegate code reviews.",
  tools: plan.agentTools(),
  subagents: [
    new SubagentDefinition({
      name: "reviewer",
      description: "Review proposed edits for edge cases.",
      instructions: "Inspect diffs carefully and list bugs.",
      max_turns: 4,
    }),
  ],
});

try {
  const markdown = plan.updateSteps({ steps: [
    { id: "1", title: "Review auth diff", status: "in_progress" },
    { id: "2", title: "Run test suite", status: "pending" },
  ] });
  console.log(markdown);

  const result = await coordinator.runAsync("Plan a security review for src/auth.ts.");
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

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.NewClient("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	plan, err := ish.NewPlan(c)
	if err != nil {
		panic(err)
	}
	defer plan.Close()

	updated, _ := plan.UpdateSteps(ish.PlanUpdateRequest{Steps: []ish.PlanUpdateRequestStepsItem{
		{Id: new("1"), Title: new("Review auth diff"), Status: new("in_progress")},
		{Id: new("2"), Title: new("Run test suite"), Status: new("pending")},
	}})
	fmt.Println(updated)

	// update_plan descriptor, already bound to this plan's handle.
	planTools, _ := plan.AgentTools()
	tools, _ := ish.ToolFromDescriptors(planTools)

	reviewer, err := ish.NewSubagentDefinition("reviewer", map[string]any{
		"description":  "Review proposed edits for edge cases.",
		"instructions": "Inspect diffs carefully and list bugs.",
		"max_turns":    4,
	})
	if err != nil {
		panic(err)
	}

	res, err := c.Run(context.Background(), ish.AgentRequest{
		Model:        ish.ModelConfigFromName("gpt-4o-mini"),
		Instructions: new("Maintain a plan and delegate code reviews."),
		UserPrompt:   new("Plan a security review for auth.go."),
		Tools:        tools,
		Subagents:    []any{reviewer},
	})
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
using var plan = new Plan(client);

var updated = plan.UpdateSteps(new PlanUpdateRequest
{
    Steps =
    [
        new() { Id = "1", Title = "Review auth diff", Status = "in_progress" },
        new() { Id = "2", Title = "Run test suite", Status = "pending" }
    ]
});
Console.WriteLine(updated);

var agent = new Agent(client, new AgentRequest
{
    Model = "gpt-4o-mini",
    Instructions = "Maintain a plan and delegate code reviews.",
    Tools = Tool.FromDescriptors(plan.AgentTools()),
    Subagents =
    [
        new SubagentDefinition
        {
            Name = "reviewer",
            Description = "Review proposed edits for edge cases.",
            Instructions = "Inspect diffs carefully and list bugs.",
            MaxTurns = 4
        }
    ]
});
var result = await agent.RunAsync("Plan a security review for Auth.cs.");
Console.WriteLine(result.GetProperty("content").GetString());
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.*;
import java.util.List;

public class SubagentsAndPlanExample {
  public static void main(String[] args) {
    try (var client = new IshClient();
        var plan = new Plan(client)) {
      var updated =
          plan.updateSteps(
              PlanUpdateRequest.builder()
                  .steps(
                      List.of(
                          PlanUpdateRequestStepsItem.builder()
                              .id("1").title("Review auth diff").status("in_progress").build(),
                          PlanUpdateRequestStepsItem.builder()
                              .id("2").title("Run test suite").status("pending").build()))
                  .build());
      System.out.println(updated);

      var reviewer =
          new IshClient.SubagentDefinition("reviewer")
              .description("Review proposed edits for edge cases.")
              .instructions("Inspect diffs carefully and list bugs.")
              .maxTurns(4);
      var request =
          new IshClient.AgentRequest("Plan a security review for Auth.java.")
              .model("gpt-4o-mini")
              .instructions("Maintain a plan and delegate code reviews.")
              .addSubagent(reviewer)
              .addTools(IshClient.Tool.fromDescriptors(new ObjectMapper().valueToTree(plan.agentTools())));

      JsonNode result = client.runAsync(request).join();
      System.out.println(result.path("content").asText());
    }
  }
}
```

</TabItem>
</Tabs>
