# Avatar Research Report Generator — Design Spec

**Date:** 2026-07-22
**Status:** Approved, pending implementation plan

## Purpose

A single-purpose automation, living inside the `AvatarResearch` project, that turns a
product/offer description into a **data-backed avatar (persona) research report** for
marketing and copywriting use.

The user "comes into the project," describes a product/offer (and optionally who it's
roughly for), and Claude runs live research across public signals and produces a full
report — saved as both a Markdown file and a polished, shareable HTML page styled like a
slide deck.

Modeled on the user's reference example (the "Turk Ultra Synergy" testosterone-supplement
avatar report: ICP Language Analysis, Failed Solutions, Desired Outcomes, Common
Objections), extended with explicit **Psychographics** and **Experiences / Lived Moments**
sections.

## Non-Goals (explicitly out of scope)

- **Persona discovery mode.** Earlier considered (product → shortlist of ranked personas);
  cut by the user. This automation only produces the deep-dive report. One report per run.
- **Ingesting the user's own private customer data** (call transcripts, CRM exports,
  surveys). Research is from public signals only. May be added later.
- **Standalone script / API tooling.** Delivered as a Claude skill within this project, not
  a runnable Python program with API keys.

## How the User Interacts With It

1. User types a request naming a product/offer, e.g.
   *"Do an avatar report for a natural testosterone support supplement for men 40+ who lift."*
2. `CLAUDE.md` routes product/offer or avatar-report requests to the `avatar-research` skill.
3. If the two required inputs are missing, the skill asks for them:
   - **(a) the product/offer** (what is being sold, key mechanism/benefit)
   - **(b) audience hint** (who it's roughly for — demographic/context starting point)
   Everything else is researched, not asked.
4. Claude executes the research playbook, builds a quote bank, then writes the report.
5. Outputs are saved to disk and the user is shown a summary + file paths.

## Architecture

Delivered as a **project Claude skill** plus a **thin `CLAUDE.md` router**. Rationale:
matches the "just come in and type" mental model, keeps heavy methodology out of every
session's context (loads only when triggered), and keeps templates modular/editable.

### Project structure

```
AvatarResearch/
├── CLAUDE.md                     # router: product/offer or avatar-report request → run skill
├── .claude/skills/avatar-research/
│   ├── SKILL.md                  # workflow, required inputs, mode of operation
│   └── references/
│       ├── research-playbook.md  # how to mine VOC, competitor ads, search trends
│       ├── report-template.md    # exact section structure + guidance per section
│       └── report.html.template  # visual HTML renderer, styled like the reference slides
├── reports/                      # outputs: reports/<slug>/report.md + report.html
├── research/                     # audit trail: research/<slug>/quote-bank.md + sources
└── docs/superpowers/specs/       # this spec
```

### Components (each with one clear purpose)

- **`CLAUDE.md` (router).** Small. Detects when a message describes a product/offer or asks
  for an avatar/persona report and directs Claude to invoke the skill. Does not contain the
  methodology.
- **`SKILL.md` (orchestrator).** Defines when to use the skill, the two required inputs, the
  end-to-end workflow (gather inputs → research → quote bank → write report → render HTML →
  save → report back), and pointers to the reference files. Loads the references as needed.
- **`research-playbook.md`.** The method for gathering data from the three approved source
  classes and turning raw signal into a structured quote bank.
- **`report-template.md`.** The canonical section list and what each section must contain,
  including formatting conventions (quote tables, intensity scores, do/don't copy tips).
- **`report.html.template`.** Self-contained HTML (inline CSS) that renders the same content
  visually, in the style of the reference screenshots (gradient headings, section cards,
  quote/evidence tables, objection cluster). Theme: clean, light, bold headers.

## Data Sources & Method

Three approved public source classes (confirmed by user):

1. **Voice-of-customer (public web):** Reddit threads, niche forums, YouTube comments,
   Amazon / Trustpilot reviews, Quora. The primary source of real buyer language and quotes.
2. **Competitor ads:** ad-library messaging (e.g. Facebook Ad Library) — proven angles,
   pains, and promises competitors pay to run. The `competitive-ads-extractor` skill may
   assist.
3. **Search trends / market data:** demand signals and related queries to understand what
   the audience is actively searching for and how they phrase it.

**Grounding rule (core to trustworthiness):** Collect real quotes and sources into a
**quote bank first**, then write the report *from* that bank. Every quote in the report
traces to a source captured in `research/<slug>/`. Claims that are reasonable inferences but
not directly sourced are explicitly flagged as **inferred**, so the user can tell evidence
from interpretation. No fabricated quotes, ever.

## Report Sections (the deliverable)

1. **Avatar Snapshot** — who they are in 3–4 lines (a named, human persona).
2. **Psychographics** — values, beliefs, identity, lifestyle, worldview.
3. **Problems & Pains** — ranked, each with real supporting quotes.
4. **Desired Outcomes** — table with emotional-intensity score (x/10) + evidence quotes
   (mirrors the reference "Desired Outcomes" table).
5. **Experiences / Lived Moments** — concrete day-in-the-life scenes and emotional trigger
   moments, with quotes (the "I used to take a lot of pictures, now I don't feel good on
   camera" type of lived detail).
6. **Failed Solutions** — attempt → why it failed table (mirrors the reference).
7. **Common Objections** — the reasons they don't buy (mirrors the reference objection map).
8. **ICP Language Analysis** — natural tone, emotional style, vocabulary patterns, and
   copywriting do/don't tips (mirrors the reference language-analysis slide).
9. **Sources** — links to the threads / reviews / ads / queries mined.

## Output

Per run, in a slug folder derived from the product + audience:

- `reports/<slug>/report.md` — full Markdown report (reusable as raw text for copy tasks).
- `reports/<slug>/report.html` — self-contained visual page styled like the reference deck.
- `research/<slug>/quote-bank.md` — collected quotes + source links (audit trail).

After saving, Claude shows a short summary (avatar name, top pains/desires) and the file
paths.

## Error Handling & Edge Cases

- **Missing required input:** skill asks for product/offer and/or audience hint before
  proceeding; does not invent the offer.
- **Thin research (obscure niche, few public signals):** proceed with what exists, clearly
  mark under-sourced sections, flag inferred content, and tell the user which sections are
  weakly evidenced rather than padding with invention.
- **Source access blocked / fetch fails:** note the gap in the Sources section and continue;
  never fabricate a quote to fill a hole.
- **Ambiguous/overly broad offer:** ask one clarifying question to narrow before researching.
- **Slug collision (same product researched twice):** append a short date/counter suffix so
  prior reports aren't overwritten.

## Testing / Validation

Since this is a prompt/skill automation (no executable unit-testable code), validation is by
**dry-run against the reference case**:

- Run the skill on a testosterone-support-supplement offer and confirm the output contains
  all 9 sections, real sourced quotes in the quote bank, correctly rendered HTML, and files
  saved to the right paths.
- Confirm inferred (non-sourced) content is flagged as such.
- Confirm the two-required-inputs gate triggers when inputs are omitted.

## Open Items

- Git: the project is not currently a git repository, so the spec is written to disk but not
  committed. Initialize git only if/when the user asks.
