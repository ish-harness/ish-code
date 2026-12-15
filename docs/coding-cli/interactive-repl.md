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
| Python | `IshClient.context_compact_messages` / `context_compact_messages_async` |
| TypeScript | `IshClient.contextCompactMessages` / `contextCompactMessagesAsync` |
| Rust | `IshClient::context_compact_messages` / `context_compact_messages_async` |
| Go, C# | `IshClient.ContextCompactMessages` / `ContextCompactMessagesAsync` |
| Java | `IshClient.contextCompactMessages` / `contextCompactMessagesAsync` |

Each takes one `ContextCompactMessagesRequest` (the messages, `max_messages`, `keep_first` and `keep_last`)
and returns the compacted message list.

<Tabs groupId="language">
<TabItem value="python" label="Python" default>

```python
from ish import ClientOptions, ContextCompactMessagesRequest, ContextCompactMessagesRequestMessagesItem as Message, IshClient

client = IshClient.open(ClientOptions())
history = [
    Message(role="system", content="You are a coding assistant."),
    Message(role="user", content="Inspect module A"),
    Message(role="assistant", content="Module A reviewed."),
    Message(role="user", content="Inspect module B"),
    Message(role="assistant", content="Module B reviewed."),
    Message(role="user", content="Fix failing test"),
]

compacted = client.context_compact_messages(
    ContextCompactMessagesRequest(messages=history, max_messages=4, keep_first=1, keep_last=2)
)
print(f"Compacted from {len(history)} to {len(compacted)} messages")
client.close()
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { IshClient } from "ish-harness";

const client = IshClient.open({});
const history = [
  { role: "system", content: "You are a coding assistant." },
  { role: "user", content: "Inspect module A" },
  { role: "assistant", content: "Module A reviewed." },
  { role: "user", content: "Inspect module B" },
  { role: "assistant", content: "Module B reviewed." },
  { role: "user", content: "Fix failing test" },
];

const compacted = client.contextCompactMessages({ messages: history, max_messages: 4, keep_first: 1, keep_last: 2 });
console.log(`Compacted from ${history.length} to ${(compacted as unknown[]).length} messages`);
client.close();
```

</TabItem>
<TabItem value="rust" label="Rust">

```rust
use ish_harness::{
    ClientOptions, ContextCompactMessagesRequest, ContextCompactMessagesRequestMessagesItem as Message, Error,
    IshClient,
};

fn message(role: &str, content: &str) -> Message {
    Message { role: Some(role.into()), content: Some(content.into()), ..Default::default() }
}

fn main() -> Result<(), Error> {
    let client = IshClient::open(ClientOptions::default())?;
    let history = vec![
        message("system", "You are a coding assistant."),
        message("user", "Inspect module A"),
        message("assistant", "Module A reviewed."),
        message("user", "Inspect module B"),
        message("assistant", "Module B reviewed."),
        message("user", "Fix failing test"),
    ];
    let total = history.len();

    let compacted = client.context_compact_messages(ContextCompactMessagesRequest {
        messages: Some(history),
        max_messages: Some(4),
        keep_first: Some(1),
        keep_last: Some(2),
    })?;
    let kept = compacted.as_array().map_or(0, Vec::len);
    println!("Compacted from {total} to {kept} messages");
    client.close()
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

func message(role, content string) ish.ContextCompactMessagesRequestMessagesItem {
	return ish.ContextCompactMessagesRequestMessagesItem{Role: &role, Content: &content}
}

func main() {
	client, err := ish.OpenIshClient(ish.ClientOptions{})
	if err != nil {
		panic(err)
	}
	defer client.Close()

	history := []ish.ContextCompactMessagesRequestMessagesItem{
		message("system", "You are a coding assistant."),
		message("user", "Inspect module A"),
		message("assistant", "Module A reviewed."),
		message("user", "Inspect module B"),
		message("assistant", "Module B reviewed."),
		message("user", "Fix failing test"),
	}

	compacted, err := client.ContextCompactMessages(ish.ContextCompactMessagesRequest{
		Messages:    history,
		MaxMessages: new(int64(4)),
		KeepFirst:   new(int64(1)),
		KeepLast:    new(int64(2)),
	})
	if err != nil {
		panic(err)
	}
	fmt.Printf("Compacted from %d to %d messages\n", len(history), len(compacted.([]any)))
}
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using Ish.Harness;

using var client = IshClient.Open(new ClientOptions());

static ContextCompactMessagesRequestMessagesItem Message(string role, string content) => new() { Role = role, Content = content };

var history = new List<ContextCompactMessagesRequestMessagesItem>
{
    Message("system", "You are a coding assistant."),
    Message("user", "Inspect module A"),
    Message("assistant", "Module A reviewed."),
    Message("user", "Inspect module B"),
    Message("assistant", "Module B reviewed."),
    Message("user", "Fix failing test"),
};

var compacted = client.ContextCompactMessages(new ContextCompactMessagesRequest
{
    Messages = history,
    MaxMessages = 4,
    KeepFirst = 1,
    KeepLast = 2,
});
Console.WriteLine($"Compacted from {history.Count} to {compacted.GetArrayLength()} messages");
```

</TabItem>
<TabItem value="java" label="Java">

```java
import io.github.ishharness.ClientOptions;
import io.github.ishharness.ContextCompactMessagesRequest;
import io.github.ishharness.ContextCompactMessagesRequestMessagesItem;
import io.github.ishharness.IshClient;
import java.util.List;

public class ReplCompaction {
  static ContextCompactMessagesRequestMessagesItem message(String role, String content) {
    return new ContextCompactMessagesRequestMessagesItem().withRole(role).withContent(content);
  }

  public static void main(String[] args) {
    try (var client = IshClient.open(new ClientOptions())) {
      var history =
          List.of(
              message("system", "You are a coding assistant."),
              message("user", "Inspect module A"),
              message("assistant", "Module A reviewed."),
              message("user", "Inspect module B"),
              message("assistant", "Module B reviewed."),
              message("user", "Fix failing test"));

      var compacted =
          client.contextCompactMessages(
              new ContextCompactMessagesRequest()
                  .withMessages(history)
                  .withMaxMessages(4L)
                  .withKeepFirst(1L)
                  .withKeepLast(2L));
      System.out.println("Compacted from " + history.size() + " to " + compacted.size() + " messages");
    }
  }
}
```

</TabItem>
</Tabs>
