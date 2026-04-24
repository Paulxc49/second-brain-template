# Projects

> The sedimentation layer. Every high-value AI conversation output gets saved here as a file.

---

## Structure

One **subfolder per active project**:

```
Projects/
├── {project-name-1}/
│   ├── README.md          ← what this project is, goals, status
│   ├── decisions.md       ← ongoing decision log
│   ├── notes.md           ← working notes
│   └── outputs/           ← concrete deliverables
├── {project-name-2}/
│   └── ...
└── _archive/              ← completed or cancelled projects
```

---

## What to crystallize into Projects

- Analysis memos longer than 200 words
- Decision documents with context + reasoning
- Proposal drafts
- Research synthesis
- Strategy docs
- Anything a future you would want to reference

**Rule of thumb**: if it took AI 5+ minutes to generate and you found it useful, save it.

---

## What does NOT go in Projects

- Daily conversations (those go in `Daily/`)
- Reusable templates / frameworks (those go in `Resources/`)
- Topic-indexed knowledge (that goes in `Digests/`)
- Raw notes (those go in `RawNotes/`)

---

## File naming within a project

- `README.md` — project overview (required)
- `YYYY-MM-DD-{short-slug}.md` — dated outputs (decision memos, proposals)
- Thematic files as needed (`strategy.md`, `timeline.md`, `stakeholders.md`)

---

## AI usage

When you ask AI to work on a specific project:
- AI reads `Projects/{name}/README.md` for context
- AI consults other files in the subfolder as relevant
- AI writes new outputs into the same subfolder

When the project is done:
- Move the subfolder into `_archive/`
- Optionally, distill lessons-learned into `Digests/`
