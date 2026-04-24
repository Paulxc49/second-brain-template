# Second Brain Template

> A plain-Markdown, tool-agnostic scaffold for a personal Second Brain that any AI
> assistant can read. Turn scattered context into durable, evolving memory.

**Status**: v1.0 · **License**: MIT · **Language**: English

---

## Why this exists

Every time you start a conversation with an AI assistant, you re-explain who you are,
what you care about, and how you want to work. That context dies at the end of the
session. Your next AI forgets everything.

A Second Brain fixes this by putting your context into **Markdown files that any AI
can read directly** — no proprietary database, no platform lock-in, no opaque sync.

This template is the **starter scaffold**:

- ✅ Identity, goals, stakeholders, preferences — all in 4 Markdown files
- ✅ Works with Claude Code, Cursor, ChatGPT (with file access), and similar tools
- ✅ Three-layer architecture that grows as you use it: **Raw → Digests → Projects**
- ✅ Anti-rot rules so it stays trustworthy as it scales
- ✅ ~20-minute guided onboarding

---

## Who is this for

- 🎓 **Students** — thesis research, course notes, advisor meetings, career planning
- 🚀 **Founders** — company building, investor outreach, product decisions
- 🔬 **Researchers** — literature tracking, experiment notes, collaborator context
- 💼 **Professionals** — client work, project history, stakeholder communication
- 🎨 **Creators** — content pipeline, brand voice, audience understanding
- 🧑‍💻 **Developers** — project context, tech decisions, learning journal

If you work across multiple AI tools and want continuity, this is for you.

---

## Quick start (20 minutes)

1. **Clone or download** this template:
   ```bash
   git clone https://github.com/YOUR-FORK/second-brain-template.git my-second-brain
   cd my-second-brain
   ```

2. **Open the folder** in your Obsidian vault, or open with any AI tool that supports
   file context (Claude Code, Cursor, etc.):
   ```bash
   claude  # if using Claude Code
   ```

3. **Run onboarding**:
   - Tell the AI: **"Run the onboarding process as described in `ONBOARDING.md`."**
   - Answer 6 phases of questions (~20 minutes).
   - The AI will populate all `Context/` files for you.

4. **Verify**:
   - Open `Context/about-me.md` — should show your real info, no `{PLACEHOLDER}`.
   - Open `CLAUDE.md` at the root — should reference you by name in Sections 1 and 2.

5. **Use**:
   - Start a new conversation with any AI tool.
   - Ask something work-related.
   - AI will consult `Context/` files automatically (if your tool supports project
     instructions) or will reference them when you @mention files.

---

## What's inside

```
second-brain-template/
├── CLAUDE.md              ← Master navigation (AI reads this first)
├── ONBOARDING.md          ← 20-min guided setup
├── README.md              ← You are here
│
├── Context/               ← Who you are (the core of your Second Brain)
│   ├── about-me.md        ← Identity, goals, projects, knowledge areas
│   ├── stakeholders.md    ← People you work with + communication styles
│   ├── boundaries.md      ← Privacy / ethical lines / decision autonomy ⭐
│   ├── preferences.md     ← Collaboration style, approval gates, output prefs
│   ├── goals.md           ← [optional] longer-term goals / OKRs
│   └── tools.md           ← [optional] external integrations
│
├── Daily/                 ← Daily logs — grows with use
├── Projects/              ← Crystallized outputs — grows with use
├── Digests/               ← Compiled knowledge — grows with use
├── Resources/             ← Templates / frameworks / examples — grows with use
├── Tasks/                 ← To-dos — grows with use
│
├── RawNotes/              ← [optional] Imported raw notes (read-only)
├── Intelligence/          ← [optional] Competitive/academic research
├── Publications/          ← [optional] Output content for distribution
└── Code/                  ← [optional] Code snippets and configs
```

**6 folders grow on their own as you use the Second Brain**. Start empty, fill up naturally.

---

## How it works

### Three-layer architecture

```
RawNotes/   →   Digests/   →   Projects/
raw material    compilation    sedimentation
(read-only)     (AI-organized) (from high-value conversations)
```

1. **Raw layer** — Original notes, imported from Apple Notes / Evernote / wherever. Stays unchanged as a source of truth.
2. **Compilation layer** — AI reads raw material and distills topic-indexed documents into `Digests/`. When you need to retrieve knowledge, look here first.
3. **Sedimentation layer** — Every high-value AI conversation output (analysis, proposal, decision memo) gets saved as a file in `Projects/`. Knowledge accumulates over time.

### Anti-rot rules

As the Second Brain grows, these 5 rules keep it trustworthy:

1. **Source annotation** — claims in Digests must cite the source raw note or conversation.
2. **Conflict handling** — when new info contradicts old, flag the diff, don't silently overwrite.
3. **Fact vs. inference** — mark `[fact]` vs `[inference]` content separately.
4. **Read-only raw layer** — never modify RawNotes directly; write corrections into Digests.
5. **Periodic lint** — run a health check every month for contradictions, expired info, missing sources.

See `CLAUDE.md` Section 7 for the full anti-rot protocol.

---

## Customization

Out of the box, this template is **domain-agnostic**. Customize by:

- **Adding fields to `Context/` files** as your situation gets more specific (e.g. a
  student might add `Context/dissertation.md`; a founder might add `Context/pitch.md`).
- **Enabling optional folders** (`Publications/`, `Code/`, `Intelligence/`) when you
  start producing that kind of output.
- **Adding skills** — if you have recurring workflows (content pipelines, research
  routines, etc.), create a `Skills/` folder and define them as `.md` procedures. See
  the companion project [second-brain-skills](#) for generic skill patterns.

---

## Design philosophy

- **Plain Markdown** — human-readable, diff-able, tool-agnostic, future-proof.
- **Identity first** — the hardest part of AI collaboration is context transfer. Get
  identity and boundaries right, and everything else follows.
- **Grow with use** — the template is intentionally empty in `Daily/`, `Projects/`,
  `Digests/`. The Second Brain is defined by what you put in, not what ships with it.
- **AI-agnostic** — works with any AI tool that can read local files. Your context
  is not locked into any vendor.
- **Anti-rot** — scale without losing trust. Every claim is sourceable, every conflict
  is surfaced, every inference is marked.

---

## Inspirations

- **Tiago Forte — "Building a Second Brain"** — the PARA method and capture/organize/distill/express loop
- **Andy Matuschak's Evergreen Notes** — atomic notes, densely linked
- **Obsidian / LogSeq communities** — personal knowledge management patterns
- **Paul Chow's Second Brain** — the original vault this template was abstracted from

---

## FAQ

**Q: Do I need Obsidian?**
A: No. Any Markdown editor works. Obsidian is recommended because of wiki-links, graph view, and plugin ecosystem, but VS Code or any text editor is fine.

**Q: What AI tools are supported?**
A: Any tool that can read local `.md` files. Claude Code, Cursor, ChatGPT Desktop with file access, Warp AI, Continue, Codeium with project context — all work. For tools without file access, paste `CLAUDE.md` + relevant `Context/` files into the conversation.

**Q: How often should I update Context/ files?**
A: Update when something structurally changes (role, primary goal, major new stakeholder). Otherwise, they're stable. Daily/Projects grow constantly; Context/ is slower.

**Q: Is my data private?**
A: Your files are local. Whether AI tools you use send them to servers is a function of those tools, not of this template. Check each tool's privacy policy.

**Q: Can I share part of my Second Brain with a collaborator?**
A: Yes — copy specific `Projects/` subfolders or `Digests/` into a shared repo. Keep `Context/` private (it's your identity).

---

## License

MIT. Fork freely. If you build something useful, a link back is appreciated but not required.

---

*Template abstraction and onboarding design: v1.0 (2026-04-25)*
*Built for the age where AI is your constant collaborator.*
