---
name: orca-orchestration
description: Agent Skill for Orca agent orchestration. Use only when running under Orca. Check if any env vars such as ORCA_CLI_COMMAND, ORCA_VERSION, ORCA_AGENT_SESSION_ID, or ORCA_TERMINAL_HANDLE are set. If yes, always load this skill alongside orchestration-strategy and ignore the cli-subagent skill.
---

# Orca Orchestration

Thin dynamic wrapper for Orca's native agent orchestration via the `orca-ide` CLI.

## Prerequisites

Only use this skill when running under Orca. Check whether any of these environment variables are set:

- `ORCA_CLI_COMMAND`
- `ORCA_VERSION`
- `ORCA_AGENT_SESSION_ID`
- `ORCA_TERMINAL_HANDLE`

If none are set, do not use this skill and fall back to `orchestration-strategy` and `cli-subagent`.

Resolve the `orca-ide` or `orca` executable from `ORCA_CLI_COMMAND` when set, otherwise use `orca-ide` from `$PATH`.

## Usage

Fetch the version-matched Orca orchestration guide and follow it (replace `ORCA` in the guide with your resolved executable):

```sh
# Load --help message
"${ORCA_CLI_COMMAND:-orca-ide}" orchestration --help
"${ORCA_CLI_COMMAND:-orca-ide}" orchestration <command> --help

# Load skills and reference
"${ORCA_CLI_COMMAND:-orca-ide}" skills get orchestration
"${ORCA_CLI_COMMAND:-orca-ide}" skills get orchestration --references
"${ORCA_CLI_COMMAND:-orca-ide}" skills get orchestration --reference <name>
```

On Windows PowerShell, use `$env:ORCA_CLI_COMMAND` (or `orca-ide`) instead of `"${ORCA_CLI_COMMAND:-orca-ide}"`.

The `orca-ide` CLI also exposes other functions beyond orchestration (such as worktrees, terminals, agents, and handoffs) that you can explore via `--help` and `skills`:

```sh
"${ORCA_CLI_COMMAND:-orca-ide}" --help
"${ORCA_CLI_COMMAND:-orca-ide}" <command> --help
"${ORCA_CLI_COMMAND:-orca-ide}" skills lists
```

## Safety Rules

- Never run `orca-ide skills install` or `orca-ide skills update`. Those write external skills and symlinks into agent skill directories. If triggered, delete any generated files or symlinks immediately. This skill is the only Orca skill needed.
