# BrainMetrics — Cognitive Profile

A psychometric quiz that runs in the browser and ends with a report: a composite
score plus a breakdown across the measured dimensions.

## Features

- Question flow with progress tracking
- Scoring and per-dimension breakdown
- Result report that can be printed or saved as PDF
- Indonesian interface

## Running it

No build step and no backend — scoring happens in JavaScript.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Notes

This is a demonstration of the interface and the scoring flow, not a validated
psychometric instrument. Do not present the score as a clinical or HR assessment.
