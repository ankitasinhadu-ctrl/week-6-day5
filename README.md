# Defend Your Stack's Carbon Story — Green Retrofit Audit (Path B)

Lab submission for **Green Software & Sustainable AI**. This is a **Path B** retrofit audit: a consultant-style green-software review of an existing bootcamp artifact, defended in a slide deck with GSF-aligned improvements.

**Audited artifact:** BANT Lead Qualification Agent (finance-sector autonomous agent) — https://github.com/ankitasinhadu-ctrl/Week-4-Day-5-Autonomous-Agent

**Functional unit (R):** one qualified lead (one full Greet → BANT → Score conversation).

## Files in this repository

| File | What it is |
|---|---|
| `Green_Retrofit_Audit_BANT_Agent.pptx` | The slide deck — 13 content slides + title. Defends the assessment (hotspots, assumptions, skeptic line), maps hotspots to the four GSF pillars, proposes 4 prioritized improvements, and closes with a measurement plan, caveats, and a before/after hypothesis. The completed audit template is also in the deck's speaker notes. |
| `audit-template.md` | The completed Path B retrofit audit template (artifact, user journey, hotspots, prioritized green opportunities, measurement plan, risks/tradeoffs). |
| `README.md` | This file. |

## Green Software Patterns referenced

- **Cache static data** — https://patterns.greensoftware.foundation/catalog/cloud/cache-static-data/ (persist embeddings; cache common answers)
- **Scale infrastructure with user load** — https://patterns.greensoftware.foundation/catalog/cloud/scale-infrastructure-with-user-load/ (scale-to-zero when idle)

The smaller-model recommendation is deliberately **not** mapped to a pattern — an honest non-match rather than a forced one.

## Honesty note

All quantitative figures in the deck are **illustrative** (showing expected direction and magnitude), pending the measurement plan. Tokens and cost are used as a proxy for energy; no exact kWh or "carbon neutral" claims are made.
