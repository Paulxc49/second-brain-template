# Frameworks

> Decision models, analysis frameworks, checklists you reach for repeatedly.

A framework in this folder should:
- Be **actionable** — someone can apply it in a meeting or conversation
- Be **domain-agnostic enough** to use across projects
- Have **clear inputs and outputs** — not a vague "think about this"

Good candidates:
- Decision matrices (2x2, RICE, ICE)
- Judgment checklists ("before shipping", "before signing a contract")
- Analysis templates ("SWOT", "5 Whys", "Pre-mortem")
- Domain-specific frameworks you've refined over time

---

## File naming

`{framework-name-kebab-case}.md`

Examples:
- `prioritization-eisenhower-matrix.md`
- `pre-mortem-checklist.md`
- `decision-memo-framework.md`

---

## File format

```markdown
# {Framework Name}

> {one-line purpose}

## When to use

{1-3 bullets on triggering situations}

## Inputs

{what info you need before applying}

## Steps

1. {step 1}
2. {step 2}
3. {step 3}

## Outputs

{what you walk away with}

## Example

{a short worked example applying the framework}

## Variations / notes

{optional refinements, exceptions, when NOT to use}

---

*Added: {YYYY-MM-DD}. Last updated: {YYYY-MM-DD}.*
```

See `example-cost-benefit-checklist.md` for a minimal working example.
