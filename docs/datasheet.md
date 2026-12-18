# Datasheet: Medical Appointment No-Shows

## 1. Dataset overview
- **Dataset:** Medical Appointment No Shows
- **File:** `KaggleV2-May-2016.csv`
- **Source:** [Kaggle — joniarroba/noshowappointments](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
- **Location represented:** Public-clinic appointment records from Vitória, Espírito Santo, Brazil.
- **Period:** The records are from 2016 (the dataset is commonly referred to as the May 2016 extract; scheduling and appointment dates extend across April–June 2016).
- **Rows and columns:** 110,527 rows and 14 columns.
- **Task:** Binary classification.
- **Target:** `No-show` (`Yes` = did not attend; `No` = attended).
- **License:** The Kaggle dataset page is the authoritative source for current license terms. The project has cited CC BY-NC-SA 4.0; verify the license directly on the source page before redistribution.

## 2. Intended context and limitations
This dataset is used for an academic exercise on predicting missed appointments. It represents one Brazilian city and a limited historical period, so results should not be assumed to generalize to other locations, clinics, or years. The data are observational and do not establish causes of missed appointments.

## 3. Target distribution
| Target | Count | Share |
|---|---:|---:|
| `No` (attended) | 88,208 | 79.81% |
| `Yes` (missed) | 22,319 | 20.19% |

The target is imbalanced; accuracy alone is not sufficient for evaluation.

## 4. Fields and treatment
| Field | Meaning / treatment |
|---|---|
| `PatientId` | Patient identifier; retained in raw/staging for data handling, excluded from model features and curated table. |
| `AppointmentID` | Appointment identifier; uniqueness checked, excluded from model features and curated table. |
| `Gender` | Categorical attribute; retained as a model feature and used for fairness analysis. |
| `ScheduledDay` | Booking timestamp; parsed as UTC datetime and used to derive `lead_days`, then excluded from curated features. |
| `AppointmentDay` | Appointment date; parsed as UTC datetime and used to derive `lead_days`, then excluded from curated features. |
| `Age` | Age in years; invalid negative record removed; retained as feature. |
| `Neighbourhood` | Where the appointment takes place; retained as a feature and treated as a quasi-identifier. |
| `Scholarship` | Bolsa Família scholarship indicator; retained as feature. |
| `Hipertension`, `Diabetes`, `Alcoholism`, `Handcap` | Health-related indicators/categories; retained as features. Interpret `Handcap` as a dataset code, not a percentage. |
| `SMS_received` | SMS indicator; excluded because its availability at the intended prediction time is uncertain and could introduce temporal leakage. |
| `lead_days` | Derived integer: appointment date minus booking date, in calendar days; retained as feature. |
| `No-show` | Binary target; retained as target, not as an input feature. |

## 5. Data preparation record
| Stage | Rows | Removed at stage | Explanation |
|---|---:|---:|---|
| Raw | 110,527 | 0 | Original downloaded CSV. |
| After date parsing | 110,527 | 0 | Both date columns parsed successfully; no invalid dates. |
| After age cleaning | 110,526 | 1 | One row had `Age = -1`. |
| Curated | 110,521 | 5 | Five rows had negative `lead_days` (appointment date earlier than booking date). |

The five date-inconsistent rows were excluded from the curated modeling table; the staging data was retained as an intermediate dataset. The curated table has 10 columns: nine input features and one target.

## 6. Validation checks
The notebook checks:
- No duplicate `AppointmentID` values.
- All retained ages are within 0–120.
- No missing target values and target labels limited to `Yes` and `No`.
- No negative `lead_days` values in the curated table.

## 7. Privacy and ethical considerations
The raw data contains direct identifiers and health-related information. Removing identifiers from the model table does not, by itself, make the data anonymous. Combinations such as age, gender, and neighbourhood can act as quasi-identifiers. The project therefore performs a k-anonymity check and tests generalization, but k-anonymity is not a guarantee of legal compliance or protection against every linkage attack.

The dataset includes health attributes that may constitute sensitive personal data. Public availability of a dataset does not remove the need for purpose limitation, data minimization, access controls, and careful handling.

## 8. Known limitations
- One city and a short historical period (roughly a 6-week appointment window in April–June 2016).
- Because of this short observation window, only **36.1%** of curated records (`39,925 / 110,521`) have at least one strictly prior completed appointment before their booking date, limiting the usefulness of longitudinal patient-history features.
- Repeat patients may appear in both train and test sets because the split is appointment-level and `PatientId` is not used for group splitting. This can make test performance optimistic.
- The prediction-time definition should be explicit. `SMS_received` is excluded, but `lead_days` uses the appointment date and booking date.
- Neighbourhood and health attributes may encode socioeconomic or access-related differences.
- The available columns lack external and clinical context (such as clinic specialty, transportation distance, weather, or work/school schedules), creating a practical information ceiling for leakage-free prediction.
