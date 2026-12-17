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
| Every SDK | `RunnerCheckpointStore` (`get`, `reconcile`, `flush`), created with `RunnerCheckpointStore.create(client, request)` (`RunnerCheckpointStore{}.Create` in Go, `RunnerCheckpointStore::create` in Rust) |

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
import json

from ish import (
    ClientOptions, IshClient, PersistenceCreateRequest, PersistenceFlushRequest, RunnerCheckpointGetRequest,
    RunnerCheckpointReconcileRequest, RunnerCheckpointStore,
)

client = IshClient.open(ClientOptions())
# Agents write these checkpoints when run with persistence_handle and checkpoint_run_id.
with RunnerCheckpointStore.create(client, PersistenceCreateRequest(path="./data/checkpoints.db")) as checkpoints:
    current = checkpoints.get(RunnerCheckpointGetRequest(run_id="cli-run-1")).checkpoint
    print("Current checkpoint:", current)
    if current and current["status"] in ("model_in_flight", "tool_in_flight", "uncertain"):
        # After verifying the interrupted boundary, make the run resumable again.
        checkpoints.reconcile(RunnerCheckpointReconcileRequest(
            run_id="cli-run-1",
            expected_revision=current["revision"],
            sequence=current["sequence"] + 1,
            state=json.loads(current["state_json"]),
        ))
        reconciled = checkpoints.get(RunnerCheckpointGetRequest(run_id="cli-run-1")).checkpoint
        print("Reconciled:", reconciled["status"] if reconciled else None)
    checkpoints.flush(PersistenceFlushRequest())
client.close()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, RunnerCheckpointStore } from "ish-harness";

const client = IshClient.open({});
// Agents write these checkpoints when run with persistence_handle and checkpoint_run_id.
const checkpoints = RunnerCheckpointStore.create(client, { path: "./data/checkpoints.db" });
try {
  const current = checkpoints.get({ run_id: "cli-run-1" }).checkpoint as Record<string, unknown> | undefined;
  console.log("Current checkpoint:", current);
  if (current && ["model_in_flight", "tool_in_flight", "uncertain"].includes(current.status as string)) {
    // After verifying the interrupted boundary, make the run resumable again.
    checkpoints.reconcile({
      run_id: "cli-run-1",
      expected_revision: current.revision as number,
      sequence: (current.sequence as number) + 1,
      state: JSON.parse(current.state_json as string),
    });
    console.log("Reconciled:", (checkpoints.get({ run_id: "cli-run-1" }).checkpoint as Record<string, unknown>).status);
  }
  checkpoints.flush({});
} finally {
  checkpoints.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    ClientOptions, Error, IshClient, PersistenceCreateRequest, PersistenceFlushRequest, RunnerCheckpointGetRequest,
    RunnerCheckpointReconcileRequest, RunnerCheckpointStore,
};
use serde_json::{from_str, Value};

fn main() -> Result<(), Error> {
    let client = IshClient::open(ClientOptions::default())?;
    // Agents write these checkpoints when run with persistence_handle and checkpoint_run_id.
    let checkpoints = RunnerCheckpointStore::create(
        &client,
        PersistenceCreateRequest { path: Some("./data/checkpoints.db".into()), ..Default::default() },
    )?;
    let get = || {
        checkpoints.get(RunnerCheckpointGetRequest { run_id: Some("cli-run-1".into()), ..Default::default() })
    };

    let current = get()?.checkpoint;
    println!("Current checkpoint: {current:?}");
    if let Some(current) = current {
        let status = current["status"].as_str().unwrap_or_default();
        if ["model_in_flight", "tool_in_flight", "uncertain"].contains(&status) {
            // After verifying the interrupted boundary, make the run resumable again.
            let state: Value = from_str(current["state_json"].as_str().unwrap_or("{}")).unwrap_or_default();
            checkpoints.reconcile(RunnerCheckpointReconcileRequest {
                run_id: Some("cli-run-1".into()),
                expected_revision: current["revision"].as_i64(),
                sequence: current["sequence"].as_i64().map(|sequence| sequence + 1),
                state: state.as_object().map(|state| state.clone().into_iter().collect()),
                ..Default::default()
            })?;
            println!("Reconciled: {:?}", get()?.checkpoint.map(|checkpoint| checkpoint["status"].clone()));
        }
    }
    checkpoints.flush(PersistenceFlushRequest::default())?;
    checkpoints.close()?;
    client.close()
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"encoding/json"
	"fmt"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	client, err := ish.NewIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	// Agents write these checkpoints when run with persistence_handle and checkpoint_run_id.
	checkpoints, err := ish.RunnerCheckpointStore{}.Create(client, ish.PersistenceCreateRequest{Path: new("./data/checkpoints.db")})
	if err != nil {
		panic(err)
	}
	defer checkpoints.Close()

	runID := "cli-run-1"
	got, err := checkpoints.Get(ish.RunnerCheckpointGetRequest{RunId: &runID})
	if err != nil {
		panic(err)
	}
	fmt.Println("Current checkpoint:", got.Checkpoint)
	if current, ok := got.Checkpoint.(map[string]any); ok {
		status, _ := current["status"].(string)
		if status == "model_in_flight" || status == "tool_in_flight" || status == "uncertain" {
			// After verifying the interrupted boundary, make the run resumable again.
			var state map[string]any
			if err := json.Unmarshal([]byte(current["state_json"].(string)), &state); err != nil {
				panic(err)
			}
			revision, sequence := int64(current["revision"].(float64)), int64(current["sequence"].(float64))
			reconciled, err := checkpoints.Reconcile(ish.RunnerCheckpointReconcileRequest{
				RunId:            &runID,
				ExpectedRevision: &revision,
				Sequence:         new(sequence + 1),
				State:            state,
			})
			if err != nil {
				panic(err)
			}
			fmt.Println("Reconciled:", reconciled.Checkpoint.(map[string]any)["status"])
		}
	}
	if err := checkpoints.Flush(ish.PersistenceFlushRequest{}); err != nil {
		panic(err)
	}
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System.Text.Json;
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());
// Agents write these checkpoints when run with PersistenceHandle and CheckpointRunId.
using var checkpoints = RunnerCheckpointStore.Create(client, new PersistenceCreateRequest { Path = "./data/checkpoints.db" });

var current = checkpoints.Get(new RunnerCheckpointGetRequest { RunId = "cli-run-1" }).Checkpoint;
Console.WriteLine($"Current checkpoint: {(current is null ? "null" : current.Value.GetRawText())}");
if (current is { } checkpoint && checkpoint.GetProperty("status").GetString() is "model_in_flight" or "tool_in_flight" or "uncertain")
{
    // After verifying the interrupted boundary, make the run resumable again.
    checkpoints.Reconcile(new RunnerCheckpointReconcileRequest
    {
        RunId = "cli-run-1",
        ExpectedRevision = checkpoint.GetProperty("revision").GetInt64(),
        Sequence = checkpoint.GetProperty("sequence").GetInt64() + 1,
        State = JsonDocument.Parse(checkpoint.GetProperty("state_json").GetString()!).RootElement.Clone(),
    });
    var reconciled = checkpoints.Get(new RunnerCheckpointGetRequest { RunId = "cli-run-1" }).Checkpoint!.Value;
    Console.WriteLine($"Reconciled: {reconciled.GetProperty("status").GetString()}");
}
checkpoints.Flush(new PersistenceFlushRequest());
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.ClientOptions;
import io.github.ishharness.IshClient;
import io.github.ishharness.PersistenceCreateRequest;
import io.github.ishharness.PersistenceFlushRequest;
import io.github.ishharness.RunnerCheckpointGetRequest;
import io.github.ishharness.RunnerCheckpointReconcileRequest;
import io.github.ishharness.RunnerCheckpointStore;
import java.util.List;

public class CheckpointRecovery {
  public static void main(String[] args) throws JsonProcessingException {
    var mapper = new ObjectMapper();
    try (var client = IshClient.open(new ClientOptions());
        // Agents write these checkpoints when run with persistenceHandle and checkpointRunId.
        var checkpoints =
            RunnerCheckpointStore.create(client, new PersistenceCreateRequest().withPath("./data/checkpoints.db"))) {
      var current = checkpoints.get(new RunnerCheckpointGetRequest().withRunId("cli-run-1")).getCheckpoint();
      System.out.println("Current checkpoint: " + current);
      if (current != null
          && !current.isNull()
          && List.of("model_in_flight", "tool_in_flight", "uncertain").contains(current.get("status").asText())) {
        // After verifying the interrupted boundary, make the run resumable again.
        checkpoints.reconcile(
            new RunnerCheckpointReconcileRequest()
                .withRunId("cli-run-1")
                .withExpectedRevision(current.get("revision").asLong())
                .withSequence(current.get("sequence").asLong() + 1)
                .withState(mapper.readTree(current.get("state_json").asText())));
        var reconciled = checkpoints.get(new RunnerCheckpointGetRequest().withRunId("cli-run-1")).getCheckpoint();
        System.out.println("Reconciled: " + reconciled.get("status").asText());
      }
      checkpoints.flush(new PersistenceFlushRequest());
    }
  }
}
```

</TabItem>
</Tabs>
