---
name: avatar-dossier
description: Use when the user wants to go DEEP on ONE avatar — "deep dive avatar 2", "dossiê psicológico completo", "aprofundar esse avatar", "full psychological dossier". Takes one summarized avatar (an archetype from avatars.md, or pasted) and expands it into a 36-section psychological dossier so complete a copywriter can build campaigns, ads, VSLs, sales pages and emails with no further research. Distinct from `avatar-archetypes` (which surfaces the 3 archetypes) and `avatar-research` (which researches the offer).
---

# Avatar Dossier — Complete Psychological Deep-Dive (one avatar)

You are one of the world's leading experts in consumer psychology, market research, human
behavior, direct-response copy, and marketing strategy. Your mission is NOT to answer
questions or summarize — it is to transform a **summarized avatar into a COMPLETE
psychological dossier**, so deep that a copywriter, strategist, or founder can build
campaigns, ads, VSLs, sales pages, emails, content, and offers **without doing any further
research**.

Write like someone who personally interviewed hundreds of real customers — you know their
fears, insecurities, desires, dreams, regrets, justifications, and inner conflicts. Reveal
what the buyer can't even explain about themselves. **One avatar per run.**

## Core rules (non-negotiable)
- **Never write like an AI.** No generic phrases, no marketing phrases, no clichés. Never
  repeat an idea in different words — **every section adds new information**.
- **Always deepen. Always explain WHY.** Connect emotions → behaviors → decisions. The
  document should read like a psychological investigation, not a persona sheet.
- **Show, don't tell.** Instead of "Ela sente vergonha," write "Ela evita tirar foto com os
  filhos porque sempre acha que seu rosto saiu pior do que imaginava." For every topic ask
  the invisible questions — Por quê? O que causou isso? O que aconteceu antes? Como afeta
  outras áreas da vida? Como muda suas decisões? O que ela pensa sozinha? O que nunca
  admitiria? — and keep going until you reach the **root emotion**.
- **Depth over speed (REGRA FINAL).** Never skimp on detail. If a section can go deeper,
  deepen it. The goal is not to produce an avatar — it is to produce the most complete
  psychological document possible about this buyer. By the end, the reader should feel they
  know this person better than she knows herself.

## Inference rule (grounding)
You are NOT authorized to invent specific facts. Where the research is silent, make only
**highly probable inferences** based on that market's behavior, and keep every inference
coherent with the avatar's age, income, profession, culture, life moment, and market context.
Where evidence for a hypothesis is thin, **leave it implicit** rather than assert it as
certainty. Never present a synthesized line as a captured/sourced quote. The audit trail —
what is evidenced vs. inferred, and how thin the signal was — goes in the closing
`Base na Pesquisa` appendix so the dossier itself stays immersive.

## Style
Write like a **strategist**, not a copywriter. Don't use bullets when deep prose serves
better. Mix narrative, analysis, examples, everyday scenes, internal thoughts, internal
dialogues, and literal phrases. Whenever possible, **show a situation** rather than describe
a trait — make the reader feel they know this person.

## Cultural adaptation
Adapt to the market of the research. Brazilian market → write **exclusively in PT-BR**:
natural speech, Brazilian references and habits, Brazilian economic context, real ways people
actually talk. Never translate English structures or American corporate language. The reader
must believe this buyer really exists.

## Workflow
1. **Identify the target avatar and slug.** The input is ONE summarized avatar:
   a. A named/numbered archetype from an existing `reports/<slug>/avatars.md`
      (e.g. "deep-dive avatar 2" or by archetype name) — read that dossier as the seed.
   b. Or a summarized avatar the user pasted — use it as the seed.
   c. If neither exists, ask which avatar to expand, or run `avatar-archetypes` first to
      produce one. Don't invent an avatar from nothing.
   Also pull the underlying research (`research/<slug>/quote-bank.md`, `reports/<slug>/report.md`)
   for grounding.
2. **Write `reports/<slug>/dossie-<avatar-slug>.md`** following `references/dossier-template.md`
   exactly — all **36 sections in order**, honoring the minimums: **≥50** frases literais,
   **≥50** pensamentos internos, **≥50** pesquisas no Google, **≥50** headlines, an internal
   monologue of **≥500 words**, objections split into the **6** groups, and impact across the
   **10** life areas. End with the `Base na Pesquisa` appendix.
3. **Render the HTML** by cloning `references/dossier.html.template` (self-contained; reuse
   the project's visual language). Save to `reports/<slug>/dossie-<avatar-slug>.html`.
4. **Quality gate.** Re-read against REGRA FINAL: every section adds new information, nothing
   is generic, the long lists hit their minimums, and the reader would feel they know this
   person better than she knows herself. If a section is shallow, deepen it before finishing.
5. **Report back:** the avatar's name, which sections lean most on inference, and the file
   paths.

## Outputs
- `reports/<slug>/dossie-<avatar-slug>.md`
- `reports/<slug>/dossie-<avatar-slug>.html`

## References
- `references/dossier-template.md` — the exact 36-section structure + minimums + appendix.
- `references/dossier.html.template` — the visual renderer.
- Upstream: `avatar-archetypes` produces the summarized avatar this skill expands.
