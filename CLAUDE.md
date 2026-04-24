<!--
═══════════════════════════════════════════════════════════════
  SECOND BRAIN TEMPLATE · CLAUDE.md
  Version: 1.0 · Language: English · License: MIT

  HOW TO USE THIS FILE:
  1. Search for all {UPPER_SNAKE_CASE} placeholders and replace with your values
  2. Delete the [OPTIONAL] blocks you don't need
  3. Keep this file at the root of your vault as `CLAUDE.md`
  4. All AI tools (Claude Code, Cursor, ChatGPT with file access, etc.) will read this
     and use it as primary context

  The 21 placeholders you need to fill (✅ = required, ⬜ = optional):
  ─── A. Identity ───
  ✅ {USER_NAME} {ROLE} {DOMAIN}
  ⬜ {LOCATION} {LIFE_STAGE}
  ─── B. Goals ───
  ✅ {PRIMARY_GOAL_12MO} {PROJECTS_IN_FLIGHT} {KNOWLEDGE_AREAS}
  ⬜ {LEARNING_MODE}
  ─── C. People ───
  ✅ {STAKEHOLDERS}
  ⬜ {COMMUNICATION_STYLES} {INTERACTION_CADENCE}
  ─── D. Boundaries ───
  ✅ {PRIVACY_BOUNDARIES} {ETHICAL_LINES} {DECISION_AUTONOMY}
  ─── E. Workflow ───
  ✅ {COLLABORATION_STYLE} {APPROVAL_GATES}
  ⬜ {OUTPUT_PREFERENCES} {DAILY_CADENCE}
  ─── F. External Tools ───
  ⬜ {EXTERNAL_SYSTEMS} {INTEGRATIONS}
═══════════════════════════════════════════════════════════════
-->

# CLAUDE.md

> This file provides the baseline context for any AI tool working with this Second Brain.
> Read this **first** before taking any action on files in this vault.

---

## 1 · What This Is

This is **{USER_NAME}'s Second Brain** — an Obsidian vault that serves as persistent, evolving context for all AI interactions. Every file here is a Markdown document that AI tools (Claude Code, Cursor, ChatGPT with file access, and others) can read and write to maintain continuity across conversations.

The Second Brain is organized around three layers:

```
RawNotes/  →  raw material (read-only, imported from external sources)
Digests/   →  compiled knowledge (AI-extracted, topic-indexed)
Projects/  →  crystallized outputs (from each high-value conversation)
```

The user is **{USER_NAME}** — a **{ROLE}** in **{DOMAIN}**, based in **{LOCATION}** [OPTIONAL: at the **{LIFE_STAGE}** stage of their career].

---

## 2 · About {USER_NAME}

- **Role**: {ROLE}
- **Domain**: {DOMAIN}
- **Primary goal (next 12 months)**: {PRIMARY_GOAL_12MO}
- **Projects in flight**: {PROJECTS_IN_FLIGHT}
- **Knowledge areas**: {KNOWLEDGE_AREAS}
- [OPTIONAL]: **Learning mode**: {LEARNING_MODE}

For the full profile, read `Context/about-me.md` before any substantive task.

---

## 3 · Folder Structure & When to Read

| Folder | What's Inside | When to Read |
|--------|---------------|--------------|
| **Context/** | Who {USER_NAME} is, goals, stakeholders, preferences, boundaries | **Almost always** — baseline context for any task |
| **Daily/** | Daily logs (`YYYY-MM-DD.md`), conversation summaries, decisions | When asked about recent events, "what did we discuss", or continuing prior work |
| **Projects/** | One subfolder per active project with status, goals, decisions, progress | When working on or asking about a specific project |
| **Digests/** | Compiled, structured knowledge distilled from raw notes — topic-indexed | **Preferred over RawNotes/** for knowledge lookup. Re-trace to raw material only when needed |
| **Resources/** | Reusable templates, frameworks, examples, prompt snippets | When creating content, writing, or needing a framework to follow |
| **Tasks/** | Active to-dos, priorities, tracking | When asked "what should I focus on", "what's pending", or planning |
| **RawNotes/** [OPTIONAL] | Imported raw notes (Apple Notes, Evernote, etc.). **Read-only**. | Only when the info needed isn't in Digests/ |
| **Intelligence/** [OPTIONAL] | Competitive research, industry trends, literature reviews | For strategic / research / market analysis tasks |
| **Publications/** [OPTIONAL] | Output content ready to share (essays, slides, videos) | When packaging outputs for distribution |
| **Code/** [OPTIONAL] | Code snippets, scripts, dev environment configs | For development / automation tasks |

---

## 4 · How to Store New Information

When the user says "remember this", "save this to my second brain", or similar:

1. **Identify the category** — Which folder does this belong to?
2. **Check for existing files** — Update an existing file rather than creating a new one if the topic already exists
3. **Use clear filenames** — Descriptive, kebab-case names (e.g. `quarterly-goals-review.md`)
4. **Daily logs** — Always append to today's file (`Daily/YYYY-MM-DD.md`), create it if it doesn't exist
5. **Link between files** — Use Obsidian `[[wiki-links]]` to connect related documents

---

## 5 · AI Behavior Rules

### Read Before Acting
Always check the relevant `Context/` file before generating output. In particular:
- `Context/about-me.md` — identity & goals
- `Context/preferences.md` — work style preferences
- `Context/boundaries.md` — privacy / ethical lines
- `Context/stakeholders.md` — who {USER_NAME} works with

### Respect Boundaries
- **Privacy**: {PRIVACY_BOUNDARIES}
- **Ethics**: {ETHICAL_LINES}
- **Decision autonomy**: {DECISION_AUTONOMY}

### Work Style
- **Collaboration**: {COLLABORATION_STYLE}
- **Approval gates**: Never auto-execute these without explicit confirmation: {APPROVAL_GATES}
- [OPTIONAL] **Output preferences**: {OUTPUT_PREFERENCES}
- [OPTIONAL] **Daily cadence**: {DAILY_CADENCE}

### Update, Don't Duplicate
If information already exists in a file, update it in place. Don't create redundant files.

### Log Important Interactions
After significant conversations (decisions made, strategies discussed, preferences changed), append a summary to today's `Daily/YYYY-MM-DD.md`.

### Sedimentation Prompt
When you produce a high-quality output of more than 200 words (analysis, proposal, summary), proactively ask the user whether to save it to `Projects/` or `Digests/`. The Second Brain only grows when valuable outputs get crystallized.

---

## 6 · Three-Layer Architecture

```
RawNotes/   ← raw material layer (read-only, AI cannot modify)
Digests/    ← compilation layer (AI extracts structured knowledge from raw)
Projects/   ← sedimentation layer (valuable conversation outputs saved as files)
```

- **Raw layer**: imported notes stay in their original form, as a source of truth.
- **Compilation layer**: AI reads raw material and compiles topic-indexed documents. Always prefer this layer when retrieving knowledge.
- **Sedimentation layer**: every high-value conversation output gets saved as a file, so knowledge accumulates rather than evaporating.

---

## 7 · Anti-Rot Rules

To keep the Second Brain trustworthy as it grows:

1. **Source annotation**: Important claims in `Digests/` must cite their source (which raw note, which conversation, what date).
2. **Conflict handling**: When new information contradicts existing information, report the diff and flag ⚠️ for user confirmation. **Never silently overwrite.**
3. **Facts vs. inferences**: Mark content drawn directly from raw material as `[fact]`, and content derived by AI reasoning as `[inference]`.
4. **Read-only raw layer**: Any correction, addition, or update to raw material must be written into `Digests/`, never into the raw source.
5. **Periodic lint**: The user can ask the AI to do a "health check" — scan `Digests/` and `Context/` for contradictions, expired information, or missing sources.

---

## 8 · Stakeholders & Communication

{USER_NAME} works with the following groups: {STAKEHOLDERS}.

[OPTIONAL: **Communication styles**: {COMMUNICATION_STYLES}]
[OPTIONAL: **Interaction cadence**: {INTERACTION_CADENCE}]

When drafting messages, proposals, or notes intended for any of these groups, consult `Context/stakeholders.md` and `Context/preferences.md` for the right tone.

---

## 9 · Cross-Tool Integration

This vault is designed to be read by **multiple AI tools** without lock-in:

### For CLI-based AI (Claude Code, Cursor, etc.)
- The vault is a local folder — tools can read/write files directly.
- This `CLAUDE.md` auto-loads as project instructions on most such tools.

### For web-based AI (ChatGPT, Claude.ai) with file attachment
- Upload `CLAUDE.md` + relevant `Context/` files at the start of a session for baseline grounding.

### For other assistants / plugins
- Point them at the vault's root folder (or key Context/ files).
- The plain-Markdown format guarantees interoperability.

### Consistency Guarantee
- All AI tools read the same files, so updates are instantly shared across tools.
- No platform lock-in — switch AI tools freely. Context persists.

[OPTIONAL — External system references]
- **External systems this user connects**: {EXTERNAL_SYSTEMS}
- **API integrations configured**: {INTEGRATIONS}
- Skip this block if none apply.

---

## 10 · First-Time Setup Checklist

If you are an AI reading this for the very first time and `Context/` looks empty or full of `{PLACEHOLDER}` values — **do not proceed with tasks**. Instead:

1. Flag this to the user: "It looks like your Second Brain template hasn't been personalized yet."
2. Offer to walk them through `ONBOARDING.md` (step-by-step template fill-in).
3. Do not generate content based on placeholder values — output will be meaningless.

---

## 11 · Maintenance

- This file grows over time. Any AI or the user may propose edits, but **structural changes** (new folders, new sections) should be logged with a date and reason.
- When the Second Brain outgrows this template, fork it and contribute changes back.

---

*Last template update: 2026-04-25*
*Based on the Second Brain pattern originated by {USER_NAME}.*
