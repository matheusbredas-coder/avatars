# Avatar Research Report Generator Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a project-local Claude skill that turns a product/offer description into a data-backed avatar research report, saved as Markdown + a styled HTML page.

**Architecture:** A thin `CLAUDE.md` router detects product/offer or avatar-report requests and invokes the `avatar-research` skill. The skill orchestrates a research → quote-bank → write → render → save workflow, drawing methodology and structure from three reference files. No executable runtime; the "program" is the skill instructions Claude follows.

**Tech Stack:** Claude Code skills (Markdown + YAML frontmatter), self-contained HTML/CSS for the visual report. No package dependencies, no build step.

## Global Constraints

- **Deliverable is content, not code.** "Tests" are acceptance-criteria checks (grep, structural review, HTML validity), not unit tests. Every task ends with an explicit verification step.
- **Not a git repository.** Do not run `git init` or commit unless the user explicitly asks. Per-task review is by file inspection. Where a step below would normally commit, it instead verifies.
- **Grounding rule (verbatim, non-negotiable):** Real quotes and sources are collected into a quote bank FIRST, then the report is written FROM that bank. Every quote in a report must trace to a captured source. Content that is inference, not sourced, must be explicitly labeled `(inferred)`. Never fabricate quotes.
- **Two required inputs:** (a) the product/offer, (b) an audience hint. Everything else is researched. If either is missing, the skill asks before researching.
- **Nine report sections, in this order:** Avatar Snapshot, Psychographics, Problems & Pains, Desired Outcomes, Experiences / Lived Moments, Failed Solutions, Common Objections, ICP Language Analysis, Sources.
- **Three data-source classes only:** public voice-of-customer, competitor ads, search trends. No private/user customer data in this version.
- **Output paths:** `reports/<slug>/report.md`, `reports/<slug>/report.html`, `research/<slug>/quote-bank.md`. Slug = kebab-case of product + audience; on collision append `-2`, `-3`, ….
- **Self-contained HTML:** the HTML report must inline all CSS (no external requests) so it opens offline.

---

### Task 1: Report template (canonical section structure)

**Files:**
- Create: `.claude/skills/avatar-research/references/report-template.md`

**Interfaces:**
- Produces: the canonical 9-section structure and per-section formatting rules referenced by `SKILL.md` (Task 4) and mirrored by the HTML template (Task 3). Section headings and table column names defined here are the contract other tasks reuse verbatim.

- [ ] **Step 1: Define acceptance criteria**

The file must contain all 9 section headings in order, and for each: a one-line purpose, what evidence it needs, and the exact format (prose / table columns / list). It must specify the `(inferred)` labeling rule and that quotes are verbatim with a source tag.

- [ ] **Step 2: Write the file**

Write `.claude/skills/avatar-research/references/report-template.md` with exactly this content:

````markdown
# Report Template — Avatar Research

The Markdown report has these 9 sections, in this exact order. Use these exact
`##` headings. Every quote is verbatim and ends with a source tag like `— r/Fitness`
or `— Amazon review`. Any statement not backed by a captured quote/source is labeled
`(inferred)`.

Report title line (H1): `# Avatar Report: <Persona Name> — <Product/Offer>`
Subtitle line: `> <Audience hint> · Researched <YYYY-MM-DD>`

## 1. Avatar Snapshot
Purpose: who this person is, in 3–4 lines. Give them a real first name and age range.
Format: short prose paragraph. End with a one-line "In their words:" verbatim quote.

## 2. Psychographics
Purpose: the inner world — values, beliefs, identity, lifestyle, worldview.
Format: a `|` table with columns `Dimension | Detail | Evidence`.
Rows (minimum): Core Values, Beliefs About the Problem, Identity/Self-Image,
Lifestyle, Worldview/Attitude. Evidence cell holds a short quote or `(inferred)`.

## 3. Problems & Pains
Purpose: the ranked pains driving them, most acute first.
Format: numbered list. Each item: **bold pain name** — one sentence, then a nested
verbatim quote line with source tag.

## 4. Desired Outcomes
Purpose: the transformation they dream of.
Format: a `|` table with columns `Desire | Emotional Intensity | Evidence/Quotes`.
Emotional Intensity is `x/10`. At least 5 rows, sorted by intensity descending.

## 5. Experiences / Lived Moments
Purpose: concrete day-in-the-life scenes and emotional trigger moments that make the
avatar feel real (e.g. "I used to take a lot of pictures, now I don't feel good on
camera"). This is lived detail, not abstractions.
Format: 3–5 bullets, each a **scene label** followed by 1–2 sentences painting the
moment, then a verbatim trigger quote with source tag.

## 6. Failed Solutions
Purpose: what they've already tried and why it let them down (fuels "unlike everything
else you've tried" positioning).
Format: a `|` table with columns `Attempt | Why It Failed`. The "Why It Failed" cell
leads with a verbatim quote, then a sentence of analysis.

## 7. Common Objections
Purpose: the reasons they hesitate or don't buy.
Format: 5–7 bullets, each **objection name** — the underlying fear in one line, then a
verbatim quote with source tag.

## 8. ICP Language Analysis
Purpose: how to actually write to them.
Format: four labeled sub-blocks:
- **Natural Tone** — 3–4 bullets on register, contractions, formality.
- **Emotional Style** — 3–4 bullets naming emotional states + a quote each.
- **Vocabulary Patterns** — the exact words/phrases/jargon they use (bulleted list).
- **Copywriting Tips** — a `|` table `❌ Avoid | ✅ Use Instead` with 5+ rows, mirroring
  the reference deck (weak generic claim vs. their-language rewrite).

## 9. Sources
Purpose: audit trail.
Format: bulleted list of the URLs/threads/reviews/ads/queries mined, grouped under
`### Voice-of-Customer`, `### Competitor Ads`, `### Search Trends`. Note any section
that is thinly sourced here.
````

- [ ] **Step 3: Verify**

Run: `grep -c '^## ' .claude/skills/avatar-research/references/report-template.md`
Expected: `9` (nine section headings).
Run: `grep -n 'inferred' .claude/skills/avatar-research/references/report-template.md`
Expected: at least one match (labeling rule present).
Manually confirm the four column-tables (Psychographics, Desired Outcomes, Failed Solutions, Copywriting Tips) all specify explicit column names.

---

### Task 2: Research playbook (the method)

**Files:**
- Create: `.claude/skills/avatar-research/references/research-playbook.md`

**Interfaces:**
- Consumes: the section list from Task 1 (research must produce evidence for each section).
- Produces: the quote-bank format (`research/<slug>/quote-bank.md` schema) consumed by `SKILL.md` (Task 4).

- [ ] **Step 1: Define acceptance criteria**

Must cover all three source classes with concrete search tactics, define the quote-bank file format, and restate the grounding rule (bank first, report second; label inferred; never fabricate).

- [ ] **Step 2: Write the file**

Write `.claude/skills/avatar-research/references/research-playbook.md` with exactly this content:

````markdown
# Research Playbook

Goal: gather REAL buyer language before writing anything. Build the quote bank first,
then write the report from it. Never invent a quote. Unsourced claims are labeled
`(inferred)` in the report.

Use `WebSearch` to find sources and `WebFetch` to read them. Aim for ~15–30 quotes
across sources before writing.

## Source class 1 — Voice-of-customer (primary)
Search patterns (substitute the product's problem/benefit terms):
- `site:reddit.com <problem> OR <benefit>` and `<problem> reddit`
- `<product category> reviews`, `<product category> amazon reviews`,
  `<product category> trustpilot`
- `<problem> "I feel"` / `<problem> "I used to"` — surfaces lived-moment language
- YouTube: `<problem> review` then read the comments
- Quora: `<problem> site:quora.com`
Capture: the pain, the desire, the exact phrasing, and emotional intensity signals.

## Source class 2 — Competitor ads
- Search the product category on Facebook Ad Library and similar; note the hooks,
  promises, and pains competitors pay to run.
- If the `competitive-ads-extractor` skill is available, use it.
Capture: recurring angles, the "big promise," and the objections ads pre-empt.

## Source class 3 — Search trends
- Look at what the audience actively searches: related queries, "people also ask",
  autocomplete phrasing, seasonal or rising interest.
Capture: demand phrasing (their words for the problem) and how big/urgent it looks.

## Quote bank format
Write `research/<slug>/quote-bank.md`:

```
# Quote Bank — <slug>
Product: <offer>   Audience: <hint>   Date: <YYYY-MM-DD>

## Voice-of-Customer
- "<verbatim quote>" — <source name> — <url>   [theme: pain|desire|experience|objection]

## Competitor Ads
- "<hook/claim>" — <brand/ad library> — <url>   [angle: ...]

## Search Trends
- <query/phrase> — <source> — [signal: rising|high volume|...]
```

Tag every entry with a theme so writing each report section is a lookup, not a guess.

## When signal is thin
Proceed with what exists. Mark under-sourced sections and flag inferred content. Tell
the user which sections are weakly evidenced. Do not pad with invention.
````

- [ ] **Step 3: Verify**

Run: `grep -iE 'reddit|ad library|trends' .claude/skills/avatar-research/references/research-playbook.md`
Expected: matches for all three source classes.
Run: `grep -c 'quote bank\|Quote Bank\|quote-bank' .claude/skills/avatar-research/references/research-playbook.md`
Expected: at least `2` (format defined + referenced).
Confirm the grounding rule and the "never invent a quote" line are present.

---

### Task 3: Visual HTML report template

**Files:**
- Create: `.claude/skills/avatar-research/references/report.html.template`

**Interfaces:**
- Consumes: the 9 sections from Task 1 (one styled block per section).
- Produces: a self-contained HTML skeleton with clearly-marked `<!-- FILL: ... -->`
  placeholders that `SKILL.md` (Task 4) clones and fills per report.

- [ ] **Step 1: Define acceptance criteria**

Valid self-contained HTML (all CSS inline, no external requests). Gradient headings and
section cards echoing the reference deck. One placeholder block per section, each clearly
commented. Tables styled. Responsive / prints cleanly.

- [ ] **Step 2: Write the file**

Write `.claude/skills/avatar-research/references/report.html.template` with exactly this content:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Avatar Report — FILL_TITLE</title>
<style>
  :root { --ink:#1b1b2f; --muted:#5b5b6b; --line:#ececf3; --card:#ffffff;
          --bg:#f7f7fb; --g1:#3b28cc; --g2:#e6007a; }
  * { box-sizing:border-box; }
  body { margin:0; background:var(--bg); color:var(--ink);
         font:16px/1.6 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif; }
  .wrap { max-width:960px; margin:0 auto; padding:48px 24px 80px; }
  h1 { font-size:40px; font-weight:800; margin:0 0 4px;
       background:linear-gradient(90deg,var(--g1),var(--g2));
       -webkit-background-clip:text; background-clip:text; color:transparent; }
  .subtitle { color:var(--muted); margin:0 0 40px; font-size:15px; }
  section { background:var(--card); border:1px solid var(--line); border-radius:16px;
            padding:28px 28px 8px; margin:0 0 24px; box-shadow:0 1px 2px rgba(20,20,50,.04); }
  section > h2 { font-size:24px; font-weight:800; margin:0 0 16px;
                 background:linear-gradient(90deg,var(--g1),var(--g2));
                 -webkit-background-clip:text; background-clip:text; color:transparent; }
  table { width:100%; border-collapse:collapse; margin:8px 0 20px; font-size:15px; }
  th { text-align:left; font-weight:700; padding:10px 12px; border-bottom:2px solid var(--line); }
  td { padding:10px 12px; border-bottom:1px solid var(--line); vertical-align:top; }
  tr:nth-child(even) td { background:#fafaff; }
  blockquote { margin:6px 0 14px; padding:8px 14px; border-left:3px solid var(--g2);
               color:#3a3a4a; background:#fbf3f8; border-radius:6px; font-style:italic; }
  .src { color:var(--muted); font-size:12px; font-style:normal; }
  .inferred { color:#a05a00; font-size:12px; font-weight:600; }
  .score { font-weight:800; color:var(--g1); white-space:nowrap; }
  ul { margin:6px 0 18px; padding-left:20px; }
  li { margin:6px 0; }
  .avoid { color:#c0143c; } .use { color:#0a8f43; }
  @media print { body{background:#fff;} section{box-shadow:none; break-inside:avoid;} }
</style>
</head>
<body>
<div class="wrap">
  <h1>FILL_PERSONA_NAME</h1>
  <p class="subtitle">FILL_OFFER · FILL_AUDIENCE · Researched FILL_DATE</p>

  <!-- FILL: Section 1 — Avatar Snapshot. <section><h2>Avatar Snapshot</h2> prose + blockquote </section> -->
  <!-- FILL: Section 2 — Psychographics. <section><h2>Psychographics</h2> table Dimension|Detail|Evidence </section> -->
  <!-- FILL: Section 3 — Problems & Pains. <section><h2>Problems &amp; Pains</h2> ordered list, each with blockquote </section> -->
  <!-- FILL: Section 4 — Desired Outcomes. <section><h2>Desired Outcomes</h2> table Desire|Emotional Intensity|Evidence, use <span class="score"> -->
  <!-- FILL: Section 5 — Experiences / Lived Moments. <section><h2>Experiences / Lived Moments</h2> scene bullets + blockquote -->
  <!-- FILL: Section 6 — Failed Solutions. <section><h2>Failed Solutions</h2> table Attempt|Why It Failed -->
  <!-- FILL: Section 7 — Common Objections. <section><h2>Common Objections</h2> bullets + blockquote -->
  <!-- FILL: Section 8 — ICP Language Analysis. <section><h2>ICP Language Analysis</h2> Natural Tone / Emotional Style / Vocabulary / Copywriting Tips table with .avoid/.use -->
  <!-- FILL: Section 9 — Sources. <section><h2>Sources</h2> grouped links -->
</div>
</body>
</html>
```

- [ ] **Step 3: Verify**

Run: `grep -c 'FILL: Section' .claude/skills/avatar-research/references/report.html.template`
Expected: `9`.
Run: `grep -ci 'http://\|https://\|cdn\|<script\|<link ' .claude/skills/avatar-research/references/report.html.template`
Expected: `0` (fully self-contained, no external requests, no scripts).
Open the file in a browser to confirm it renders (styled, no console errors).

---

### Task 4: SKILL.md orchestrator + output directories

**Files:**
- Create: `.claude/skills/avatar-research/SKILL.md`
- Create: `reports/README.md`
- Create: `research/README.md`

**Interfaces:**
- Consumes: `report-template.md` (Task 1), `research-playbook.md` (Task 2),
  `report.html.template` (Task 3).
- Produces: the `avatar-research` skill Claude invokes; defines required inputs, the
  workflow, and output paths used by `CLAUDE.md` (Task 5).

- [ ] **Step 1: Define acceptance criteria**

Valid frontmatter (`name`, `description`). Description triggers on product/offer or
avatar/persona-report requests. Body states the two required inputs, the numbered
workflow (gather → research → quote bank → write MD → render HTML → save → summarize),
the grounding rule, output paths, and slug/collision rule. Points to all three reference
files by relative path.

- [ ] **Step 2: Write the file**

Write `.claude/skills/avatar-research/SKILL.md` with exactly this content:

````markdown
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
````

Then write `reports/README.md`:

```markdown
# reports/
Generated avatar reports. One folder per report: `<slug>/report.md` (raw text for
copy tasks) and `<slug>/report.html` (styled, shareable). Created by the `avatar-research`
skill. Not committed unless the user initializes git.
```

Then write `research/README.md`:

```markdown
# research/
Audit trail for each report: `<slug>/quote-bank.md` holds the verbatim quotes and source
links the report was written from. Created by the `avatar-research` skill.
```

- [ ] **Step 3: Verify**

Run: `head -4 .claude/skills/avatar-research/SKILL.md`
Expected: opens with `---`, a `name: avatar-research`, and a `description:` line.
Run: `grep -c 'references/' .claude/skills/avatar-research/SKILL.md`
Expected: `>= 3` (all three reference files pointed to).
Run: `grep -iE 'quote bank|inferred|required input' .claude/skills/avatar-research/SKILL.md`
Expected: matches for grounding rule + required inputs.
Confirm `reports/README.md` and `research/README.md` exist.

---

### Task 5: CLAUDE.md router

**Files:**
- Create: `CLAUDE.md`

**Interfaces:**
- Consumes: the `avatar-research` skill (Task 4).
- Produces: the project instruction that routes relevant requests to the skill so the user
  can "just come in and type."

- [ ] **Step 1: Define acceptance criteria**

Short. Explains the project's one job and instructs Claude to invoke the `avatar-research`
skill when the user names a product/offer or asks for an avatar/persona/ICP report.

- [ ] **Step 2: Write the file**

Write `CLAUDE.md` with exactly this content:

```markdown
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
```

- [ ] **Step 3: Verify**

Run: `grep -c 'avatar-research' CLAUDE.md`
Expected: `>= 1`.
Confirm it names the two required inputs and stays under ~20 lines (thin router, not a
methodology dump).

---

### Task 6: End-to-end dry-run validation

**Files:**
- No new files. Exercises the whole skill against the reference case.

**Interfaces:**
- Consumes: everything from Tasks 1–5.

- [ ] **Step 1: Run the skill on the reference case**

In a fresh turn, prompt: *"Do an avatar report for a natural testosterone support
supplement for men 40+ who lift."* Let the skill run end to end.

- [ ] **Step 2: Verify outputs exist**

Run: `ls reports/*/report.md reports/*/report.html research/*/quote-bank.md`
Expected: all three files present under a sensible slug.

- [ ] **Step 3: Verify report completeness**

Run: `grep -c '^## ' reports/*/report.md`
Expected: `9` section headings.
Confirm the Markdown contains the four required tables (Psychographics, Desired Outcomes,
Failed Solutions, Copywriting Tips) and that quotes carry source tags.

- [ ] **Step 4: Verify grounding**

Open `research/<slug>/quote-bank.md` and confirm the report's quotes trace to entries
there. Confirm any non-sourced claims are labeled `(inferred)`. Confirm no quote is
fabricated (each has a source).

- [ ] **Step 5: Verify HTML**

Open `reports/<slug>/report.html` in a browser. Confirm all 9 sections render, styling
matches the intended look (gradient headings, cards, tables), and there are no external
requests (view-source: no `http`/`script`/`link` to remote hosts).

- [ ] **Step 6: Report result**

Summarize to the user: paths, persona name, whether all checks passed, and any sections
that came back thinly sourced.

---

## Self-Review

**1. Spec coverage:**
- Single-mode report generator → whole plan. ✓
- Claude skill + thin CLAUDE.md router → Tasks 4, 5. ✓
- Three data sources (VOC, competitor ads, search trends) → Task 2. ✓
- Nine sections incl. Psychographics + Experiences → Task 1 (+ mirrored in Task 3). ✓
- Quote-bank-first grounding + `(inferred)` labeling + no fabrication → Global Constraints, Tasks 2/4, verified Task 6. ✓
- Markdown + self-contained HTML output → Tasks 1/3, verified Task 6. ✓
- Output paths + slug/collision rule → Global Constraints, Task 4. ✓
- Required-inputs gate → Task 4/5. ✓
- Thin-signal handling → Task 2, surfaced in Task 6. ✓
- Directory structure (`reports/`, `research/`, `docs/superpowers/specs`) → Task 4. ✓
- Validation via reference-case dry run → Task 6. ✓

**2. Placeholder scan:** File contents are complete and literal; the only "placeholders" are the intentional `FILL_*`/`<!-- FILL -->` tokens in the HTML template (a designed feature) and `<slug>`/`<offer>` tokens the skill substitutes at runtime. No plan-level TODOs. ✓

**3. Type consistency:** Section headings, table column names (`Dimension | Detail | Evidence`; `Desire | Emotional Intensity | Evidence/Quotes`; `Attempt | Why It Failed`; `❌ Avoid | ✅ Use Instead`), file paths (`reports/<slug>/report.md`, `report.html`, `research/<slug>/quote-bank.md`), and the `avatar-research` skill name are used identically across Tasks 1, 3, 4, 5, 6. ✓
