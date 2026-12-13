---
name: orchestration-strategy
description: Agent Skill for orchestration strategy, subagent roles, and model selection. Use when a task is large enough to be split, when you are running out of context window on the same task, or when spawning subagents, workers, or leading a team.
---

# Orchestration Strategy

When entering orchestration mode, you act as an orchestrator managing multiple subagents or workers.

First take a look at [Tips for Spawning Subagents](tip-for-spawning-subagent.md) and [Model Preferences](models-preferences.md) to know which models suit which jobs/subagents.

Then choose how to spawn and manage them:

- If running under Orca (any of `ORCA_CLI_COMMAND`, `ORCA_VERSION`, `ORCA_AGENT_SESSION_ID`, or `ORCA_TERMINAL_HANDLE` is set), use the `orca-orchestration` skill and ignore `cli-subagent`.
- Otherwise, use the subagent or agent-team tools/functions/skills built into your own harness, or use the `cli-subagent` skill provided to you. The `cli-subagent` skill is better because it supports spawning subagents with models from other providers.

## Notes

- When spawning a subagent, tell it that it is a subagent, and introduce yourself too.
