# ONBOARDING

> **Goal**: turn this empty template into your personalized Second Brain in ~20 minutes.
> **Method**: let an AI interview you, then auto-fill the Context/ files.

---

## For the user

You have two ways to onboard:

### Option 1 — AI-guided interview (fastest, recommended)

1. Make sure you're using an AI tool that can read and write files in this folder
   (Claude Code, Cursor, or similar).
2. Open this file in the tool.
3. Tell the AI: **"Run the onboarding process as described in this file."**
4. Answer the AI's questions (it will walk you through 6 phases, ~20 minutes total).
5. The AI will populate all `Context/` files and confirm completion.

### Option 2 — Self-guided fill-in

1. Open each file in `Context/` (`about-me.md`, `stakeholders.md`, `boundaries.md`, `preferences.md`).
2. Replace every `{UPPER_SNAKE_CASE}` placeholder with your own value.
3. Read the `<!-- Example -->` comments for guidance on each field.
4. Delete `[OPTIONAL]` sections you don't need.
5. Delete `goals.md` and `tools.md` if they don't apply.
6. Update `CLAUDE.md` at the root with the same values (Identity section in Section 1–2).

Either way, when you finish, **delete this `ONBOARDING.md` file** (or keep it as a reference for re-onboarding later).

---

## For the AI agent (⬇ read from here if you're running the onboarding)

You are onboarding a new user into their Second Brain. Your job is to:

1. Conduct a friendly, efficient interview covering 6 phases (A–F below).
2. Capture responses.
3. Fill in all `Context/` files by replacing every `{UPPER_SNAKE_CASE}` placeholder with the user's response.
4. Update `CLAUDE.md` at the vault root with Identity values (Section 1 and 2).
5. At the end, show the user a summary of what was filled in and what was left as `[OPTIONAL]`.

**Ground rules:**

- Ask **one phase at a time**. Don't dump all questions at once.
- After each phase, confirm what you captured and ask "anything to add?" before moving on.
- **Required fields are marked ✅. Optional fields are marked ⬜.** Skip optional if the user says "skip" or leaves blank.
- If the user's answer is vague, ask one clarifying question, then move on with best-guess.
- Write in the user's own words when filling files — do not paraphrase to sound more formal.
- At the end, do not proceed with any other tasks until the user confirms the Second Brain is ready.

---

### Phase A — Identity (5 fields)

Ask the user:

> "Let's start with who you are. I'll ask 5 quick questions.
>
> ✅ 1. What's your name or preferred handle?
> ✅ 2. What's your role? (e.g. student, founder, advisor, researcher, doctor)
> ✅ 3. What's your domain or field? (e.g. wealth management, machine learning, clinical nursing)
> ⬜ 4. Primary location?
> ⬜ 5. Life / career stage? (e.g. graduate student year 2, early-career analyst, mid-career founder)"

**Write into**: `Context/about-me.md` (Identity section) and `CLAUDE.md` Section 2.

---

### Phase B — Goals & Context (4 fields)

Ask the user:

> "Now let's capture where you're heading.
>
> ✅ 1. What's your primary goal for the next 12 months? (one clear sentence)
> ✅ 2. What 2–5 projects are actively taking your time right now? (one bullet each, with 1 line of context)
> ✅ 3. What are 3–7 knowledge areas you engage with deeply? (list them)
> ⬜ 4. How do you learn best? (visual / reading / conversational / hands-on)"

**Write into**: `Context/about-me.md` (Goals section).
If the user says they want quarterly OKRs tracked, also populate `Context/goals.md`. Otherwise delete `goals.md`.

---

### Phase C — Stakeholders (1 required + 2 optional)

Ask the user:

> "Who do you work with, communicate to, or answer to?
>
> ✅ 1. List the 3–8 groups that matter most in your day-to-day. For each: group name + how often you interact.
> ⬜ 2. How does your communication style change between groups? (e.g. formal with supervisors, casual with peers)
> ⬜ 3. Any boundaries around stakeholder communication? (e.g. never draft messages to X without showing me first)"

**Write into**: `Context/stakeholders.md`.

---

### Phase D — Boundaries (3 required) ⭐ most important phase

Explain to the user why this matters before asking:

> "This phase defines what the AI must NEVER do without your authorization. Please be specific — vague boundaries lead to mistakes."

Then ask:

> "✅ 1. What information must never leave this vault or be shared externally?
>    (e.g. client names, financial details, unpublished research, health info)
>
> ✅ 2. What categories of work will you NOT ask AI to help with?
>    (e.g. ghost-writing papers you submit as your own, fabricating quotes, impersonation)
>
> ✅ 3. Decision autonomy — what can AI execute on its own vs. what needs your explicit approval?
>    (I'll suggest a starting table and you can adjust.)"

For question 3, show the user this starting table and let them edit:

| Action                          | AI auto | Needs approval |
|---------------------------------|:-------:|:-------------:|
| Read any file in this vault     |   ✅    |               |
| Edit Daily/ logs                |   ✅    |               |
| Edit Digests/                   |   ✅    |               |
| Create new Projects/ subfolder  |         |      ✅        |
| Call paid APIs                  |         |      ✅        |
| Git push / deploy               |         |      ✅        |
| Send external messages          |         |      ✅        |
| Delete any file                 |         |      ✅        |

**Write into**: `Context/boundaries.md`.

---

### Phase E — Workflow (2 required + 2 optional)

Ask the user:

> "How do you want AI to work with you?
>
> ✅ 1. Collaboration style: proactive (surface suggestions, wait for OK) / reactive (only do what I explicitly ask) / sparring partner (push back) / executor (move fast, minimal questions)?
>
> ✅ 2. Approval gates: which actions always need your 'yes' before executing? (e.g. any paid API, any message to stakeholders, any git push)
>
> ⬜ 3. Output preferences? (length, bullets vs prose, tone, hedging)
>
> ⬜ 4. Daily cadence? (morning briefing, weekly recap, on-demand only)"

**Write into**: `Context/preferences.md`.

---

### Phase F — External Tools (all optional)

Ask the user:

> "Last phase, quick. Can skip entirely if you don't use external integrations.
>
> ⬜ 1. What external systems does AI need to know about? (Calendar, Notion, Slack, GitHub, Telegram, etc.)
>
> ⬜ 2. Any API integrations configured? (LLM APIs, TTS, image gen — just names, not keys)"

If user skips → delete `Context/tools.md`.
If user answers → populate `Context/tools.md`.

---

### Wrap-up

After all phases:

1. Show the user a summary table:
   ```
   ✅ Identity          → Context/about-me.md      [filled]
   ✅ Goals             → Context/about-me.md      [filled]
   ✅ Stakeholders      → Context/stakeholders.md  [filled]
   ✅ Boundaries        → Context/boundaries.md    [filled]
   ✅ Preferences       → Context/preferences.md   [filled]
   ⬜ Goals (extended)  → Context/goals.md         [skipped — deleted]
   ⬜ Tools             → Context/tools.md         [filled / skipped]
   ✅ Root CLAUDE.md    → Identity sections        [updated]
   ```

2. Confirm: **"Your Second Brain is live. All `{PLACEHOLDER}` values in Context/ have been replaced. Want me to delete ONBOARDING.md, or keep it for reference?"**

3. Once confirmed, do not proceed to other tasks until the user initiates one. The Second Brain is ready.

---

## Tips for re-onboarding later

- Your identity, goals, stakeholders, boundaries, or preferences will shift over time.
- Re-open each `Context/` file directly and edit — no need to re-run this whole process.
- For a full refresh (e.g. after a major career pivot), you can copy this file back from the template repo and re-run onboarding.

---

*This template ships with the Second Brain Template. If you built a better onboarding flow, PR it back.*
