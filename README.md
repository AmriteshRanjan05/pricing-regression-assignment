# Pricing Refactor Regression Analysis

A Python standard-library analysis of an assignment dataset comparing order totals from two pricing implementations (`v1_total` and `v2_total`). The analysis looks for a systematic regression while distinguishing it from intentional repricing and small rounding differences.

## Repository contents

The assignment material is in [`Amritesh_23_CS_049_Assingment_4_Answers/`](./Amritesh_23_CS_049_Assingment_4_Answers/):

- `analyze_pricing.py` — reads the pricing comparison CSV, groups order differences, prints summary diagnostics, and emits JSON answers.
- `ANSWERS.md` — written explanation of the investigation and the reported findings.
- `answers.json` — machine-readable answers.

## Important reproducibility note

The script expects a file named **`pricing_diff.csv` in the same directory as `analyze_pricing.py`**. That CSV is not present in the repository's current tracked file tree. Therefore, the script cannot currently be run end-to-end from a fresh clone.

Obtain the original assignment CSV from its authorised course/source and place it at:

```text
Amritesh_23_CS_049_Assingment_4_Answers/pricing_diff.csv
```

Do not substitute fabricated rows for the original assignment dataset. Until the source CSV is added, the numeric findings below are the values already recorded in the repository's `ANSWERS.md` and `answers.json`, not a fresh rerun performed from this repository.

## Reported findings

According to the current answer files:

| Measure | Recorded result |
|---|---:|
| Rows with any non-zero difference | 16,000 |
| Orders identified in the fragile + express group | 985 |
| Total overcharge in that group | $19,779.14 |
| Unaffected non-books baseline mean absolute difference | $0.00988265306122449 |

The written analysis describes the likely double-application of an express surcharge as a **data-based hypothesis**, because the refactored source implementation is not included.

## Run the analysis

From the repository root, after adding the authorised CSV to the exact path above:

```bash
python3 Amritesh_23_CS_049_Assingment_4_Answers/analyze_pricing.py
```

The script uses only the Python standard library; no third-party package installation is required.

## Engineering review / next steps

This is currently a focused data-debugging assignment, not a full-stack application. Before using it as a major software-engineering portfolio project:

1. Include the authorised input data or provide a documented, legally shareable data-generation method.
2. Add automated tests for the regression-identification logic and numeric summaries.
3. Refactor the analysis logic into small reusable functions.
4. Add an optional CSV/JSON output mode and clear input validation.
5. Consider a small dashboard only after the reproducible analysis and tests are complete.

## Scope and limitations

- The source pricing implementation is not included, so the code-level cause is not proven.
- The input CSV is not currently tracked in this repository.
- The reported results have been transcribed from the existing answer files; they are not independently re-computed here.
