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
