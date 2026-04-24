# Contributing

Thanks for considering a contribution. This template is meant to evolve as the AI-tool ecosystem and personal-knowledge-management practices mature.

## What contributions are welcome

- **Template refinements** — clearer placeholder names, better default guidance, improved onboarding flow
- **New framework examples** in `Resources/frameworks/` — domain-agnostic frameworks only
- **New prompt examples** in `Resources/prompts/` — universally useful prompts
- **New Context files** if a category of user consistently needs something we don't cover (e.g. a `Context/health.md` for medical practitioners)
- **Translations** of the template into other languages (fork the repo, maintain a `-zh`, `-es`, `-ja` variant)

## What we don't accept

- **Personal / domain-specific content** — e.g. "Resources/frameworks/my-company-strategy.md"
- **Tool-specific skills** that don't generalize (those belong in companion repos)
- **Vendor-specific integrations** hardcoded into the template (integrations live in `Context/tools.md` per user)

## How to contribute

1. Fork this repo
2. Create a branch: `git checkout -b my-improvement`
3. Make your changes
4. Test by running onboarding on a blank copy
5. Open a PR with a short description of what changed and why

## Style guidelines

- **Markdown files**: use level-2 `##` headings as top-level sections (level 1 `#` is the file title)
- **Placeholders**: `{UPPER_SNAKE_CASE}` format
- **Examples in comments**: use HTML comments `<!-- ... -->` not inline Markdown, so they don't render
- **Keep files concise**: target ≤ 200 lines per file. Split if longer.
- **No personal info** in committed files. Ever.

## Questions?

Open an issue before a large PR. A 5-minute conversation usually saves hours of rework.
