---
name: orca-ide
description: Agent Skill for the orca-ide CLI (worktrees, terminals, agent orchestration, handoffs, browser, computer use, and other Orca runtime capabilities). Load this skill NOW whenever running under Orca, detected by checking if any ORCA_* env var (such as ORCA_CLI_COMMAND) is set. Otherwise, use it when you want to use any of the Orca runtime capabilities mentioned
---

# Orca IDE CLI

## Prerequisites

Only use this skill when running under Orca. Check whether any non-empty `ORCA_*` environment variable (such as `ORCA_CLI_COMMAND`) is set. If none are set, do not use this skill.

Resolve the executable from `ORCA_CLI_COMMAND` when set, otherwise use `orca-ide` or `orca` from `$PATH`.

On Windows PowerShell, use `$env:ORCA_CLI_COMMAND` instead of `"${ORCA_CLI_COMMAND:-orca-ide}"`.

## Usage

Immediately after loading this skill, you MUST run both `--help` and `skills list` to discover all commands and version-matched skill guides available in the current Orca runtime:

```sh
"${ORCA_CLI_COMMAND:-orca-ide}" --help
"${ORCA_CLI_COMMAND:-orca-ide}" skills list
```

Then, based on the task, read the relevant bundled skill guide, its references, and command-specific `--help` before running Orca commands (replace any `ORCA` placeholder in bundled guides with your resolved executable):

```sh
# Read a specific bundled skill guide and its references
"${ORCA_CLI_COMMAND:-orca-ide}" skills get <topic>
"${ORCA_CLI_COMMAND:-orca-ide}" skills get <topic> --references
"${ORCA_CLI_COMMAND:-orca-ide}" skills get <topic> --reference <name>

# Read command-specific help
"${ORCA_CLI_COMMAND:-orca-ide}" <command> --help
"${ORCA_CLI_COMMAND:-orca-ide}" <command> <subcommand> --help
```

When orchestrating multiple agents or workers under Orca, load `orchestration-strategy` alongside this skill, read the `orchestration` bundled guide, and ignore `cli-subagent`.

## Safety Rules

- Never run `skills install` or `skills update` through the Orca CLI (e.g., `orca-ide skills install` or `orca skills update`). Those write external skills and symlinks into agent skill directories. If triggered, delete any generated files or symlinks immediately. This skill is the only Orca skill needed.
