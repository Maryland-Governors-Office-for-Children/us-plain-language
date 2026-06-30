# us-plain-language

A Claude Code / agent **skill** that writes and rewrites text in US federal
plain-language style — the [Federal Plain Language Guidelines](https://www.plainlanguage.gov)
and the principles of the **Plain Writing Act of 2010**.

It is a pure instruction document (`SKILL.md`) — no APIs, no external tools. It is the
US-English counterpart to the popular `govuk-style` skill, with one thing that skill
can't claim: in the US, plain language for federal public-facing content is **the law**.

## What it does

Given any text, it rewrites for a first-read understanding: reader-first inverted
pyramid, active voice, short sentences, verbs over nominalizations, "you"/"we",
"must" not "shall", sentence case, descriptive links, acronyms expanded on first use.
The aim is to **open content up, not dumb it down**.

## Install

Drop the `us-plain-language/` folder into your skills directory
(`~/.claude/skills/` for Claude Code) and invoke it by name, or let it auto-trigger
when you ask to "plain-language" a document.

## Scope

Rules apply to produced prose. Code, data tables, and direct quotations keep their own
conventions.

## Extending it

For an organization-specific house style, layer a thin skill on top that adds your
audiences, document types, and vocabulary, deferring to this one for the underlying
plain-language rules.

## License / source

Based on public-domain US federal guidance (plainlanguage.gov, digital.gov, USWDS).
