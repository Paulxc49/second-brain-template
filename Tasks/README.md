# Tasks

> Active to-dos and priorities. Keep it minimal.

---

## Primary file

**`current.md`** — the single source of truth for active tasks.

Format:
```markdown
# Current Tasks

## High Priority
- [ ] {task} {optional: due date, context}
- [x] {completed task — keeps momentum visible}

## Medium Priority
- [ ] {task}

## Low Priority / Someday
- [ ] {task}

## Completed
- [x] {archived completed task with date}

---
*Ask AI: "what should I focus on today?" for prioritized recommendations based on this list + Daily logs.*
```

---

## Format discipline

- **Use checkbox format** — `- [ ]` / `- [x]` — works in Obsidian / GitHub / most editors
- **One line per task** — if it needs more explanation, link to a Projects/ file
- **Mark completed** don't delete — keeps a visible record of progress

---

## What goes in Tasks vs Projects

- **Tasks/current.md** = one-line action items you'll actually tick off
- **Projects/{name}/** = the context, plan, and outputs around a project

A task often references a project: `[ ] Draft Q3 strategy memo → see Projects/q3-strategy/`

---

## What goes in Tasks vs Daily

- **Tasks/** = things still to do
- **Daily/** = things already done or decided

When you complete a task, mark it `[x]` in `current.md` and consider noting it in that day's Daily log if it's significant.

---

## AI usage

AI will:
- Scan `current.md` when you ask "what should I focus on?" or "what's on my plate?"
- Cross-reference Daily/ logs to detect stale tasks
- Suggest task prioritization based on upcoming deadlines + stakeholder context

---

## Optional: extended task tracking

If you need more structure (e.g., GTD contexts, Kanban columns), add more files:

- `someday-maybe.md` — things you might do eventually
- `waiting-for.md` — items blocked on external people
- `projects-active.md` — linking to Projects/

But start with just `current.md`. Add more only if simple doesn't scale.
