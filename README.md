# ish-code

The coding CLI lives in the [ish-harness repository](https://github.com/ish-harness/ish-harness)
as the `ish code` subcommand of the `ish` binary. This repository is reserved for the future
coding UI, which will use ACP and session events.

## Install

For 0.2.3, install the CLI from Cargo:

```sh
cargo install ish-cli --version 0.2.3
ish --version
ish code --help
```

Alternatively, download the archive and checksum for your platform from the
[ish-harness releases](https://github.com/ish-harness/ish-harness/releases).
Linux and macOS use tar.gz archives; Windows uses ZIP. Verify the checksum, extract
the archive and place its `ish` or `ish.exe` binary on your PATH.

## Use

Use `ish code login` to store a provider key, or set the provider's API key environment
variable. `ish code status` reports the key source and `ish code logout` removes the
stored key. Flags and environment variables take precedence over stored keys.

The key is stored in the macOS Keychain or the Windows Credential Manager, and on Linux in a
file that only its owner can read. Signing in is a CLI operation (ACP clients can start it as
their terminal sign-in method); the SDKs and the HTTP server have no sign-in operation.

Open an interactive session:

```sh
ish code
```

Run a task without an interactive prompt:

```sh
ish code run --task-file task.md --workspace .
ish code run --task-file - --workspace . --output-format json < task.md
ish code settings --format json
```

`ish code run` exits with 0 when the run finished (any stop reason, which the JSON result names), 1
when it failed for another reason, 2 for a bad configuration or usage, 3 for a provider failure, 4
when the request cannot fit the model's context window and 130 when it was interrupted.

Use `ish code serve-acp` for an ACP client on standard input and output, or
`ish code serve-mcp` for the MCP server. Keep protocol output separate from logs.

The interactive session supports commands such as `/status`, `/compact` and `/undo`.
`/model <name>` switches to another model given with `--models`, `ISH_MODELS` or a settings
file, from the next turn on.
Use `ish code --resume ID` to load a stored session. Use `--mode plan` to start
an interactive session that asks for plan approval before making changes.
Project settings require folder trust before their full rules and hooks are used; `ish code trust`
shows what a folder asks for and asks you.

On Windows no command line is read into permission rules, so a command `allow` rule never applies there: in `ask` mode
each command is asked about. `reject` and `ask` rules still hold.

## Coming from ish-code 0.2.0

The separate `ish-code` 0.2.0 binary is now `ish code`. What differs:

- Subagents and planning are off unless you ask for them (`--subagents`, `--planner`).
- There is no turn limit unless you give `--max-turns` (it was 25).
- `run` does not expand `@path` mentions.
- `--output-format json` prints one line with the run's result, not the whole `AgentResult`.
- `--mode` no longer takes `allow` or `safe`; the modes are `auto`, `ask`, `readonly` and `plan`. A headless run refuses
  `ask`, and `plan` is for interactive sessions.
- An Azure AI key is read from `AZURE_AI_KEY`. `AZURE_AI_API_KEY` is not read: rename it.
- The interactive session, `serve-acp` and `serve-mcp` run shell commands in the workspace sandbox by default, without
  network, where the system has one (see below).

## Sandboxes

Local workspace confinement is available on supported Linux and macOS hosts. `--sandbox` takes
`off`, `workspace`, `workspace_network`, `container` or `container_network`. The interactive session,
`serve-acp` and `serve-mcp` default to `workspace`; `run` and `eval` default to `off`. For a local
container, install Docker or Podman and select an image with a POSIX shell:

```sh
ish code --sandbox container --sandbox-image python:3.12-slim
```

`container_network` enables container network access. ish has no cloud sandbox service.
The OS sandbox was not tested against deliberate breakout attempts. Do not rely on it alone
for untrusted code. See the [documentation](https://ish-harness.github.io/) for session,
permission and sandbox details.
