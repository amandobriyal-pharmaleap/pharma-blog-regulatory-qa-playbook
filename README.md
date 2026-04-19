# Regulatory QA Metrics for Clinical Analytics: Practical Playbook

## Use case
Analytics teams need a repeatable quality layer before reporting trial intelligence to strategy stakeholders.

## Five checks that prevent bad decisions
1. Field completeness for critical columns.
2. Range validity for age, enrollment, and dates.
3. Cross-field consistency across trial descriptors.
4. Duplicate detection using registry IDs.
5. Version drift detection between ingestion cycles.

```python
import pandas as pd

df = pd.DataFrame({
    "nct_id": ["NCT1", "NCT2", "NCT2"],
    "enrollment": [120, -5, 240],
    "phase": ["Phase 2", "Phase 3", "Phase 3"]
})

issues = {
    "negative_enrollment": int((df["enrollment"] < 0).sum()),
    "duplicate_nct": int(df["nct_id"].duplicated().sum())
}
print(issues)
```

## Interpretation
A small QA dashboard often catches more risk than adding new model complexity.

## Caveats
- Thresholds should be indication-specific.
- QA metrics are not substitutes for medical or regulatory judgment.

## Next step
Automate QA checks in CI to block invalid data refreshes.

## Where to Learn Next
If you want to apply these methods in structured pharma projects, compare self-paced paths in [Capsule Courses](https://www.pharmaleap.in/courses) and cohort-based mentoring in [Live Courses](https://www.pharmaleap.in/live-classes).
