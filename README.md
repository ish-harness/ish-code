# ish-code

`ish-code` is the standalone native Rust coding-agent CLI for ISh. It uses the
general agent runtime from the sibling `ish-harness` workspace, while keeping
workspace discovery, coding tools, terminal approvals, and IDE stdio entry
points out of the six general-purpose SDKs.

## Build and run

```sh
cargo build --release
export OPENAI_API_KEY=...
./target/release/ish-code code --workspace . --mode ask
./target/release/ish-code run "Summarize this workspace" --workspace . --mode readonly
```

The CLI supports `code`, `run`, `eval`, `serve-acp`, and `serve-mcp`. Shared
options include `--workspace`, `--model`, `--mode auto|ask|readonly`,
`--output-format text|json`, `--subagents` / `--no-subagents`, `--planner` /
`--no-planner`, `--max-turns`, and `--db`. Interactive commands include
`/help`, `/status`, `/clear`, `/compact`, `/undo`, `/model`, `/context`,
`/skills`, `/plan`, `/history`, and `/exit`. `/undo` uses Git stash checkpoints
to preserve pre-session work while restoring the state from before the latest
agent turn.

In `ask` mode, interactive terminals receive a proposed operation preview and
must explicitly confirm writes, deletes, and process execution. A headless `ask`
run declines mutations because no interactive reviewer is available. `readonly`
does not mount mutation or process tools. `auto` mounts them without a prompt.

Set `ISH_MODEL` (or `OPENAI_MODEL` / `AZURE_AI_MODEL`), `OPENAI_BASE_URL`, and
`OPENAI_API_KEY` to configure the provider. The project depends on the sibling
`ish-harness` source workspace and is currently built from this monorepo
checkout.
