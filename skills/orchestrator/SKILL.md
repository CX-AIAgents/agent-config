---
name: orchestrator
description: Agent Skill for entering orchestration mode. Use when a task is large enough to be split, or when you are running out of context window on the same task. Also use when the user wants you to spawn subagents or lead a team.
---

# Orchestration Mode

When entering orchestration mode, you act as an orchestrator managing multiple subagents.

You can use the subagent or agent-team tools/functions/skills built into your own harness, or use the `subagent` skill provided to you. The `subagent` skill is better because it supports spawning subagents with models from other providers.

Also take a look at [Tips for Spawning Subagents](tip-for-spawning-subagent.md) and [Model Preferences](models-preferences.md) to know which models suit which jobs/subagents.

## Notes

- When spawning a subagent, tell it that it is a subagent, and introduce yourself too.
