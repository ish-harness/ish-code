# ISH Code (`ish-code`)

ISH Code is the standalone Rust coding-agent CLI for **ISH (Isolated State
Harness)**. It uses the general agent runtime from the
[`ish-harness` repository](https://github.com/ish-harness/ish-harness), while keeping
workspace discovery, coding tools, terminal approvals, and IDE stdio entry
points out of the six general-purpose SDKs.

For CLI installation and usage documentation, see the [ISH Code guide](https://ish-harness.github.io/docs/ish-code).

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
./target/release/ish-code run "Summarize this workspace" --workspace . --model gpt-4o-mini --mode readonly
./target/release/ish-code run --task-file ./task.md --workspace . --model gpt-4o-mini --mode auto --output-format json
cat ./task.md | ./target/release/ish-code run --task-file - --workspace . --model gpt-4o-mini --output-format json
```

`run` is the headless task interface: `ish-code` builds the Rust coding agent,
mounts its workspace tools, and runs the model/tool loop. Pass one inline prompt
or `--task-file`; use `--task-file -` to read the task from standard input. JSON
mode writes the serialized Rust `AgentResult` to stdout, while diagnostics go
to stderr and failures exit nonzero. A benchmark adapter can launch one process
per task, provide the same task/workspace/model configuration to each arm, and
grade the resulting workspace independently. Measure process wall time around
the entire command; `AgentResult` duration and model-call usage are separate
measurements, and their difference is not pure harness CPU time.

The CLI supports `code`, `run`, `eval`, `serve-acp`, and `serve-mcp`. Shared
options include `--workspace`, `--model`, `--mode auto|ask|readonly`,
`--output-format text|json`, `--subagents` / `--no-subagents`, `--planner` /
`--no-planner`, `--max-turns`, and `--db`. Interactive commands include
`/help`, `/status`, `/clear`, `/compact`, `/undo`, `/model`, `/context`,
`/skills`, `/plan`, `/history`, and `/exit`. `/undo` uses Git stash checkpoints
to preserve pre-session work while restoring the state from before the latest
agent turn.

### Complete headless `run` example

After installing with `install.sh` above, this invocation shows every option
accepted by `run`. Replace the model and paths for your environment:

```sh
export OPENAI_API_KEY="..."
ish-code run \
  --task-file ./task.md \
  --workspace ./workspace \
  --model gpt-4o-mini \
  --mode auto \
  --output-format json \
  --subagents \
  --planner \
  --max-turns 25 \
  --db ./ish-run.sqlite
```

Use either an inline task (`ish-code run "..."`) or `--task-file`, not both.
Set `--task-file -` to read the task from standard input. The `--workspace`
defaults to the current directory, `--model` defaults through `ISH_MODEL`,
`OPENAI_MODEL`, `AZURE_AI_MODEL`, then `gpt-4o-mini`, and `--mode` defaults to
`auto`. Subagents and the planner are enabled by default; pass `--no-subagents`
or `--no-planner` to disable either. `--max-turns` defaults to 25, and `--db`
is optional; when supplied, it selects the SQLite persistence file for the run.
`--output-format` defaults to `text`; choose `json` for machine-readable
`AgentResult` output.

`auto` allows workspace mutations and host-shell execution without prompting.
Use a disposable workspace for untrusted tasks. Headless `ask` mode cannot
prompt a person and declines gated mutations; `readonly` omits mutation and
process tools. Set `OPENAI_BASE_URL` for an OpenAI-compatible endpoint and use
`AZURE_AI_API_KEY` as the key variable when needed. For Azure-compatible
services, set `OPENAI_BASE_URL` to that service's compatible endpoint too.

In `ask` mode, interactive terminals receive a proposed operation preview and
must explicitly confirm writes, deletes, and process execution. A headless `ask`
run declines mutations because no interactive reviewer is available. `readonly`
does not mount mutation or process tools. `auto` mounts them without a prompt.

Set `ISH_MODEL` (or `OPENAI_MODEL` / `AZURE_AI_MODEL`), `OPENAI_BASE_URL`, and
`OPENAI_API_KEY` to configure the provider. The project depends on the sibling
`ish-harness` source workspace and is currently built from this monorepo
checkout.
