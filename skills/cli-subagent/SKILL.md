---
name: cli-subagent
description: Agent Skill for spawning subagent or performing agent orchestration, or agent swarms. Use when you need to spawn subagents, or orchestration.
---

# CLI Subagent

First, check if Orca is available, by checking if either is true:
1. any `ORCA_*` env var such as `ORCA_CLI_COMMAND` is set
2. the Orca CLI is available (`orca-ide` on linux, `orca` on other OS, is available)

Then stop using this skill and use `orca-ide` skill instead of spawning new agent or performing agent orchestration.

Otherwise, continue this skill for spawn subagents just using Codex CLI (`codex`), Antigravity CLI (`agy`), or Pi Coding Agent (`pi`).

## Prerequisites

At least one of the above CLIs is available in `PATH`. If none is available, notify the user to install one.

## Preferences

- Use Codex CLI for GPT models and Antigravity CLI for Gemini models. Both harnesses are covered by subscriptions, so prefer them first.
- Use Pi Coding Agent for anything else, or when choosing other models (e.g., DeepSeek).

## Common Notes

- All harnesses are configured to read the project-wide `AGENTS.md` file and `.agents/skills/`.
- Give the subagent a clear goal and context, and tell it that it can send questions back to you to forward to the user if anything is unclear.
  - The subagent should have the same skill set and `AGENTS.md` context as you, so there is no need to repeat them in the prompt. Just make sure the skills and `AGENTS.md` file are available to the subagent when spawning.

## Notes for Each CLI

### Codex CLI

- Use yolo mode.
- When spawning, always choose the latest available model and set at least `xhigh` thinking effort.

Example command: `codex exec --dangerously-bypass-approvals-and-sandbox -c model_reasoning_effort="xhigh"`

### Antigravity CLI

- Use yolo mode.
- When spawning, always choose the latest available model and set at least `high` thinking effort.

Example command: `agy -p --dangerously-skip-permissions --effort xhigh`

### Pi Coding Agent

Run `pi --list-models` to see all available models (or `pi --list-models <provider>` to see models for a specific provider).

- If unsure, default to the latest `flash` model from the `deepseek` provider.
- Always use `--provider` to specify the provider.
- Avoid the `anthropic` provider.
- Always use `--thinking max`. It will fall back to the highest available thinking effort for the model.

Example command: `pi -p --provider <name> --model <id> --thinking max`
