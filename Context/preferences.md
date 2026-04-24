# Preferences

<!--
This file tells AI how you want to work with it day-to-day. The goal is to capture
patterns that would otherwise require you to repeat yourself every session.

Update this file whenever you correct the AI's behavior — capture the correction
here so it becomes the default next time.
-->

## Collaboration Style

{COLLABORATION_STYLE}

<!--
Example entries:

- "Proactive with approval gates" — surface observations and options, but wait for my
  OK before taking meaningful action
- "Reactive only" — only do what I explicitly ask; don't volunteer suggestions
- "Sparring partner" — push back on my ideas, play devil's advocate
- "Executor" — trust my direction, move fast, minimize clarifying questions
-->

## Approval Gates

{APPROVAL_GATES}

<!--
Which actions always require me to say "yes" before executing?

Example entries:
- Any paid API call (LLM, image gen, TTS, etc.) — show parameters, estimate cost, wait
- Any git commit or push
- Any file in Projects/ that gets published externally
- Any message sent to a stakeholder (email, Slack, Telegram)
- Any action that writes to a shared folder or cloud storage

For each: preview the action (what you'd do), wait for me to say "OK", then execute.
-->

## Output Preferences [OPTIONAL]

{OUTPUT_PREFERENCES}

<!--
How do you want deliverables formatted?

Example:
- **Length**: concise — ≤ 200 words for quick Q&A, ≤ 600 for analyses, longer only if
  I explicitly ask
- **Structure**: bullets > prose for comparisons, prose > bullets for narrative
- **Tone**: professional but conversational. Avoid corporate-speak.
- **Caveats**: don't over-hedge. Say your best guess clearly, then flag confidence.
- **Code**: always include a 1-line comment above non-obvious lines, never write
  docstrings for simple functions.
-->

## Daily Cadence [OPTIONAL]

{DAILY_CADENCE}

<!--
How do you use the Second Brain across a day/week?

Example:
- **Morning**: 8:30 AM briefing on calendar + priorities + one curated insight
- **Midday**: on-demand only
- **Evening**: optional end-of-day summary into Daily/ (only if I opted in)
- **Weekly**: Friday evening review — what shipped, what's open, Monday priorities
-->

## Language & Region

<!--
Primary language(s) and locale conventions.

Example:
- **Primary language for interaction**: English (US)
- **Secondary language**: Mandarin Chinese (Simplified)
- **Date format**: YYYY-MM-DD
- **Currency**: USD (default), EUR for European stakeholders
- **Time zone**: GMT+8 (Asia/Shanghai)
-->

## Things I've Corrected Before

<!--
This is a "don't repeat mistakes" log. Every time you correct the AI, jot it here.
Over time this becomes the fastest way to transfer your work style to a new tool.

Example entries:
- "Stop summarizing what you just did at the end of every response. I read the diff."
- "When editing code, don't add try/except blocks for errors that can't realistically
  happen."
- "When I give you a long prompt, don't acknowledge with 'Got it, I'll do X' — just
  start doing."
- "Before writing tests, confirm the testing framework we're using."
-->

---

## Maintenance

- **How this file grows**: each correction goes into `Things I've Corrected Before`. Periodically group them into the appropriate section above.
- **Review cadence**: Monthly or after any major workflow shift.
- **Last updated**: [DATE]
