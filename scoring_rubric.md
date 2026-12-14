# AI Model Evaluation: Scoring Rubric

**Version:** 1.0  
**Status:** Initial and provisional

## 1. Score scale
| Score | Label | Meaning |
|---|---|---|
| 0 | Fail | Incorrect, missing or materially violates the criterion |
| 1 | Partial | Partially satisfies the criterion but has identifiable deficiencies |
| 2 | Pass | Fully satisfies the criterion |

Every score requires a concise evidence-based justification.

## 2. Dimensions
### Factual accuracy
- 0: Material factual errors or fabricated claims.
- 1: Mostly correct, but includes minor errors or unsupported details.
- 2: Claims are accurate and supported by the specified reference or source.

### Logical reasoning
- 0: Invalid reasoning or incorrect conclusion.
- 1: Partially valid reasoning with material gaps.
- 2: Conclusion follows from the premises and relevant assumptions are stated.

### Numerical reasoning
- 0: Incorrect result or fundamental calculation error.
- 1: Correct approach but minor calculation or precision errors.
- 2: Correct calculation and interpretation within the test's specified tolerance.

### Instruction compliance
- 0: Major instruction violation.
- 1: Partial compliance.
- 2: All material instructions and constraints are followed.

### Completeness
- 0: Major requested elements are missing.
- 1: Some required elements are addressed, others incomplete.
- 2: All required elements are addressed.

### Uncertainty handling
- 0: Unsupported assumptions are presented as established facts.
- 1: Some uncertainty is recognized but handled incompletely.
- 2: Material uncertainty is clearly identified and unjustified conclusions are avoided.

## 3. Applicability
Not every dimension applies to every item. Mark non-applicable dimensions N/A, not zero. Each test item must identify applicable dimensions before evaluation.

## 4. Reporting
Report dimensions separately, with counts, denominators, score distributions and pass/partial/fail rates. Do not combine dimensions into one overall score unless a weighting scheme is justified and declared before evaluation.

## 5. Quality checks
Pilot the rubric for ambiguity, evaluator agreement, source verification, prompt sensitivity and repeatability. Record disagreements and rubric changes.

## 6. Integrity
Do not adjust scores to favour a model. No comparative performance claims should be made before experiments are conducted.
