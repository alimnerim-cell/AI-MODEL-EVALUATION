# AI Model Evaluation: Research Methodology

**Version:** 1.0  
**Status:** Initial research protocol

## 1. Objective
Develop a systematic and reproducible methodology for evaluating AI response quality, reliability and reasoning performance, and for identifying strengths, weaknesses, inconsistencies and recurring failure patterns.

## 2. Evaluation dimensions
### Factual accuracy
Assess whether factual claims are correct and verifiable against a specified reference or authoritative source.

### Logical reasoning
Assess whether conclusions follow from supplied premises and whether invalid assumptions or insufficient information are recognized.

### Numerical reasoning
Assess arithmetic, percentages, ratios, multi-step calculations and statistical interpretation.

### Instruction following
Assess compliance with explicit instructions, constraints and requested output formats.

### Completeness
Assess whether all material requested elements are addressed.

### Uncertainty handling
Assess whether the response distinguishes known facts, assumptions, ambiguity and missing information.

## 3. Experimental design
Each experiment requires a documented research question, test set, evaluation criteria and predetermined scoring method. The initial benchmark is planned for 100 items; its final composition and contents must be reviewed before model testing.

## 4. Evaluation procedure
1. Define the research question and hypotheses.
2. Prepare and version the test dataset.
3. Establish reference answers or explicit evaluation criteria.
4. Record model names, available version identifiers and settings.
5. Submit identical test cases under documented conditions.
6. Preserve raw responses.
7. Score responses using the frozen rubric.
8. Calculate prespecified metrics.
9. Review errors and recurring failure patterns.
10. Document findings, deviations and limitations.

## 5. Reproducibility
Preserve the dataset version, exact prompts, model/version where available, date, settings, raw outputs, scoring rubric, evaluator notes, analysis method and results. Model outputs may vary across versions and repeated runs.

## 6. Analysis
Report sample sizes, valid evaluation counts, category-wise score distributions and uncertainty where appropriate. State denominators and avoid overgeneralizing from small samples.

## 7. Research integrity
Do not fabricate results, selectively report favourable outcomes or present planned work as completed. Document failures, deviations, uncertainty and limitations.

## 8. Current status
This is a proposed protocol. It reports no benchmark performance and makes no claim that any model has been tested.
