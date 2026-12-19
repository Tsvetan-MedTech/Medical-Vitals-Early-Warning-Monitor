# Medical-Vitals-Early-Warning-Monitor
Python-based automated software tool for EU MDR Rule 11 medical device classification and risk assessment (ISO 14971).

# Medical Vitals & Early Warning Monitor

A Python clinical monitoring utility designed to evaluate patient vital signs (Heart Rate and SpO2), handle invalid inputs safely, and maintain a persistent JSON history log.


## Key Features
- **Input Validation & Exception Handling:** Uses `try/except` blocks (`ValueError`) to prevent system crashes on malformed clinical data, aligning with software safety principles (IEC 62304 / ISO 14971).
- **Clinical Risk Thresholds:** Automatically flags `CRITICAL`, `WARNING`, or `NORMAL` patient states based on physiological thresholds.
- **Persistent JSON History:** Uses `json.load()` and `json.dump()` with `FileNotFoundError` handling to append new patient evaluations to `vitals_history.json` without overwriting past records.

## How to Run
Run the script directly in your terminal:
`python vitals_monitor.py`

## Author
**Tsvetan Dudulov** — MedTech & Medical Devices Specialist | Python Developer
