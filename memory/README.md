# Memory System

> Where AI writes down what it learns about you across conversations.

---

## Why this folder exists

Your Second Brain has several layers of context. Each serves a different purpose:

| Layer | What goes here | Update cadence |
|-------|----------------|----------------|
| **`Context/`** | Stable identity — who you are, goals, stakeholders, boundaries | Monthly / quarterly |
| **`Digests/`** | Knowledge compiled from raw material, topic-indexed | As you add raw material |
| **`Projects/`** | Crystallized outputs from high-value conversations | After each meaningful session |
| **`memory/`** | AI's session-to-session learnings about you | Continuously, auto |

`memory/` is for the **small corrections, feedback, and references that emerge as you
work with AI** — things that don't fit into a stable `Context/` file, but you want the
AI to remember next time.

**Rule of thumb**: if you find yourself saying the same correction to the AI twice, it
belongs in `memory/`.

---

## The 4 memory types

Every memory file starts with YAML frontmatter that classifies it:

```yaml
---
name: {short descriptive name}
description: {one-line summary — used to judge relevance in future conversations}
type: user | feedback | project | reference
---
{body content}
```

The 4 types:

### 1. `user` — Facts about you the AI should remember

Examples:
- "User prefers to be called Paul, not Mr. Chow"
- "User's primary laptop is an M3 MacBook Pro 14-inch"
- "User's workday starts at 9 AM HKT, evening mode after 7 PM"

### 2. `feedback` — Rules / preferences / corrections you've explicitly given

Examples (these carry **the most weight** in daily work):
- "Don't auto-summarize what you just did at the end of every response"
- "For paid API calls, always preview parameters and wait for my confirmation"
- "Never write test files unless I ask"

**Format**: Lead with the rule, then `**Why:**` (your reason) and `**How to apply:**` (when this kicks in).

### 3. `project` — Current project state the AI needs to know

Examples:
- "Client XYZ project is in Phase 2 — pre-contract discussions, confidential"
- "Thesis chapter 3 draft deadline is 2026-06-15"
- "Startup in stealth mode until Q3 2026"

**These expire.** Remove or mark stale when the project moves on.

### 4. `reference` — Pointers to external systems

Examples:
- "Bug tracker is Linear project 'FOO-'"
- "Team uses Slack channel #research-updates for weekly syncs"
- "Conference submission portal: openreview.net/group/ICML2026"

---

## How memories interact with Context/

They're complementary, not duplicative:

- **Context/preferences.md** says: "I prefer concise, punchy answers. Avoid hedging."
- **memory/feedback-no-redundant-summaries.md** says: "Stop summarizing what you just did at end of every response. User reads the diff."

Context/ is written once and reviewed quarterly.
memory/ grows organically from real interactions.

If a `memory/feedback_*.md` becomes a stable pattern (you've confirmed it multiple times), **promote it to `Context/preferences.md`**. Memory files are ephemeral; Context is the stable layer.

---

## The index file: `MEMORY.md`

All memory files are listed in `MEMORY.md` so AI can scan the index first and only open the specific files it needs.

Format:
```
# Memory Index

- [Short title](filename.md) — one-line hook describing relevance
- [Another title](other-file.md) — hook
```

Keep `MEMORY.md` ≤ 200 lines. When it grows past that, it's time to promote stable memories to Context/ or Digests/.

---

## When NOT to use memory

- For **stable identity** → put in `Context/`, not memory.
- For **knowledge about the world** (not about you) → put in `Digests/`.
- For **project deliverables** → put in `Projects/`.
- For **daily chat transcripts** → leave in conversation history, don't crystallize.
- For **secrets / passwords / API keys** → never here. Use a password manager.

---

## File lifecycle

1. **Born**: A correction or learning emerges in a conversation → AI writes a new `memory/` file.
2. **Indexed**: AI adds a 1-line entry to `MEMORY.md`.
3. **Referenced**: Future conversations read the relevant memory when its description matches the task.
4. **Updated**: As the rule nuances, memory content is refined (not duplicated).
5. **Promoted or retired**: Stable patterns → moved to Context/. Obsolete items → deleted.

---

## Getting started

1. Keep `MEMORY.md` empty for now (or with one starter entry).
2. As you work with AI, let memories accumulate naturally.
3. Review monthly — promote stable ones to `Context/`, delete obsolete ones.

Templates for each memory type are in this folder as `*.template.md`. Copy a template, rename it, and fill in.

---

*Memory system inspired by the "correction log + pointer" pattern from Paul Chow's Second Brain.*
