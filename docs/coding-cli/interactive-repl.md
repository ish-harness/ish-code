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

Inside the REPL, the agent inspects files, proposes edits and tracks plans. It
applies your approval mode before it changes files or runs commands.

## Slash commands

| Command | Purpose |
| :--- | :--- |
| `/help` | Show available REPL commands and shortcuts |
| `/model` | Show the selected model; changing models requires restarting with `--model` |
| `/plan` | Show the current structured plan |
| `/compact` | Compact conversation history (`context.compact_messages`) |
| `/undo` | Revert the latest session edit checkpoint |
| `/clear` | Clear active conversation history |
| `/status` | Show the workspace and conversation message count |
| `/history` | Show the conversation history |
| `/context` / `/skills` | Inspect loaded workspace context and skills |
| `/exit` (`/quit`, `/q`) | Exit the coding REPL |

## Programmatic session compaction

The REPL runs in the native Rust `ish-code` binary. `/compact` uses the Rust
operation `context.compact_messages`, which trims a long history but keeps the
first (system) messages and the most recent turns. Every SDK exposes it:

| SDK | Entry point |
| --- | --- |
| Python, TypeScript | `ContextCompactor` |
| Rust | `ish_harness::context::compact_messages` |
| Go, C# | `Client.ContextCompactMessages` |
| Java | `ops().contextCompactMessages` |

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish import ChatMessage, ContextCompactor

history = [
    ChatMessage(role="system", content="You are a coding assistant."),
    ChatMessage(role="user", content="Inspect module A"),
    ChatMessage(role="assistant", content="Module A reviewed."),
    ChatMessage(role="user", content="Inspect module B"),
    ChatMessage(role="assistant", content="Module B reviewed."),
    ChatMessage(role="user", content="Fix failing test"),
]

compacted = ContextCompactor().compact(
    messages=history,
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

  const compacted = new ContextCompactor(client).compact({
    messages: history,
    maxMessages: 4,
    keepFirst: 1,
    keepLast: 2,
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
	"encoding/json"
	"fmt"

	"github.com/ish-harness/ish-harness/sdks/go/ish"
)

func main() {
	c, err := ish.NewClient("")
	if err != nil {
		panic(err)
	}
	defer c.Close()

	history := []ish.ContextCompactMessagesRequestMessagesItem{
		{Role: "system", Content: new("You are a coding assistant.")},
		{Role: "user", Content: new("Inspect module A")},
		{Role: "assistant", Content: new("Module A reviewed.")},
		{Role: "user", Content: new("Inspect module B")},
		{Role: "assistant", Content: new("Module B reviewed.")},
		{Role: "user", Content: new("Fix failing test")},
	}

	res, err := ish.NewContextCompactor(c).Compact(ish.ContextCompactMessagesRequest{
		Messages:    history,
		MaxMessages: new(int64(4)),
		KeepFirst:   new(int64(1)),
		KeepLast:    new(int64(2)),
	})
	if err != nil {
		panic(err)
	}
	var compacted []map[string]any
	if err := json.Unmarshal(*res, &compacted); err != nil {
		panic(err)
	}
	fmt.Printf("Compacted from %d to %d messages\n", len(history), len(compacted))
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using System;
using Ish.Harness;

using var client = new IshClient();

ContextCompactMessagesRequestMessagesItem[] history =
[
    new() { Role = "system", Content = "You are a coding assistant." },
    new() { Role = "user", Content = "Inspect module A" },
    new() { Role = "assistant", Content = "Module A reviewed." },
    new() { Role = "user", Content = "Inspect module B" },
    new() { Role = "assistant", Content = "Module B reviewed." },
    new() { Role = "user", Content = "Fix failing test" }
];

var compacted = new ContextCompactor(client).Compact(new ContextCompactMessagesRequest
{
    Messages = history,
    MaxMessages = 4,
    KeepFirst = 1,
    KeepLast = 2
});
Console.WriteLine($"Compacted from {history.Length} to {compacted.GetArrayLength()} messages");
```

</TabItem>
<TabItem value="java" label="Java">

```java
import com.fasterxml.jackson.databind.JsonNode;
import io.github.ishharness.ContextCompactMessagesRequest;
import io.github.ishharness.ContextCompactMessagesRequestMessagesItem;
import io.github.ishharness.ContextCompactor;
import io.github.ishharness.IshClient;
import java.util.List;

public class CompactionExample {
  static ContextCompactMessagesRequestMessagesItem message(String role, String content) {
    return ContextCompactMessagesRequestMessagesItem.builder().role(role).content(content).build();
  }

  public static void main(String[] args) {
    var history =
        List.of(
            message("system", "You are a coding assistant."),
            message("user", "Inspect module A"),
            message("assistant", "Module A reviewed."),
            message("user", "Inspect module B"),
            message("assistant", "Module B reviewed."),
            message("user", "Fix failing test"));

    try (var client = new IshClient()) {
      JsonNode compacted =
          new ContextCompactor(client)
              .compact(
                  ContextCompactMessagesRequest.builder()
                      .messages(history)
                      .maxMessages(4L)
                      .keepFirst(1L)
                      .keepLast(2L)
                      .build());
      System.out.println("Compacted from " + history.size() + " to " + compacted.size() + " messages");
    }
  }
}
```

</TabItem>
</Tabs>
