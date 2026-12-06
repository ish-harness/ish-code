# ish-code

`ish-code` is the standalone native Rust coding-agent CLI for ISh. It uses the
general agent runtime from the sibling `ish-harness` workspace, while keeping
workspace discovery, coding tools, terminal approvals, and IDE stdio entry
points out of the six general-purpose SDKs.

## Install

The installer builds the CLI from the public `ish-code` and `ish-harness` source
repositories on macOS or Linux. It requires Git and Rust 1.97 or newer, and
installs to `~/.local/bin` without using `sudo`. The script does not modify
shell startup files.

```sh
curl -fsSL https://raw.githubusercontent.com/ish-harness/ish-code/main/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
ish-code --help
```

Set `ISH_CODE_INSTALL_DIR` to choose a different install directory. For
reproducible source builds, `ISH_CODE_REF` and `ISH_HARNESS_REF` select the
Git branch or tag to build.

## Build from source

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
