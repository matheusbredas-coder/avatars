---
name: avatar-research
description: Use when the user describes a product/offer and wants a marketing avatar/persona report, or asks for an avatar/ICP/customer-persona report. Researches public voice-of-customer, competitor ads, and search trends, then produces a data-backed report (Markdown + styled HTML) covering psychographics, problems, desires, lived experiences, failed solutions, objections, and language analysis.
---

# Avatar Research Report Generator

Produce ONE data-backed avatar research report per run.

## Required inputs (ask if missing — do not invent)
1. **Product/offer** — what's being sold + its core mechanism/benefit.
2. **Audience hint** — who it's roughly for (starting point; everything else is researched).
If the offer is very broad or ambiguous, ask one narrowing question before researching.

## Grounding rule (non-negotiable)
Build the quote bank FIRST, then write the report FROM it. Every quote is verbatim with a
source tag. Any claim not backed by a captured source is labeled `(inferred)`. Never
fabricate a quote. If signal is thin, proceed, mark under-sourced sections, and tell the user.

## Workflow
1. Confirm the two required inputs.
2. Make a `<slug>` = kebab-case of product + audience. If `reports/<slug>/` exists, append
   `-2`, `-3`, … .
3. **Research** per `references/research-playbook.md`. Gather ~15–30 quotes across the three
   source classes. Save them to `research/<slug>/quote-bank.md` in the playbook's format.
4. **Write the Markdown report** following `references/report-template.md` exactly (all 9
   sections, in order, with the specified tables/formats). Save to `reports/<slug>/report.md`.
5. **Render the HTML** by cloning `references/report.html.template`, replacing the
   `FILL_*` header tokens and each `<!-- FILL: Section N -->` comment with the real styled
   content for that section. Keep it self-contained. Save to `reports/<slug>/report.html`.
6. **Report back**: show the persona name, top 3 pains and top 3 desires, note any thinly
   sourced sections, and print the three file paths.

## Outputs
- `reports/<slug>/report.md`
- `reports/<slug>/report.html`
- `research/<slug>/quote-bank.md`

## References
- `references/research-playbook.md` — how to gather data + quote-bank format.
- `references/report-template.md` — the exact 9-section structure.
- `references/report.html.template` — the visual renderer.
