---
name: interactive-explainer
description: Agent Skill for producing an interactive HTML page that visually explains something. Use when explaining any conepts, architectures, algorithms, data flows, plans, comparisons, data, or UI mocks. Also use when a plain text or Mermaid answer is not enough for the user to grasp the idea. Also use when you are teaching the user something complex, or the user need helps learning something
---

# Visual Explainer

## Steps

1. Gather enough context about the subject.
2. Decide the core message, and how visuals and interactions can best deliver it.
3. Build the page.
    - Prefer a single self-contained `.html` file. CDN libraries are allowed.
    - A small vite project is fine when a single file is not enough.
4. Verify the page in a browser: no console errors, every interaction works, and the layout looks right.
5. Open the page for the user and share the file path.

## Notes

- Every interaction should help understanding. Avoid decoration.
