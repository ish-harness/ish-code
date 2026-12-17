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
| Python | `Plan.create(client, request)` | `plan.agent_tools(...)` | `AgentRunRequest.subagents` |
| TypeScript | `Plan.create(client, request)` | `plan.agentTools(...)` | `AgentRunRequest.subagents` |
| Rust | `Plan::create(&client, request)` | `plan.agent_tools(...)` | `AgentRunRequest.subagents` |
| Go | `ish.Plan{}.Create(client, request)` | `plan.AgentTools(...)` | `AgentRunRequest.Subagents` |
| C# | `Plan.Create(client, request)` | `plan.AgentTools(...)` | `AgentRunRequest.Subagents` |
| Java | `Plan.create(client, request)` | `plan.agentTools(...)` | `AgentRunRequest.withSubagents(...)` |

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import asyncio

from ish import (
    AgentHandlers, AgentRunRequest, ClientOptions, IshClient, ModelConfig, Plan, PlanAgentToolsRequest,
    PlanCreateRequest, PlanMarkdownRequest, PlanStepUpdate, PlanUpdateRequest, SubagentDefinition,
)


async def main() -> None:
    client = await IshClient.open_async(ClientOptions())
    async with await Plan.create_async(client, PlanCreateRequest()) as plan:
        await plan.update_steps_async(PlanUpdateRequest(steps=[
            PlanStepUpdate(id="1", title="Review auth diff", status="in_progress"),
            PlanStepUpdate(id="2", title="Run test suite", status="pending"),
        ]))
        print((await plan.to_markdown_async(PlanMarkdownRequest())).markdown)

        plan_tools = (await plan.agent_tools_async(PlanAgentToolsRequest())).tools
        response = await client.agent_run_async(
            AgentRunRequest(
                agent_name="lead",
                model=ModelConfig(name="gpt-4o-mini"),
                system_prompt="Maintain a plan and delegate code reviews.",
                user_prompt="Plan a security review for src/auth.py.",
                tools=plan_tools,
                subagents=[SubagentDefinition(
                    name="reviewer",
                    description="Review proposed edits for edge cases.",
                    instructions="Check proposed edits for edge cases.",
                    max_turns=4,
                )],
            ),
            AgentHandlers(),
        )
        print(response.content)
    await client.close_async()


asyncio.run(main())
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, Plan, type ToolDescriptor } from "ish-harness";

const noHandlers = { tools: [], workflows: [], hostSubagents: [], hostPersistence: {} };
const client = IshClient.open({});
const plan = Plan.create(client, {});
try {
  plan.updateSteps({
    steps: [
      { id: "1", title: "Review auth diff", status: "in_progress" },
      { id: "2", title: "Run test suite", status: "pending" },
    ],
  });
  console.log(plan.toMarkdown({}).markdown);

  const response = await client.agentRunAsync(
    {
      agent_name: "lead",
      model: { name: "gpt-4o-mini" },
      system_prompt: "Maintain a plan and delegate code reviews.",
      user_prompt: "Plan a security review for src/auth.py.",
      tools: plan.agentTools({}).tools as ToolDescriptor[],
      subagents: [
        {
          name: "reviewer",
          description: "Review proposed edits for edge cases.",
          instructions: "Check proposed edits for edge cases.",
          max_turns: 4,
        },
      ],
    },
    noHandlers,
  );
  console.log(response.content);
} finally {
  plan.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    AgentHandlers, AgentRunRequest, ClientOptions, IshClient, ModelConfig, Plan, PlanAgentToolsRequest,
    PlanCreateRequest, PlanMarkdownRequest, PlanStepUpdate, PlanUpdateRequest, SubagentDefinition,
};

fn step(id: &str, title: &str, status: &str) -> PlanStepUpdate {
    PlanStepUpdate {
        id: Some(id.into()),
        title: Some(title.into()),
        status: Some(status.into()),
        ..Default::default()
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = IshClient::open_async(ClientOptions::default()).await?;
    let plan = Plan::create_async(&client, PlanCreateRequest::default()).await?;
    plan.update_steps_async(PlanUpdateRequest {
        steps: Some(vec![
            step("1", "Review auth diff", "in_progress"),
            step("2", "Run test suite", "pending"),
        ]),
        ..Default::default()
    })
    .await?;
    println!("{}", plan.to_markdown_async(PlanMarkdownRequest::default()).await?.markdown.unwrap_or_default());

    let tools = plan.agent_tools_async(PlanAgentToolsRequest::default()).await?.tools;
    let response = client
        .agent_run_async(
            AgentRunRequest {
                agent_name: Some("lead".into()),
                model: Some(ModelConfig { name: Some("gpt-4o-mini".into()), ..Default::default() }),
                system_prompt: Some("Maintain a plan and delegate code reviews.".into()),
                user_prompt: Some("Plan a security review for src/auth.py.".into()),
                tools,
                subagents: Some(vec![SubagentDefinition {
                    name: Some("reviewer".into()),
                    description: Some("Review proposed edits for edge cases.".into()),
                    instructions: Some("Check proposed edits for edge cases.".into()),
                    max_turns: Some(4),
                    ..Default::default()
                }]),
                ..Default::default()
            },
            AgentHandlers::default(),
            None,
        )
        .await?;
    println!("{}", response.content.unwrap_or_default());
    plan.close_async().await?;
    client.close_async().await?;
    Ok(())
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"fmt"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	client, err := ish.NewIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	plan, err := ish.Plan{}.Create(client, ish.PlanCreateRequest{})
	if err != nil {
		panic(err)
	}
	defer plan.Close()
	if _, err := plan.UpdateSteps(ish.PlanUpdateRequest{Steps: []ish.PlanStepUpdate{
		{Id: new("1"), Title: new("Review auth diff"), Status: new("in_progress")},
		{Id: new("2"), Title: new("Run test suite"), Status: new("pending")},
	}}); err != nil {
		panic(err)
	}
	markdown, err := plan.ToMarkdown(ish.PlanMarkdownRequest{})
	if err != nil {
		panic(err)
	}
	fmt.Println(*markdown.Markdown)

	planTools, err := plan.AgentTools(ish.PlanAgentToolsRequest{})
	if err != nil {
		panic(err)
	}
	tools := planTools.Tools

	response, err := client.AgentRun(ish.AgentRunRequest{
		AgentName:    new("lead"),
		Model:        &ish.ModelConfig{Name: new("gpt-4o-mini")},
		SystemPrompt: new("Maintain a plan and delegate code reviews."),
		UserPrompt:   new("Plan a security review for src/auth.py."),
		Tools:        tools,
		Subagents: []ish.SubagentDefinition{{
			Name:         new("reviewer"),
			Description:  new("Review proposed edits for edge cases."),
			Instructions: new("Check proposed edits for edge cases."),
			MaxTurns:     new(int64(4)),
		}},
	}, ish.AgentHandlers{}, nil)
	if err != nil {
		panic(err)
	}
	fmt.Println(*response.Content)
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());
using var plan = Plan.Create(client, new PlanCreateRequest());
plan.UpdateSteps(new PlanUpdateRequest
{
    Steps =
    [
        new PlanStepUpdate { Id = "1", Title = "Review auth diff", Status = "in_progress" },
        new PlanStepUpdate { Id = "2", Title = "Run test suite", Status = "pending" },
    ],
});
Console.WriteLine(plan.ToMarkdown(new PlanMarkdownRequest()).Markdown);

var tools = plan.AgentTools(new PlanAgentToolsRequest()).Tools;

var response = await client.AgentRunAsync(new AgentRunRequest
{
    AgentName = "lead",
    Model = new ModelConfig { Name = "gpt-4o-mini" },
    SystemPrompt = "Maintain a plan and delegate code reviews.",
    UserPrompt = "Plan a security review for src/auth.py.",
    Tools = tools,
    Subagents =
    [
        new SubagentDefinition
        {
            Name = "reviewer",
            Description = "Review proposed edits for edge cases.",
            Instructions = "Check proposed edits for edge cases.",
            MaxTurns = 4,
        },
    ],
}, new AgentHandlers());
Console.WriteLine(response.Content);
```

</TabItem>
<TabItem value="java" label="Java">

```java
import io.github.ishharness.AgentHandlers;
import io.github.ishharness.AgentRunRequest;
import io.github.ishharness.ClientOptions;
import io.github.ishharness.IshClient;
import io.github.ishharness.ModelConfig;
import io.github.ishharness.Plan;
import io.github.ishharness.PlanAgentToolsRequest;
import io.github.ishharness.PlanCreateRequest;
import io.github.ishharness.PlanMarkdownRequest;
import io.github.ishharness.PlanStepUpdate;
import io.github.ishharness.PlanUpdateRequest;
import io.github.ishharness.SubagentDefinition;
import io.github.ishharness.ToolDescriptor;
import java.util.List;

public class PlanAndSubagents {
  public static void main(String[] args) {
    try (var client = IshClient.open(new ClientOptions());
        var plan = Plan.create(client, new PlanCreateRequest())) {
      plan.updateSteps(
          new PlanUpdateRequest()
              .withSteps(
                  List.of(
                      new PlanStepUpdate().withId("1").withTitle("Review auth diff").withStatus("in_progress"),
                      new PlanStepUpdate().withId("2").withTitle("Run test suite").withStatus("pending"))));
      System.out.println(plan.toMarkdown(new PlanMarkdownRequest()).getMarkdown());

      List<ToolDescriptor> tools = plan.agentTools(new PlanAgentToolsRequest()).getTools();

      var response =
          client.agentRun(
              new AgentRunRequest()
                  .withAgentName("lead")
                  .withModel(new ModelConfig().withName("gpt-4o-mini"))
                  .withSystemPrompt("Maintain a plan and delegate code reviews.")
                  .withUserPrompt("Plan a security review for src/auth.py.")
                  .withTools(tools)
                  .withSubagents(
                      List.of(
                          new SubagentDefinition()
                              .withName("reviewer")
                              .withDescription("Review proposed edits for edge cases.")
                              .withInstructions("Check proposed edits for edge cases.")
                              .withMaxTurns(4L))),
              new AgentHandlers(),
              null);
      System.out.println(response.getContent());
    }
  }
}
```

</TabItem>
</Tabs>
