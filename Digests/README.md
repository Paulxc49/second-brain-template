# Digests

> The compilation layer. Structured knowledge distilled from raw material.

---

## Purpose

Digests answer the question: **"What do I know about X?"**

One topic per file, aggregated from:
- Multiple raw notes
- Past conversations
- External research
- Your own analysis

**AI reads Digests first** when you ask about a topic. This is the fastest retrieval layer.

---

## File naming

`{topic-slug}.md` — kebab-case, describe the topic.

Examples:
- `prompt-engineering-patterns.md`
- `investor-meeting-notes-compiled.md`
- `research-methods-literature-review.md`

---

## File format

```markdown
# {Topic}

> {one-line description}

## TL;DR

{3-5 bullets — the most important takeaways}

## Key points

### {Sub-topic 1}
{compiled knowledge with source annotations}

### {Sub-topic 2}
...

## Sources

- `RawNotes/{source-1}.md` — {what it contributed}
- Conversation on {YYYY-MM-DD} — {what it contributed}
- {external link} — {what it contributed}

## Open questions

{things not yet resolved — gaps in understanding}

---

*Last compiled: {YYYY-MM-DD}*
```

---

## Source annotation (mandatory)

Every substantive claim in a Digest **must cite its source**. Patterns:

- Direct quote from raw note: `> "exact quote" — RawNotes/source.md`
- Paraphrase with source: `{claim} [source: RawNotes/source.md]`
- Derived reasoning: `{inference} [inference, from {bases}]`

This is the core anti-rot rule. Digests without sources are untrusted.

---

## Facts vs. inferences

- `[fact]` — drawn directly from a source
- `[inference]` — derived by AI reasoning or your own synthesis

Mark inferences clearly. Future you will appreciate knowing which claims are load-bearing.

---

## When to update a Digest vs create a new one

- **Update existing**: new info fits the same topic → append to existing file
- **Create new**: info is a distinct topic → new file
- **Split**: a Digest has grown past ~500 lines → split by sub-topic

---

## AI usage

AI will:
- Read Digests when retrieving topic-level knowledge
- Propose new Digests when raw material crosses a "this is now a recognized topic" threshold
- Flag conflicts when new material contradicts existing Digest content (never silently overwrites)
