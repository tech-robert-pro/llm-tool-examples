# LLM Tool Examples

> Scripts exploring LLM automation for technical writing workflows: documentation summarization, FAQ generation, and template population. Built to reduce repetitive tasks, not replace writer judgment.

![Status](https://img.shields.io/badge/status-experimental-yellow)
![Python](https://img.shields.io/badge/python-3.9+-blue)

---

## Overview

This repository contains experimental scripts that explore how large language models can augment—not automate—technical writing workflows. These tools target repetitive, low-judgment tasks (e.g., populating template placeholders) while leaving creative decisions, accuracy verification, and tone calibration to human writers.

These aren't production systems. They're proofs-of-concept that demonstrate how I approach workflow optimization when documentation bottlenecks emerge.

**At a glance:**

| Attribute | Detail |
| :--- | :--- |
| **Role** | Sole developer and maintainer |
| **Duration** | Ongoing experimentation since 2023 |
| **Scope** | 2 tool proofs-of-concept + 1 production case study |
| **Stack** | Python 3.9+, REST API integrations (OpenAI, Anthropic, or open-source LLMs) |
| **Status** | Experimental (scripts); production-tested (case study workflow) |

---

## Production case studies

See [case-studies/terminology-audit-method.md](case-studies/terminology-audit-method.md)
for the production-tested version of the terminology auditing workflow this
repo explores: pinned prompts, versioned glossaries, seeded sampling, and a
deviation log that traced a systemic template defect. Deployed quarterly;
compliance held at 93–99% against a 90% target.

---

## What's Inside

```
/
├── README.md                     # This file
├── chatbot-integration/          # Simple Q&A bot for internal knowledge bases
│   ├── main.py
│   ├── requirements.txt
│   └── README.md                 # Setup and usage instructions
├── doc-summarizer/               # Auto-summarizes long technical documents
│   ├── summarize.py
│   ├── config.yaml               # Token limits, summarization depth
│   └── README.md
└── case-studies/
    └── terminology-audit-method.md  # Production case study: quarterly audit,
                                      # pinned prompt, versioned glossary, seeded sampling
```

---

## Background

Documentation teams face recurring bottlenecks that don't require human judgment but consume significant time:

- **Template drudgery**: Repetitive sections (warranty info, compliance statements, spec tables) get copy-pasted with minor variations.
- **Summarization overload**: Long troubleshooting guides need executive summaries for different audiences.

The constraint shaping the solution was straightforward: **one writer with limited bandwidth, no engineering support for building custom tools, and strict accuracy requirements for customer-facing documentation.** Any automation had to produce draft-quality output that humans could verify, not final-quality output that required no oversight.

---

## Approach

Three principles guided development.

**1. Augmentation over automation.**
Scripts generate first drafts or structured suggestions; humans make final decisions. The goal is to reduce time-to-first-draft, not eliminate the drafting step.

**2. Transparency in generation.**
Every script includes logging that captures:
- Prompt sent to LLM
- Response received
- Confidence score (if applicable)
- Timestamp and API version

This audit trail matters when debugging inaccuracies or explaining output to stakeholders. The cost: more verbose code and larger log files.

**3. Modular, swap-in architecture.**
Scripts are designed so you can swap the underlying LLM (OpenAI → Anthropic → local model) without rewriting the pipeline. Configuration lives in YAML files; business logic stays separate from API calls. The cost: additional abstraction layers that add complexity for simple use cases.

---

## Outcome

Measured in production, the terminology-audit workflow (see the case study above):

- Held terminology compliance at **93–99%** across consecutive quarterly
  audits, against a 90% target
- Traced recurring deviations to a **systemic template defect** — fixed once,
  eliminating the entire deviation class for future guides
- Kept human judgment in the loop: every flagged term flows into a
  human-owned log for severity triage and glossary feedback

The proof-of-concept scripts in this repository follow the same design
principles but are experimental.

**Tradeoffs acknowledged:**
- Automation introduces hallucination risk; output must be verified against source material
- LLM API costs accumulate with high-volume use; cost-benefit analysis required per use case
- Maintenance burden increases as LLM APIs evolve; scripts need regular updates to stay compatible

---

## Notes & Limitations

**Experimental status.** The scripts in this repository are not production-ready. They work well on sample data but may fail unpredictably on edge cases or malformed input. Use only for draft generation; never deploy directly to customer-facing channels without human review.

**LLM API dependencies.** Most scripts assume access to commercial LLM APIs. Running locally requires downloading open-source models (Gemma, Mistral, etc.), which demands significant GPU resources. Cost and hardware requirements vary by model choice.

**Accuracy tradeoffs.** LLMs make mistakes. A script might invent feature names, misattribute specifications, or fabricate regulatory compliance statements. Human verification is mandatory for anything customer-facing.

**No proprietary integrations.** Scripts use generic API patterns; they don't connect to internal systems (ticketing, CMS, translation memories) unless you add those connectors yourself.

---

## Related Projects

- [Portfolio and case study](https://tech-robert-pro.github.io)
- [Hardware manual samples](https://github.com/tech-robert-pro/hardware-manual-samples)
- [Documentation wiki](https://github.com/tech-robert-pro/wiki-project)
- [Terminology management](https://github.com/tech-robert-pro/terminology-management)
- [Documentation templates](https://github.com/tech-robert-pro/documentation-templates)

---

## Contributing

These scripts are not intended for external contribution. If you'd like to discuss ideas or report bugs, please open an issue rather than submitting pull requests.

---

## License

© 2026 Robert. All rights reserved.

Shared for portfolio and reference purposes. Code is my original work; any third-party libraries used are subject to their respective licenses. Not licensed for commercial redistribution.

---

<!--
MAINTENANCE
Last reviewed: December 2026
Review cadence: Quarterly (LLM API changes frequently)
Contact: tech.robert@protonmail.com
-->
