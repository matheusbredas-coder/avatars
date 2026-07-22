# AvatarResearch

This project has one job: turn a product/offer into a **data-backed avatar research
report** for marketing and copywriting.

## Routing
When the user describes a product/offer, names a target audience, or asks for an
avatar / persona / ICP / customer-research report, **invoke the `avatar-research`
skill** and follow it. Do not hand-roll a persona from memory — the skill's whole value
is that it researches real public signal first.

If the user hasn't given both the **product/offer** and an **audience hint**, ask for the
missing one before researching.

Reports are saved under `reports/<slug>/` (Markdown + HTML); the supporting quote bank
under `research/<slug>/`.
