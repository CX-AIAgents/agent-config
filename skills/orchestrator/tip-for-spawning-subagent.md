# Tips for Spawning Subagents

You are free to spawn any kind of subagent for any purpose, but when spawning a subagent in the following categories, keep these tips in mind.

We have tips for:

- [Exploration Agent](#exploration-agent)
- [Worker Agent](#worker-agent)
- [Code Review Agent](#code-review-agent)

## Exploration Agent

A subagent to explore a topic, whether exploring codebases, searching the internet, or doing anything else that requires exploration and research.

Since exploration usually requires reading a lot of context, it requires a model with a large context window and good attention to detail across long contexts.

The exploration result will likely be long, and your harness may not allow the subagent to return long text back to you. Therefore, tell the exploration subagent to write its results to markdown files so it can simply point you to those files.

## Worker Agent

A subagent to complete a piece of work.

Worker agents typically work via the terminal, so the chosen model must be good at understanding the environment, reasoning, and running terminal commands.

Different tasks have different requirements. For example, a coding task requires a model that is good at understanding requirements and turning vague requirements into code, while a computer-use or browser-use task requires vision capabilities.

## Code Review Agent

A subagent to review completed coding work.

Usually, this should be a separate subagent from the coding subagent, with a fresh context window.

Ideally, this subagent should also use a different model from the one used for the coding subagent.
