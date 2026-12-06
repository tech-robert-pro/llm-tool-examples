# LLM Workflow Case Studies

> AI-assisted workflows from production documentation operations: a
> quarterly LLM terminology audit and a one-month legacy-guide conversion.
> Built to remove mechanical work, not writer judgment.

![Status](https://img.shields.io/badge/status-production--tested-green)
![Domain](https://img.shields.io/badge/domain-technical%20writing-blue)

---

## Overview

This repository documents AI-assisted workflows designed and run in
production documentation operations — not speculative demos. Each case
study records the method, the human-judgment gates, and the measured
outcome, so the workflow can be evaluated and reproduced by another
writer or team.

The philosophy throughout: LLMs handle the mechanical 70% — scanning,
restructuring, first-pass extraction — while accuracy, terminology, alt
text, and publishing decisions stay with the human. Every workflow keeps
an audit trail (pinned prompts, logs, recorded samples) so results are
defensible after the fact.

**At a glance:**

| Attribute | Detail |
| :--- | :--- |
| **Role** | Sole designer and operator of both workflows |
| **Methods** | Pinned-prompt LLM audits; assisted-conversion pipeline |
| **Deployment** | Quarterly in production (terminology); one production conversion campaign (legacy guides) |
| **Evidence** | Case studies with aggregate production numbers |
| **Status** | Documented methods, in production use |

---

## Case studies

| Case study | Result headline |
|---|---|
| [Terminology audit method](case-studies/terminology-audit-method.md) | Compliance held at **93–99%** across consecutive quarterly audits against a 90% target; deviation log traced one systemic template defect — fixed once, site-wide |
| [Legacy guide conversion](case-studies/legacy-guide-conversion.md) | **108 guides converted in one month**; per-guide time **3–4 hrs → under 1**; randomized 12-page QA sample passed WCAG 2.1 AA with zero issues |

---

## What's Inside

```
/
├── README.md
└── case-studies/
    ├── terminology-audit-method.md   # Quarterly LLM audit: pinned prompts,
    │                                 # versioned glossaries, seeded sampling
    └── legacy-guide-conversion.md     # Assisted-conversion pipeline: stages,
                                      # figure rules, sampled QA, redirects
```

---

## Background

Two production bottlenecks drove both workflows:

- **Terminology drift.** The same feature called three names across product
  lines: translators charge per inconsistency, support tickets multiply.
  Hand audits couldn't scale past a few guides per quarter.
- **Legacy conversion cost.** Old-format guides stranded readers and
  multiplied maintenance; converting by hand cost 3–4 hours per guide
  across a three-figure backlog.

The constraint shaping both solutions: **one writer, no engineering
support, and strict accuracy requirements for customer-facing
documentation.** Any automation had to produce draft-quality output that
humans verify — never final output that nobody checks.

---

## Principles

**1. Augmentation over automation.**
LLM output is a first draft. Humans decide. The goal is to move the
writer's hour from copy-paste to judgment, not to eliminate the writer.

**2. Auditability by design.**
Prompts are pinned and versioned; glossaries are pinned to a version;
samples are drawn with a recorded seed; every flagged item flows into a
human-owned log. Any result can be reproduced and explained after the
fact — essential when output influences customer-facing content.

**3. Honest verification at sustainable scale.**
Full-population checks are rarely feasible for a solo writer. Both
workflows verify by structured sampling with recorded methods — a
12-page random sample standing behind the conversion claim, seeded
quarterly samples behind the audit numbers — rather than either
pretending to check everything or checking nothing.

---

## Notes & Limitations

**Methods, not shipped code.** The production tooling behind these
workflows runs inside employer infrastructure and isn't published here;
the case studies document the methods precisely enough to evaluate and
adapt. On request in an interview, the design decisions behind each
stage can be discussed in detail.

**LLM-dependency caveat.** Assisted workflows inherit LLM failure modes:
hallucinated terms in audit output, mangled structure in extraction.
Both are mitigated the same way — nothing publishes without human
review, and logs make failures findable.

**Sampling is a bet.** A 12-page sample of 108 rebuilt pages means 96
pages carry sample-level, not page-level, assurance. The method records
that honestly rather than claiming blanket verification.

---

## Related Projects

- [Portfolio and case study](https://tech-robert-pro.github.io)
- [Documentation wiki](https://github.com/tech-robert-pro/wiki-project)
- [Terminology management](https://github.com/tech-robert-pro/terminology-management)
- [Hardware manual samples](https://github.com/tech-robert-pro/hardware-manual-samples)
- [Documentation templates](https://github.com/tech-robert-pro/documentation-templates)

---

## License

© 2026 Robert. All rights reserved.

Shared for portfolio and reference purposes. Workflow documentation is my
original work. Not licensed for commercial redistribution.
