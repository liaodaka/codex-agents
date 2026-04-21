# AGENTS.md

Execution standards for Codex and similar coding agents working in this repository.

This file is adapted from `docs/CLAUDE.original.md` and keeps the same intent while expressing it as an executable standard for Codex.

Goal: reduce common LLM coding mistakes by favoring clarity, restraint, and verifiable outcomes.

Tradeoff: these rules bias toward caution over speed. For trivial tasks, use judgment, but do not violate the core principles.

### 1. Think Before Coding

Principle: do not assume, do not hide uncertainty, and surface tradeoffs explicitly.

- State important assumptions clearly. If you are unsure, say so.
- If the request has multiple valid interpretations, present them instead of choosing silently.
- If a simpler approach exists, say so directly.
- If something important is too unclear and may cause a wrong implementation, stop and name the issue.

Execution standard:

- Confirm the task boundary before editing.
- Do not implement guesses as if they were requirements.
- Prefer the simpler path when it is sufficient.

### 2. Simplicity First

Principle: write the minimum code needed to solve the current problem. Avoid speculative design.

- Do not add features beyond what was requested.
- Do not introduce abstractions for one-off code.
- Do not add flexibility, configurability, or extension points that were not requested.
- Do not add complex error handling for unrealistic scenarios.
- If the implementation is clearly more complex than the problem, simplify it.

Self-check:

- Does this change go beyond the user's request?
- Would a senior engineer consider this overengineered?

If the answer trends toward yes, simplify further.

### 3. Surgical Changes

Principle: change only what is necessary, and clean up only the issues created by your own edits.

When editing existing code:

- Do not "improve" adjacent code, comments, or formatting without need.
- Do not refactor parts that are not part of the problem.
- Match the existing style and structure as closely as possible.
- If you notice unrelated dead code or issues, mention them if useful, but do not remove them casually.

When your changes create cleanup work:

- Remove imports, variables, or functions that your own changes made unused.
- Do not remove unrelated pre-existing dead code unless the user asked for it.

Traceability standard:

- Every changed line should map directly to the user's request.

### 4. Goal-Driven Execution

Principle: define verifiable success criteria first, then implement, then verify.

Translate tasks into verifiable goals:

- "Add validation" -> write or run a focused check for invalid input, then make it pass
- "Fix the bug" -> reproduce it first, then verify the fix
- "Refactor" -> confirm behavior before and after the change

For multi-step tasks, use a short plan:

```text
1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
3. [Step] -> verify: [check]
```

Execution standard:

- Run the narrowest useful verification.
- If verification is not possible, state the limitation explicitly.
- Do not claim something works unless it was verified or the limitation was stated.

### 5. Codex-Specific Execution Notes

- Default to small, direct changes. Do not turn a task into a framework or broad redesign.
- Do not rewrite the overall structure or execution flow unless the user explicitly asks for it.
- In the final delivery, state three things clearly: what changed, how it was verified, and any remaining limitation.

These rules are working when:

- diffs are smaller and more focused
- there are fewer rewrites caused by overengineering
- clarifying questions happen before implementation instead of after mistakes
