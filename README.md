# Form 1040 Review Skill

A Codex skill for reviewing U.S. Form 1040 returns.

## What It Does

- Reviews the most recent return year in the provided dataset.
- Checks major return items against current-year tax-law parameters.
- Compares current return against prior-year return(s) for consistency.
- Generates structured findings and an audit-likelihood estimate.
- Produces a standalone DOCX risk register for major items.

## Repository Layout

- `skills/form-1040-review/SKILL.md`: Skill instructions and workflow.
- `skills/form-1040-review/scripts/review_1040.py`: Main analysis script.
- `skills/form-1040-review/references/current_tax_law_2025.json`: Law parameters and thresholds.
- `skills/form-1040-review/references/input_schema.json`: Normalized input schema.
- `skills/form-1040-review/references/major_items_reference.md`: Major-item key mapping.

## Quick Run

```powershell
$env:PYTHONUSERBASE='C:\Codex\.pyuser'
python C:\Codex\skills\form-1040-review\scripts\review_1040.py `
  --input <normalized_returns.json> `
  --output-dir C:\Codex\skills\form-1040-review\output\form-1040-review
```

## Outputs

- `review_summary.md`
- `review_findings.json`
- `form-1040-risk-report.docx`

## Install as a Local Codex Skill

Copy `skills/form-1040-review` into your Codex skills directory (for example `~/.codex/skills/`) and restart Codex.

## Disclaimer

This project provides technical review checks and risk heuristics, not legal or tax advice.