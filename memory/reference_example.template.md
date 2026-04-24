---
name: {what external system — e.g. "Bug tracker: Linear project FOO"}
description: {one-line summary of what's there and when to reference}
type: reference
---

<!--
Use this template for:  pointers to external systems AI should know exist.

Reference memories are the LIGHTEST type — they just tell AI "there's a thing over
there". They don't instruct behavior.

To use: copy this file, rename it `reference_<short-slug>.md`, fill in, add to MEMORY.md.
-->

## What this is

{1-2 sentences describing the external system/resource}

## Location / URL

{URL or access path — no credentials here; those go in a .env or password manager}

## Access

<!-- How does the user (or AI, via MCP) interact with it? -->

- {read-only / read-write / manual browse only}
- {authentication method — "OAuth via Claude Code", "password manager reference", etc.}

## When to reference this

<!-- Concrete scenarios where AI should check this resource -->

- {e.g. "When asked about bug counts, check Linear dashboard"}
- {e.g. "When composing release notes, cross-reference closed issues"}

## Related files in this vault

<!-- Optional pointers -->

- {e.g. "See Digests/product-roadmap.md for strategic context"}
