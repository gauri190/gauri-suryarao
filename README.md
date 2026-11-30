# Aeron Systems - Environmental Data Quality Checker

An explainable Python screening pipeline for environmental monitoring data.

## Capabilities
- Multi-station CSV processing
- Missing and duplicate observation screening
- Timestamp gap detection
- Physical plausibility checks
- Robust anomaly screening
- Potential flatline investigation
- Station-level inspection prioritization
- CSV exports and interactive HTML report

## Requirements
Python 3.9+
Install dependencies:

    python -m pip install -r requirements.txt

## Run

    python checker.py "/path/to/ridgeline_data_pack"

## Outputs
- `flags.csv`
- `station_summary.csv`
- `report.html`
- `outputs/priority_analysis.csv`
- `outputs/issue_summary.csv`

## Design principles
Raw observations are preserved. Flags are explainable and reviewable. Screening scores are heuristic, not probabilities of failure.

See `DECISIONS.md` for methodology and limitations.
## Project Demonstration

Video: https://drive.google.com/file/d/1yvxmAa_XqsNNBUvSAzKud_9s75j9ftBR/view?usp=drive_link
Video: https://drive.google.com/file/d/1PQgmIuTwg9TDtLmZfiIs0RHt9l_mtLSO/view?usp=drive_link