# Prompts

> Reusable prompt snippets for recurring AI tasks.

---

## What goes here

Any prompt you've refined to the point where you'd rather reuse it than re-write it.

Good candidates:
- Critique prompts ("review this draft like a harsh editor")
- Summarization prompts ("distill this 20-page paper into 5 bullets")
- Brainstorming prompts ("generate 20 variations of this one-liner")
- Role-play prompts ("act as a skeptical investor and grill my pitch")
- Rewrite prompts ("translate this jargon into plain English")
- Research prompts ("do a structured literature review on X")

---

## File naming

`{verb}-{object}.md`

Examples:
- `critique-draft.md`
- `summarize-paper.md`
- `brainstorm-variations.md`
- `steelman-argument.md`

---

## File format

```markdown
# {Prompt Name}

## Purpose

{what this prompt achieves}

## Inputs

{what you need to provide when using it}

## The prompt

```
{the actual prompt text — copy-paste ready}
```

## Typical output

{what you'd expect back}

## Tips

{refinements, when to use which version, common failure modes}
```

---

## How to use in a conversation

Three patterns:

1. **Direct copy-paste** — open the file, copy the prompt block, paste into chat
2. **Reference by filename** — "Use the prompt in `Resources/prompts/critique-draft.md` on this essay"
3. **Compose with context** — "Apply `critique-draft.md` but focus specifically on logical gaps"

---

## Growth strategy

Add a prompt when:

- A specific AI interaction produced unusually good output → save the prompt
- You find yourself re-typing the same instructions → extract to a file
- You discover a novel prompt pattern (few-shot, chain-of-thought, etc.) that works → save as a pattern template

Over time, this folder is your **prompt vault** — your most portable AI-era asset.
