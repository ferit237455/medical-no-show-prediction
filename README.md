# Predicting Medical Appointment No-Shows

**Course:** AIDE2107 – Introduction to AI, Data Engineering and Ethics  
**Institution:** Istanbul University, 2026–2027 Fall  
**Students:** Perihan Mert (`5003240007`) and İsmail Ferit Çeküç (`5003240006`)

## Project overview

This project builds an end-to-end machine-learning pipeline to predict whether a medical appointment will be missed. The target is `No-show`: `Yes` means the patient did not attend and `No` means the patient attended.

We use the **Medical Appointment No Shows** dataset from [Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments). It contains 110,527 appointment records from Vitória, Espírito Santo, Brazil. The `Neighbourhood` field describes where the appointment takes place. The records are historical (2016), so the model should not be assumed to generalize to current clinics, other cities, or other time periods.

The project is an academic prototype. Its predictions must not be used to deny care, cancel appointments, or penalize patients. At most, a risk score could support optional reminders under human oversight.

## Repository structure

```text
medical-no-show-prediction/
├── README.md
├── prompts.md
├── AIDE2107 Term Project Report (1).pdf
├── data/
│   ├── raw/
│   │   └── README.md
│   ├── staging/
│   │   └── README.md
│   └── curated/
│       └── README.md
├── notebooks/
│   └── medical_no_show_project.ipynb
└── docs/
    ├── datasheet.md
    ├── model_card.md
    └── threat_map.md
```

The CSV files are generated locally when the notebook runs and are excluded from Git by `.gitignore`. The three data-folder README files explain how each dataset layer is populated.

## Data pipeline

### Task 1 — Extract
The notebook downloads the public Kaggle dataset using KaggleHub, saves the original CSV under `data/raw/`, loads it with pandas, and profiles the row count, columns, data types, missing values, and duplicates.

### Task 2 — Prepare
The pipeline is closer to **ETL (Extract, Transform, Load)**: data are extracted, parsed, cleaned, and transformed in Python before the staging and curated CSV outputs are written.

- Raw data: 110,527 rows and 14 columns.
- One record with `Age = -1` is removed during age cleaning.
- The date fields are parsed and used to derive `lead_days`, the calendar-day difference between appointment date and booking date.
- Five records with negative `lead_days` are excluded from the curated modeling table.
- Curated data: 110,521 rows and 10 columns (nine input features and the `No-show` target).
- `PatientId` and `AppointmentID` are not model features. `SMS_received` is excluded because its availability at the intended prediction time is uncertain and may cause temporal leakage.

Validation checks cover duplicate appointment IDs, age bounds, missing target values, allowed target labels, and non-negative `lead_days`. See [docs/datasheet.md](docs/datasheet.md).

## Model and evaluation

The committed notebook performs an 80/20 stratified train-test split and compares a most-frequent baseline with a balanced Decision Tree and a Random Forest. The table below reports the committed notebook's test-set results for the `Yes` class.

| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1-score (Yes) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline (most frequent) | 0.7981 | 0.0000 | 0.0000 | 0.0000 | — |
| Balanced Decision Tree | 0.5806 | 0.3009 | 0.8138 | 0.4393 | — |
| Random Forest (300 trees) | 0.5801 | 0.3033 | 0.8324 | 0.4446 | 0.7259 |

The baseline's accuracy is misleading: it predicts the majority class (`No`) for every appointment and catches no missed appointments. The Random Forest detects a larger share of actual no-shows, but its precision is low and it generates many false positives. The project therefore reports several metrics rather than treating accuracy as the sole measure.

The committed notebook uses the 300-tree Random Forest for the explainability, fairness, and privacy analyses. It does **not** currently contain the separate GridSearchCV / 5-fold hyperparameter-tuning experiment discussed during earlier development; update the repository notebook before describing those experiments as part of the committed project.

## Explainability, fairness, and privacy

- **Global explanation:** Permutation importance measured by decrease in F1-score. `lead_days` has the largest measured importance (0.1341), followed by `Age` (0.0187) and `Neighbourhood` (0.0074).
- **Local explanations:** SHAP is used to examine three test-set examples: one true positive, one true negative, and one false negative.
- **Fairness:** Performance is compared across the two Gender groups.
- **Re-identification:** The notebook evaluates k-anonymity using `Age`, `Gender`, and `Neighbourhood`; after generalizing age and removing neighbourhood and gender, the minimum group size reaches k=5. The Random Forest F1-score changes from 0.4446 to 0.4376 in this comparison.

Feature importance and SHAP values describe model behaviour; they do not prove causal relationships. k-anonymity reduces one kind of linkage risk but does not prove that the data are anonymous or legally compliant. See [docs/model_card.md](docs/model_card.md) and [docs/threat_map.md](docs/threat_map.md).

## How to run

1. Clone this repository.
2. Open `notebooks/medical_no_show_project.ipynb` in Google Colab.
3. Run the notebook from top to bottom.
4. The notebook installs KaggleHub, downloads the dataset, and creates the `raw`, `staging`, and `curated` CSV outputs locally.

No manual CSV upload is required. The Kaggle source page remains the reference for dataset attribution and license terms.

## Documentation and AI use

- [Datasheet](docs/datasheet.md)
- [Model Card](docs/model_card.md)
- [Threat Map, Privacy and KVKK Notes](docs/threat_map.md)
- [AI Use Log](prompts.md)

The AI Use Log contains selected substantive prompts and a summary of the assistance used during development. It is not a verbatim transcript of every interaction, and both authors should review it for accuracy before submission.
