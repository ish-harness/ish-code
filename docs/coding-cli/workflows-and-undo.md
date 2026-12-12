---
id: workflows-and-undo
title: Session Controls and Recovery
slug: /coding-cli/workflows-and-undo
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Session Controls and Recovery

Long coding sessions rely on fast rollback and durable checkpoints, so an
interrupted run can resume cleanly.

## `/undo`

Inside the `ish-code` interactive session, `/undo` restores the Git workspace
state captured just before the latest agent turn. It uses `git stash` and
leaves the checkpoint stash in place.

## Other session commands

- `/compact` — compact older message turns (`context.compact_messages`).
- `/clear` — reset active conversation messages.

## Programmatic checkpoints and state recovery

Workspace undo lives in `ish-code`. Run checkpoints live in the Rust core and
are stored in SQLite WAL storage:

1. An agent run writes checkpoints when it gets a persistence store and a
   `checkpoint_run_id`.
2. Read one back with the runner checkpoint `get` call.
3. If the run stopped mid-step (`model_in_flight`, `tool_in_flight` or
   `uncertain`), resolve it with `reconcile`, passing the stored revision.
4. Start the run again with `resume_checkpoint` set.

`reconcile` only resolves an interrupted checkpoint; it cannot create one.

| SDK | Checkpoint API |
| --- | --- |
| Python, TypeScript | `RunnerCheckpointStore` (`get`, `reconcile`) |
| Rust | `SqliteWalLogger::get_runner_checkpoint` / `reconcile_runner_checkpoint` |
| Go, C#, Java | `PersistenceStore` with `RunnerCheckpointGet` / `RunnerCheckpointReconcile` |

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import json
from ish import RunnerCheckpointStore, SQLiteLogger

# Agents write these checkpoints when run with persistence=logger and checkpoint_run_id=...
logger = SQLiteLogger(db_path="./data/checkpoints.db")
checkpoints = RunnerCheckpointStore(logger)

current = checkpoints.get("cli-run-1")
print("Current checkpoint:", current)
if current and current["status"] in ("model_in_flight", "tool_in_flight", "uncertain"):
    # After verifying the interrupted boundary, make the run resumable again.
    checkpoints.reconcile(
        run_id="cli-run-1",
        expected_revision=current["revision"],
        sequence=current["sequence"] + 1,
        state=json.loads(current["state_json"]),
    )
    print("Reconciled:", checkpoints.get("cli-run-1")["status"])
checkpoints.flush()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, RunnerCheckpointStore, type JsonObject } from "ish-harness";

// Agents write these checkpoints when run with checkpoint_run_id and persistence.
const client = new IshClient();
const checkpoints = new RunnerCheckpointStore(client, "./data/checkpoints.db");

try {
  const current = checkpoints.get("cli-run-1");
  console.log("Current checkpoint:", current);
  const interrupted = ["model_in_flight", "tool_in_flight", "uncertain"];
  if (current && interrupted.includes(current.status as string)) {
    // After verifying the interrupted boundary, make the run resumable again.
    checkpoints.reconcile(
      "cli-run-1",
      current.revision as number,
      (current.sequence as number) + 1,
      JSON.parse(current.state_json as string) as JsonObject,
    );
    console.log("Reconciled:", checkpoints.get("cli-run-1")?.status);
  }
  checkpoints.flush();
} finally {
  checkpoints.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::persistence::{RunnerCheckpointStatus, SqliteWalLogger};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let logger = SqliteWalLogger::new("./data/checkpoints.db")?;
    let state = r#"{"checkpoint_version":1,"phase":"edit","files":["src/main.rs"]}"#;

    // The runner writes a revision-checked checkpoint at each model/tool boundary.
    let ready = logger.save_runner_checkpoint(
        "cli-run-1", None, 0, RunnerCheckpointStatus::Ready, state, 1.0,
    )?;
    let interrupted = logger.save_runner_checkpoint(
        "cli-run-1",
        Some(ready.revision),
        1,
        RunnerCheckpointStatus::ToolInFlight,
        state,
        2.0,
    )?;

    // After verifying the interrupted tool call, make the run resumable again.
    let saved = logger.reconcile_runner_checkpoint(
        "cli-run-1",
        interrupted.revision,
        interrupted.sequence + 1,
        state,
        3.0,
    )?;
    println!("Saved revision: {} ({:?})", saved.revision, saved.status);

    let loaded = logger.get_runner_checkpoint("cli-run-1")?;
    println!("Loaded checkpoint: {loaded:?}");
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

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.Open("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	store, err := ish.NewPersistenceStore(c, ish.PersistenceCreateRequest{Path: new("./data/checkpoints.db")})
	if err != nil {
		panic(err)
	}
	defer store.Close()

	// Naming a checkpoint run id makes Rust save revision-checked state at every safe boundary.
	run := ish.AgentRunRequest{
		Model:             &ish.AgentRunRequestModel{Provider: new(ish.AgentRunRequestModelProviderOpenaiChat), Name: new("gpt-4o-mini")},
		UserPrompt:        new("Apply the refactor in main.go."),
		PersistenceHandle: &store.Handle,
		CheckpointRunId:   new("cli-run-1"),
	}
	if _, err := c.Run(context.Background(), ish.AgentRequest{Request: run}); err != nil {
		fmt.Println("run interrupted:", err)
	}

	got, err := c.RunnerCheckpointGet(ish.RunnerCheckpointGetRequest{Handle: store.Handle, RunId: "cli-run-1"})
	if err != nil || got.Checkpoint == nil {
		panic(fmt.Sprint("no checkpoint: ", err))
	}
	cp := got.Checkpoint
	num := func(v any) int64 { n, _ := v.(json.Number).Int64(); return n }
	fmt.Println("Checkpoint:", cp["status"], "revision", cp["revision"])

	if cp["status"] != "ready" && cp["status"] != "completed" {
		// After verifying the in-flight model/tool outcome, mark the boundary ready and resume.
		var state map[string]any
		_ = json.Unmarshal([]byte(cp["state_json"].(string)), &state)
		_, err = c.RunnerCheckpointReconcile(ish.RunnerCheckpointReconcileRequest{
			Handle: store.Handle, RunId: "cli-run-1", State: state,
			ExpectedRevision: num(cp["revision"]), Sequence: num(cp["sequence"]),
		})
		if err == nil {
			run.ResumeCheckpoint = new(true)
			_, err = c.Run(context.Background(), ish.AgentRequest{Request: run})
		}
		fmt.Println("resumed:", err == nil)
	}
	_, _ = store.Flush()
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using System.Collections.Generic;
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();
using var store = new PersistenceStore(client, new PersistenceCreateRequest { Path = "./data/checkpoints.db" });

// Rust checkpoints every step of the run in the store under CheckpointRunId.
var request = new AgentRunRequest
{
    Model = new AgentModel { Provider = "openai_chat", Name = "gpt-4o-mini" },
    UserPrompt = "Apply the planned edit to Program.cs.",
    PersistenceHandle = store.Handle,
    CheckpointRunId = "cli-run-1",
    ExecutionFingerprint = "gpt-4o-mini-v1"
};
try { client.Run(request); }
catch (IshException e) { Console.WriteLine("Run interrupted: " + e.Message); }

var saved = client.RunnerCheckpointGet(new RunnerCheckpointGetRequest { Handle = store.Handle, RunId = "cli-run-1" });
var checkpoint = JsonSerializer.SerializeToElement(saved.Checkpoint);
Console.WriteLine("Saved checkpoint: " + checkpoint.GetProperty("status"));

if (checkpoint.GetProperty("status").GetString() == "model_in_flight")
{
    // The crash left a model call unconfirmed: mark the checkpoint ready to retry it.
    var sequence = checkpoint.GetProperty("sequence").GetInt64() + 1;
    var state = JsonSerializer.Deserialize<Dictionary<string, object?>>(checkpoint.GetProperty("state_json").GetString()!)!;
    state["sequence"] = sequence;
    client.RunnerCheckpointReconcile(new RunnerCheckpointReconcileRequest
    {
        Handle = store.Handle,
        RunId = "cli-run-1",
        ExpectedRevision = checkpoint.GetProperty("revision").GetInt64(),
        Sequence = sequence,
        State = state
    });
}

var resumed = client.Run(request with { ResumeCheckpoint = true });
Console.WriteLine(resumed.GetProperty("content").GetString());
store.Flush();
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.core.type.TypeReference;
import io.github.ishharness.*;
import java.util.Map;
import java.util.function.Supplier;

public class CheckpointRecoveryExample {
  public static void main(String[] args) throws Exception {
    try (var client = IshClient.load();
        var store = new PersistenceStore(client.ops(),
            PersistenceCreateRequest.builder().path("./data/checkpoints.db").build())) {
      // Rust checkpoints every step of the run in the store under checkpointRunId.
      Supplier<IshClient.AgentRequest> request = () ->
          new IshClient.AgentRequest("gpt-4o-mini", "Be concise.", "Apply the planned edit to App.java.")
              .provider("openai_chat")
              .persistenceHandle(store.handle())
              .checkpointRunId("cli-run-1")
              .executionFingerprint("gpt-4o-mini-v1");
      try {
        client.runAgent(request.get());
      } catch (IshException e) {
        System.out.println("Run interrupted: " + e.getMessage());
      }

      var checkpoint = client.ops().runnerCheckpointGet(
          RunnerCheckpointGetRequest.builder().handle(store.handle()).runId("cli-run-1").build()).checkpoint();
      System.out.println("Saved checkpoint: " + checkpoint.get("status"));

      if ("model_in_flight".equals(checkpoint.get("status"))) {
        // The crash left a model call unconfirmed: mark the checkpoint ready to retry it.
        long sequence = ((Number) checkpoint.get("sequence")).longValue() + 1;
        Map<String, Object> state = IshJson.MAPPER.readValue(
            (String) checkpoint.get("state_json"), new TypeReference<Map<String, Object>>() {});
        state.put("sequence", sequence);
        client.ops().runnerCheckpointReconcile(RunnerCheckpointReconcileRequest.builder()
            .handle(store.handle())
            .runId("cli-run-1")
            .expectedRevision(((Number) checkpoint.get("revision")).longValue())
            .sequence(sequence)
            .state(state)
            .build());
      }

      var resumed = client.runAgent(request.get().resumeCheckpoint(true));
      System.out.println(resumed.path("content").asText());
      store.flush();
    }
  }
}
```

</TabItem>
</Tabs>
