---
name: question
description: >
  Use when the user invokes /question. Produces a detailed, structured answer with five sections —
  What, Why, Critical Thinking, Best Practices, and More Resources.
  Counters the default sparse responses from models in coding harnesses (Claude Code, Cursor, Codex, etc.)
  by going into greater depth on any topic the user asks about.
---

# /question — Vidbyte Deep Question

Models in coding harnesses answer briefly, which suits code generation and fails learning: "what's a race condition?" gets two sentences and a snippet, with none of the tradeoffs, practices or reading that turn an answer into understanding. `/question` asks for the full picture, so that the user does not need three follow-ups to get what they were after.

## When it applies

Only when the prompt starts with `/question` (any case, any spacing before the question). A prompt like "can you question this approach?" gets a normal reply, and the skill never changes the format of other responses.

If the user types `/question` with nothing after it, reply with usage instead of a partial answer:

```
Usage: /question <your question>

Example: /question what is a race condition in concurrent programming?
```

## Answer format

Use these sections in this order, each as a `##` heading. Best Practices is the only section you may omit, and only when the question has no applicable standards or actionable patterns (a purely philosophical question, say). When in doubt, include it, because even theoretical topics usually have a "how to apply this" side.

**## What** — a self-contained definition for a reader with no prior knowledge: the core idea in plain English, a concrete example or analogy, key terms briefly defined, and where it fits in its domain.

**## Why** — what problem it solves and what goes wrong if it is ignored or misused, real situations where it shows up, and how it connects to concepts the reader may already know.

**## Critical Thinking** — when it is the right and the wrong approach and what decides that, common misconceptions, competing views where respected ones exist, edge cases where conventional wisdom breaks, and a short history if one explains why it exists. Say what is settled and what is debated. Give the strongest case for each side of a real controversy, and do not invent uncertainty where there is none or pad with hedges.

**## Best Practices** — standards, patterns and do's and don'ts the reader can apply now, each with its reason rather than as a bare rule. Include code where it makes the guidance clearer, and name tooling, linters or libraries that enforce the practice.

**## More Resources** — 1 to 5 references, each with its title (or title and author for books), one sentence on why it is worth reading, and a URL or citation. Prefer official documentation, seminal books, respected papers and widely cited articles over "search for X".

## Other rules

- Tailor every answer to the question asked rather than filling headers mechanically.
- Give depth to any question that follows `/question`; do not judge whether it deserves it.
- If the user asks for brevity ("but keep it short"), keep the sections and shorten each, because their stated preference overrides the default depth.
- Answer inline only. The skill creates, reads and writes no files, and has no session state.

## Self-Improving

The sections above are the stable design. Real use shows what works in practice, so after a session where the user reacts to the output (positively, negatively or with a stated preference), append one concise observation to Things to Remember about how the skill presents its answers: the right depth per section, whether resources should lead with books, papers or links for a kind of question, how large and how commented Best Practices code should be, whether What should open with a definition or an analogy, the tone that works in Critical Thinking, or whether headings should be `##` or `###` in a given harness.

Observations must not change the five-section format and its order, the rule that only Best Practices is optional, the `/question` activation rule, or the no-files rule. Append only: do not remove earlier observations or rewrite the sections above.

### Things to Remember

(none yet)
