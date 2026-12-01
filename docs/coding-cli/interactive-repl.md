---
id: interactive-repl
title: Interactive REPL and Commands
slug: /coding-cli/interactive-repl
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Interactive REPL and Commands

Launch the interactive terminal coding session (`ish-code`):

```bash
ish-code code --workspace . --model gpt-4o-mini
```

Inside the REPL, the agent inspects files, proposes edits, tracks plans, and enforces your chosen approval mode before mutating files or running commands.

## Slash commands

| Command | Purpose |
| :--- | :--- |
| `/help` | Show available REPL commands and shortcuts |
| `/model` | Show the selected model; changing models requires restarting with `--model` |
| `/plan` | Display or inspect the current structured plan (`Plan`) |
| `/compact` | Compact conversation history via `ContextCompactor` |
| `/undo` | Revert the latest session edit checkpoint |
| `/clear` | Clear active conversation history |
| `/status` | Show the workspace and conversation message count |
| `/context` / `/skills` | Inspect loaded workspace context and skills |
| `/exit` | Exit the coding REPL |

## Programmatic session compaction (`ContextCompactor`)

The interactive REPL runs in the native Rust `ish-code` binary. Every SDK exposes the same Rust-backed `ContextCompactor` (`context.compact_messages`) used by `/compact` to trim long multi-turn histories while keeping the initial system context and most recent turns intact:

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish.context import ContextCompactor

history = [
    {"role": "system", "content": "You are a coding assistant."},
    {"role": "user", "content": "Inspect module A"},
    {"role": "assistant", "content": "Module A reviewed."},
    {"role": "user", "content": "Inspect module B"},
    {"role": "assistant", "content": "Module B reviewed."},
    {"role": "user", "content": "Fix failing test"},
]

compacted = ContextCompactor.compact(
    history,
    max_messages=4,
    keep_first=1,
    keep_last=2,
)
print(f"Compacted from {len(history)} to {len(compacted)} messages")
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { ContextCompactor, IshClient } from "ish-harness";

const client = new IshClient();
try {
  const history = [
    { role: "system", content: "You are a coding assistant." },
    { role: "user", content: "Inspect module A" },
    { role: "assistant", content: "Module A reviewed." },
    { role: "user", content: "Inspect module B" },
    { role: "assistant", content: "Module B reviewed." },
    { role: "user", content: "Fix failing test" },
  ];

  const compacted = ContextCompactor.compact(client, history, {
    max_messages: 4,
    keep_first: 1,
    keep_last: 2,
  });
  console.log(`Compacted from ${history.length} to ${compacted.length} messages`);
} finally {
  client.close();
}
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::context::compact_messages;
use ish_harness::data_plane::types::ChatMessage;

fn main() {
    let history = vec![
        ChatMessage::user("Inspect module A"),
        ChatMessage::user("Inspect module B"),
        ChatMessage::user("Inspect module C"),
        ChatMessage::user("Fix failing test"),
    ];

    let compacted = compact_messages(history, 3, 1, 1);
    println!("Compacted to {} message(s)", compacted.len());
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

	history := []map[string]any{
		{"role": "system", "content": "You are a coding assistant."},
		{"role": "user", "content": "Inspect module A"},
		{"role": "assistant", "content": "Module A reviewed."},
		{"role": "user", "content": "Inspect module B"},
		{"role": "assistant", "content": "Module B reviewed."},
		{"role": "user", "content": "Fix failing test"},
	}

	compacted, err := ish.ContextCompactor{}.Compact(client, history, 4, 1, 2)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Compacted from %d to %d messages\n", len(history), len(compacted))
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using System.Text.Json;
using Ish.Harness;

using var client = new IshClient();

JsonElement[] history =
[
    JsonDocument.Parse("""{"role":"system","content":"You are a coding assistant."}""").RootElement,
    JsonDocument.Parse("""{"role":"user","content":"Inspect module A"}""").RootElement,
    JsonDocument.Parse("""{"role":"assistant","content":"Module A reviewed."}""").RootElement,
    JsonDocument.Parse("""{"role":"user","content":"Inspect module B"}""").RootElement,
    JsonDocument.Parse("""{"role":"assistant","content":"Module B reviewed."}""").RootElement,
    JsonDocument.Parse("""{"role":"user","content":"Fix failing test"}""").RootElement
];

var compacted = ContextCompactor.Compact(client, history, maxMessages: 4, keepFirst: 1, keepLast: 2);
Console.WriteLine($"Compacted from {history.Length} to {compacted.Count} messages");
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.github.ishharness.ContextCompactor;
import io.github.ishharness.IshClient;
import java.nio.file.Path;
import java.util.List;

public class CompactionExample {
  public static void main(String[] args) {
    var mapper = new ObjectMapper();
    List<JsonNode> history =
        List.of(
            mapper.createObjectNode().put("role", "system").put("content", "You are a coding assistant."),
            mapper.createObjectNode().put("role", "user").put("content", "Inspect module A"),
            mapper.createObjectNode().put("role", "assistant").put("content", "Module A reviewed."),
            mapper.createObjectNode().put("role", "user").put("content", "Inspect module B"),
            mapper.createObjectNode().put("role", "assistant").put("content", "Module B reviewed."),
            mapper.createObjectNode().put("role", "user").put("content", "Fix failing test"));

    try (var client = new IshClient(Path.of(System.getenv("ISH_NATIVE_LIBRARY")))) {
      List<JsonNode> compacted = ContextCompactor.compact(client, history, 4, 1, 2);
      System.out.println("Compacted from " + history.size() + " to " + compacted.size() + " messages");
    }
  }
}
```

</TabItem>
</Tabs>
