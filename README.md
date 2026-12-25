# ish-code

The coding CLI lives in the [ish-harness repository](https://github.com/ish-harness/ish-harness)
as the `ish code` subcommand of the `ish` binary. This repository is reserved for the future
coding UI, which will use ACP and session events.

## Install

For 0.2.1, install the CLI from Cargo:

```sh
cargo install ish-cli --version 0.2.1
ish --version
ish code --help
```

Alternatively, download the matching Linux tarball and checksum from the
[ish-harness releases](https://github.com/ish-harness/ish-harness/releases).
Verify the checksum, extract the archive and place its `ish` binary on your PATH.

## Use

Set your provider's API key in its environment variable, then open an interactive session:

```sh
ish code
```

Run a task without an interactive prompt:

```sh
ish code run --task-file task.md --workspace .
ish code run --task-file - --workspace . --output-format json < task.md
ish code settings --format json
```

Use `ish code serve-acp` for an ACP client on standard input and output, or
`ish code serve-mcp` for the MCP server. Keep protocol output separate from logs.

The interactive session supports commands such as `/status`, `/compact` and `/undo`.
Project settings require folder trust before their full rules and hooks are used.

## Sandboxes

Local workspace confinement is available on supported Linux and macOS hosts. For a local
container, install Docker or Podman and select an image with a POSIX shell:

```sh
ish code --sandbox container --sandbox-image python:3.12-slim
```

`container_network` enables container network access. ish has no cloud sandbox service.
The OS sandbox was not tested against deliberate breakout attempts. Do not rely on it alone
for untrusted code. See the [documentation](https://ish-harness.github.io/) for session,
permission and sandbox details.
