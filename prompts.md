# Reproducible Analysis Prompts

## Data-quality review

```text
Review the attached task-impact dataset. Check for missing values, duplicate task IDs, category inconsistencies, scores outside the 1–5 scale, and contradictions between the recommended mode and the risk or oversight scores. Report issues without silently changing the source data.
```

## Descriptive analysis

```text
Using the attached hypothetical dataset, calculate average AI-assistance potential, human judgment, risk if wrong, and verification need by work category. Rank tasks by AI Opportunity Score and Human Oversight Score. Clearly state that the data is illustrative and does not measure job displacement.
```

## Interpretation

```text
Identify four patterns in the task-level results. Separate evidence from interpretation. Do not infer causation, productivity gains, or employment effects. Explain which tasks could use AI assistance only with human review and why.
```

## Sensitivity check

```text
Test whether the ranking changes if risk and verification are treated as more important than frequency. Describe which conclusions remain stable and which depend on the scoring assumptions.
```

