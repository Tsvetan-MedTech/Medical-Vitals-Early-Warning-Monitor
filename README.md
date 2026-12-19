# Medical-Vitals-Early-Warning-Monitor
Python-based automated software tool for EU MDR Rule 11 medical device classification and risk assessment (ISO 14971).

# Medical Vitals & Early Warning Monitor

A Python clinical monitoring utility designed to evaluate patient vital signs (Heart Rate and SpO2), handle invalid inputs safely, and maintain a persistent JSON history log.

import json

def evaluate_vitals(patient_name, heart_rate, spo2):
    try:
        hr = int(heart_rate)
        oxygen = float(spo2)
    except ValueError:
        return {"error": f"Invalid numeric input for patient {patient_name}."}

    if hr < 50 or hr > 110 or oxygen < 94.0:
        alert_status = "CRITICAL - Immediate clinical review required"
    elif hr > 95 or oxygen < 96.0:
        alert_status = "WARNING - Elevated parameters, monitor closely"
    else:
        alert_status = "NORMAL - Vital signs within stable range"

    return {
        "patient": patient_name,
        "heart_rate_bpm": hr,
        "spo2_percent": oxygen,
        "status": alert_status
    }

def save_to_history(new_record, filename="vitals_history.json"):
    try:
        with open(filename, "r", encoding="utf-8") as file:
            history = json.load(file)
    except FileNotFoundError:
        history = []

    history.append(new_record)

    with open(filename, "w", encoding="utf-8") as file:
        json.dump(history, file, ensure_ascii=False, indent=4)

if __name__ == "__main__":
    test_cases = [
        evaluate_vitals("Ivan Petrov", 72, 98.5),
        evaluate_vitals("Maria Ivanova", 118, 97.0),
        evaluate_vitals("Georgi Georgiev", "invalid", 98.0)
    ]

    for record in test_cases:
        print(record)
        if "error" not in record:
            save_to_history(record)


## Key Features
- **Input Validation & Exception Handling:** Uses `try/except` blocks (`ValueError`) to prevent system crashes on malformed clinical data, aligning with software safety principles (IEC 62304 / ISO 14971).
- **Clinical Risk Thresholds:** Automatically flags `CRITICAL`, `WARNING`, or `NORMAL` patient states based on physiological thresholds.
- **Persistent JSON History:** Uses `json.load()` and `json.dump()` with `FileNotFoundError` handling to append new patient evaluations to `vitals_history.json` without overwriting past records.

## How to Run
Run the script directly in your terminal:
`python vitals_monitor.py`

## Author
**Tsvetan Dudulov** — MedTech & Medical Devices Specialist | Python Developer
