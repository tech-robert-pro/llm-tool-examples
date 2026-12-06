# Legacy Guide Conversion — AI-Assisted Pipeline Case Study

> De-branded production case study. Process and aggregates only — no code,
> no internal paths, no content. The numbers match the production records
> behind the portfolio-wide claims.

## The problem

A production wiki had grown by accretion: newer product guides lived as
single pages, but ~108 legacy monitor guides still existed in the old
multi-page format — one page per section, `Introduction`/`Full Guide`
splits, inconsistent templates from different eras. Customers hit dead
ends; support linked to fragment pages; every fix had to be made in
several places at once.

Converting by hand had a known cost: **3–4 hours per guide**, most of it
mechanical — restructuring, re-uploading figures, relinking. At 108
guides, that was a quarter of pure grind.

## The approach

The conversion pipeline had stages, with human judgment concentrated at
the two points where it paid:

1. **Extract** — scripted conversion of the old page content into a
   structured intermediate form (Markdown + figures inventory).
2. **Fix by hand** — every TODO alt text filled, SEO description written,
   known extraction misses corrected. *Human, always.*
3. **Figure audit** — a contact sheet of every exported figure for
   rapid visual review: crops must contain only the drawing, never the
   section heading or step-number markers (the page prints its own).
4. **Build** — templated output generating the final wikitext page, with
   a build report flagging anything needing attention (figures converted
   from SVG to PNG for weight, spec values differing from source).
5. **Publish + retire** — new single page goes live; old fragment pages
   become redirects (external sites link to them — URLs must not die),
   then batch-retired.

## Results (November 2026, aggregate)

- **108 legacy guides converted in one month.**
- Per-guide conversion time: **3–4 hours → under 1 hour** (the human
  stages — alt text, SEO descriptions, figure review — remained manual
  by design; the restructuring became mechanical).
- **QA by sampling:** a randomized 12-page sample of the rebuilt pages
  passed WCAG 2.1 AA automated audit with **zero issues** — full-population
  verification was impractical within the deadline; sampling with a
  recorded method was the honest, defensible alternative.
- One cache-related gotcha surfaced and was fixed process-wide: rebuilt
  pages initially served stale to anonymous visitors until a bulk
  cache-purge became part of the launch checklist.

## Why this works as a writing workflow

The LLM-assisted portions (extraction, restructuring suggestions) were
treated as **draft generators, never publishers**. The pipeline's value
wasn't replacing judgment — it was removing the 70% of mechanical work
that surrounded the judgment, so the writer's hour went into alt text
and accuracy instead of copy-paste. The random-sample QA is the
philosophy in miniature: verify honestly at a scale you can sustain,
rather than pretend at a scale you can't.
