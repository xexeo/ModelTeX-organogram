![organograma-magic logo](logo.png)

# organograma-magic - Organization charts (organogramas) with TikZ

Hierarchies drawn from a short description. Part of the *-magic* family of diagram packages (bpmnx, uml-magic, base-magic, ...); it uses [base-magic](https://github.com/xexeo/base-magic) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: Work in progress.

Web site: https://xexeo.github.io/organograma-magic/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Source

Everything comes from `organograma-magic.dtx` (literate program). `organograma-magic.ins` is written by hand; `latex organograma-magic.ins` generates `organograma-magic.sty`, and `lualatex organograma-magic.dtx` typesets the manual.

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
