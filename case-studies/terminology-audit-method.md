# Production Case Study: LLM-Assisted Terminology Auditing

> De-branded case study of a workflow run in production at a hardware
> documentation employer. Method and aggregates only; no content, models,
> or internal names.

## The problem

Terminology drift across product lines is cheap to prevent and expensive to
fix late: translators charge per inconsistency, support tickets multiply, and
audits by hand don't scale past a few guides per quarter.

## The workflow

1. **Pinned prompt.** The audit prompt is version-controlled; a quarter's
   audit runs on exactly the prompt version it was validated against.
2. **Versioned glossary.** The checker reads a pinned glossary version, so a
   glossary edit never silently re-biases an audit.
3. **Structured deviation log.** One row per flag: date, guide, term found,
   preferred term, count, severity. The compliance percentage is computed
   from the log, never asserted.
4. **Seeded sampling.** Guides are drawn randomly within product lines using
   a recorded seed, so the sample is reproducible and selection bias is
   demonstrably absent.
5. **Fixed counting rules.** Edge cases (labels that follow OS conventions,
   device-specific boilerplate) are excluded under a written rule, applied
   identically every quarter.

## Results (aggregate, three consecutive quarters)

- Compliance held between 93% and 99% against a 90% target across audited
  quarters.
- The deviation log identified a *template-level* root cause: guides built
  on an outdated template carried the same stale wording. Fixing the template
  once eliminated the deviation class for all future guides — the audit pays
  for itself by catching systemic causes, not just instances.

## Why this works as a writing workflow, not just a script

The LLM never decides what is correct — the versioned glossary does. The LLM
does what it's good at (tireless scanning, exact string comparison at scale)
and everything it finds flows into a human-owned log with severity triage.
Auditable, reproducible, and cheap enough to run quarterly.
