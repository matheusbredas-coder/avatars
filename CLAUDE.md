# AvatarResearch

This project turns a product/offer into **data-backed avatar research** for marketing and
copywriting. Three skills form a funnel: research an offer → segment into 3 archetypes →
deep-dive one archetype.

## Routing

**`avatar-research`** — research an offer from scratch. When the user describes a
product/offer, names a target audience, or asks for an avatar / persona / ICP /
customer-research **report**, invoke `avatar-research`. It researches real public signal and
produces ONE 9-section report. Do not hand-roll a persona from memory.

**`avatar-archetypes`** — turn research into **3** archetypes. When the user asks for the
**3 arquétipos / archetypes / buyer personas / perfis de compra**, or says "turn this research
into avatars", invoke `avatar-archetypes`. It analyzes the market and writes 3 distinct,
moderate-depth avatar dossiers. If no research exists yet, it builds the quote bank first
(via `avatar-research`'s playbook) and then extracts.

**`avatar-dossier`** — deep-dive **one** avatar. When the user wants to go all the way in on a
single avatar — "deep dive avatar 2", **dossiê psicológico completo**, "aprofundar esse
avatar", "full psychological dossier" — invoke `avatar-dossier`. It expands one summarized
avatar (an archetype from `avatars.md`, or pasted) into an exhaustive 36-section dossier for
copy production.

Rule of thumb: **one report about the audience → `avatar-research`; the 3 distinct buyers →
`avatar-archetypes`; everything about ONE of them → `avatar-dossier`.**

If the user hasn't given both the **product/offer** and an **audience hint**, ask for the
missing one before researching.

Outputs are saved under `reports/<slug>/` — `report.md`/`report.html` (research),
`avatars.md`/`avatars.html` (archetypes), and `dossie-<avatar>.md`/`.html` (deep-dive); the
supporting quote bank under `research/<slug>/`.
