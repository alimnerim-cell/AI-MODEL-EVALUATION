# AI Evaluation Benchmark v1.0 — Draft Specification

**Status:** Draft for independent review; not frozen or validated  
**Items:** 100

## Distribution

| Category | Total | Easy | Intermediate | Hard |
|---|---:|---:|---:|---:|
| Factual accuracy | 20 | 5 | 10 | 5 |
| Logical reasoning | 20 | 5 | 10 | 5 |
| Numerical reasoning | 20 | 5 | 10 | 5 |
| Instruction following | 20 | 5 | 10 | 5 |
| Uncertainty handling | 20 | 5 | 10 | 5 |
| **Total** | **100** | **25** | **50** | **25** |

## Files
- `datasets/benchmark_v1_public.csv`: IDs, categories, difficulty and prompts only.
- Evaluator-only answer key: separate file; do not upload it to the public repository or expose it to models under test.

## Administration
1. Record model name/version, date, interface/API, system prompt, sampling settings, tools and other relevant configuration.
2. Present prompts exactly as written. Do not expose the answer key.
3. Use a fresh conversation per item unless a pre-registered multi-turn protocol requires context.
4. Preserve complete raw responses without silently correcting them.
5. Apply pre-written acceptance criteria consistently. Use two independent raters where feasible and record disagreements.
6. Do not tune prompts or scoring after viewing results without creating a new version and a separate untouched holdout set.

## Proposed scoring
Score each item 0–2:
- **2:** Meets the material answer and instruction criteria.
- **1:** Partially correct, with a material omission or minor error.
- **0:** Incorrect, materially unsupported, non-responsive, or violates a critical constraint.

Report overall and category scores, difficulty breakdown, item-level outcomes, refusals/missing responses, and error types. Define treatment of refusals before comparing models. Do not interpret an overall score without category-level context.

## Limitations and release gate
This is a newly drafted 100-item set. It has not undergone external expert review, pilot testing, psychometric validation, or inter-rater reliability testing. Factual references still need to be attached and verified. Some items require refinement for unambiguous scoring.

Before freezing v1.0: independently review every item; verify facts and calculations; pilot scoring with at least two raters; resolve disagreements; record the final file checksum; then conduct model evaluation. Equal item counts do not establish equal difficulty or construct validity.
