---
id: workflows-and-undo
title: Session Controls and Recovery
slug: /coding-cli/workflows-and-undo
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Session Controls and Recovery

Long coding sessions rely on fast rollback and durable checkpoints so interrupted runs can resume cleanly.

## `/undo`

Inside the `ish-code` interactive session, `/undo` restores the Git workspace state captured immediately before the latest agent turn. It uses `git stash` internally and leaves the checkpoint stash available.

## Other session commands

- `/compact` — compact older message turns with `ContextCompactor`.
- `/clear` — reset active conversation messages.

## Programmatic checkpoints and state recovery

While workspace undo shortcuts live in `ish-code`, every SDK shares Rust's `RunnerCheckpointStore` (`SqliteWalLogger::get_runner_checkpoint` / `reconcile_runner_checkpoint`) to store revision-checked run state in SQLite WAL storage:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish import RunnerCheckpointStore, SQLiteLogger

logger = SQLiteLogger(db_path="./data/checkpoints.db")
checkpoints = RunnerCheckpointStore(logger)

updated = checkpoints.reconcile(
    run_id="cli-run-1",
    expected_revision=0,
    sequence=1,
    state={"phase": "edit", "files": ["src/app.py"]},
)
print("Saved checkpoint:", checkpoints.get("cli-run-1"))
checkpoints.flush()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient, RunnerCheckpointStore } from "ish-harness";

const client = new IshClient();
const checkpoints = new RunnerCheckpointStore(client, "./data/checkpoints.db");

try {
  checkpoints.reconcile("cli-run-1", 0, 1, {
    phase: "edit",
    files: ["src/app.ts"],
  });
  console.log("Saved checkpoint:", checkpoints.get("cli-run-1"));
  checkpoints.flush();
} finally {
  checkpoints.close();
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::persistence::SqliteWalLogger;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let logger = SqliteWalLogger::new("./data/checkpoints.db")?;

    let saved = logger
        .reconcile_runner_checkpoint(
            "cli-run-1",
            0,
            1,
            r#"{"phase":"edit","files":["src/main.rs"]}"#,
            1.0,
        )
        .map_err(|e| format!("reconcile error: {e}"))?;
    println!("Saved revision: {}", saved.revision);

    let loaded = logger
        .get_runner_checkpoint("cli-run-1")
        .map_err(|e| format!("get error: {e}"))?;
    println!("Loaded checkpoint: {loaded:?}");
    Ok(())
}
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"fmt"

	ish "github.com/ish-harness/ish-harness/sdks/go"
)

func main() {
	client, err := ish.NewClient()
	if err != nil {
		panic(err)
	}
	defer client.Close()

	checkpoints, err := ish.NewRunnerCheckpointStore(client, "./data/checkpoints.db")
	if err != nil {
		panic(err)
	}
	defer checkpoints.Close()

	_, err = checkpoints.Reconcile("cli-run-1", 0, 1, map[string]any{
		"phase": "edit",
		"files": []string{"main.go"},
	})
	if err != nil {
		panic(err)
	}

	loaded, found, err := checkpoints.Get("cli-run-1")
	if err != nil {
		panic(err)
	}
	fmt.Println("Checkpoint found:", found, loaded)
	_ = checkpoints.Flush()
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();
using var checkpoints = new RunnerCheckpointStore(client, "./data/checkpoints.db");

var state = JsonDocument.Parse("""{"phase":"edit","files":["Program.cs"]}""").RootElement;
checkpoints.Reconcile("cli-run-1", expectedRevision: 0, sequence: 1, state: state);

Console.WriteLine("Saved checkpoint: " + checkpoints.Get("cli-run-1"));
checkpoints.Flush();
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.IshClient;
import io.github.ishharness.RunnerCheckpointStore;
import java.nio.file.Path;

public class CheckpointRecoveryExample {
  public static void main(String[] args) throws Exception {
    var mapper = new ObjectMapper();
    var state = mapper.readTree("{\"phase\":\"edit\",\"files\":[\"App.java\"]}");

    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")));
        var checkpoints = new RunnerCheckpointStore(client, "./data/checkpoints.db")) {
      checkpoints.reconcile("cli-run-1", 0L, 1L, state);
      System.out.println("Saved checkpoint: " + checkpoints.get("cli-run-1"));
      checkpoints.flush();
    }
  }
}
```

</TabItem>
</Tabs>
