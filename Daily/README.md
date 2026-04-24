# Daily

> A file per day. Captures what happened, what was decided, what's open.

---

## File naming

`YYYY-MM-DD.md` — one file per calendar day.

Example: `2026-04-25.md`

---

## What goes in a daily file

- **Conversations / meetings** — short summaries, key decisions, action items
- **Important events** — calls, client interactions, internal discussions worth remembering
- **Decisions made** — even small ones, if they affect future work
- **Open loops** — things that were raised and not resolved
- **Personal notes** — mood, energy, reflection (optional)

Keep entries **terse**. A daily file should be scannable in 30 seconds next month.

---

## What does NOT go in Daily

- **Full project docs** — those go in `Projects/{project}/`
- **Reference material** — goes in `Digests/` or `Resources/`
- **Verbatim transcripts** — you want summaries, not recordings
- **To-dos** — use `Tasks/` for active action tracking

---

## Format suggestion

```markdown
# 2026-04-25

## Context for the day
- {what you were working on / thinking about}

## Meetings / calls
- **{time} {who}**: {topic, 1-2 line summary, any decisions}

## Decisions
- {what was decided, why}

## Actions created
- [ ] {action} ({owner}, {due}) → see `Tasks/current.md`

## Notes
- {anything else worth preserving}

## Open loops
- {things raised but unresolved}
```

---

## AI usage

AI tools will scan Daily/ when you ask things like:
- "What did we discuss yesterday?"
- "When did I decide X?"
- "Summarize last week's conversations with client Y"

Keep Daily/ well-formatted and AI retrieval is free.

---

## Growth

- This folder grows daily and indefinitely
- No need to prune — old dailies are historical record
- Every ~year, consider archiving to `Daily/archive-YYYY/` to keep the main view focused
