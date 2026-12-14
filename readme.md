# Predicting Medical Appointment No-Shows

**Course:** AIDE2107 – Introduction to AI, Data Engineering and Ethics (Istanbul University, 2026–2027 Fall)  
**Students:**  
* Perihan Mert (`5003240007`)  
* İsmail Ferit Çeküç (`5003240006`)  

---

## What is this project about?
In this project, we built a simple end-to-end machine learning pipeline to predict whether a patient will miss their medical appointment (`No-show = Yes`) or show up (`No-show = No`). We used the **Medical Appointment No Shows** dataset from Kaggle (`110,527` appointments from public clinics in Vitória, Brazil, May 2016).

Missed appointments leave empty slots in clinics and delay treatment for other patients. Since sending an SMS or making a reminder call is cheap, our goal was to catch as many potential no-shows as possible (high **Recall** on the `Yes` class, which is 20.2% of the data), even if it means getting some false alarms.

---

## Repository Folders
```text
├── README.md
├── prompts.md
├── data/
│   ├── raw/                  # Original dataset (KaggleV2-May-2016.csv)
│   ├── staging/              # Cleaned intermediate table
│   └── curated/              # Final dataset used for training (110,521 rows, 10 columns)
├── notebooks/
│   └── medical_no_show_project.ipynb
└── docs/
    ├── datasheet.md          # Dataset details and cleaning log
    ├── model_card.md         # Model results, XAI, and limitations
    └── threat_map.md         # Privacy, security, KVKK, and k-anonymity notes
```

---

## What We Did (Pipeline Steps)
1. **Extract (`data/raw/`):** Automatically downloaded the dataset via `KaggleHub`, loaded the raw CSV file with `pandas`, and checked row counts, data types, missing values, and duplicates.
2. **Transform & Load (`data/staging/` $\rightarrow$ `data/curated/`):**
   * We used an **ETL** workflow: cleaned and transformed the data in Python before saving the final table.
   * Dropped `PatientId` and `AppointmentID` (personal identifiers) and removed `SMS_received` to avoid target leakage (we do not know if an SMS will be sent at the moment an appointment is booked).
   * Created `lead_days` by subtracting `ScheduledDay` from `AppointmentDay`.
   * Removed `1` row where `Age = -1` and `5` rows where `lead_days < 0`. This left us with `110,521` rows and `10` columns.
   * Added `assert` checks in code to verify unique IDs, valid ages (`0–120`), and no missing target values.
3. **Model Training:**
   * Did an **80/20 stratified train-test split** before encoding any features.
   * Trained a `DummyClassifier` (most frequent class) as our baseline, then compared it with a `DecisionTreeClassifier` (`max_depth=6`) and a `RandomForestClassifier` (`n_estimators=300`) using balanced class weights.
4. **Explanations (XAI):**
   * Checked global feature importance using **Permutation Importance** (measured by F1 drop) and looked at three individual test predictions using **SHAP**.
5. **Fairness, Privacy & Security:**
   * Checked model performance across `Gender` groups.
   * Measured re-identification risk using **$k$-anonymity** (`Age`, `Gender`, `Neighbourhood`), raised $k$ from `1` to `5`, and tested how much it affected model performance.
   * Filled out the pipeline threat map and checked KVKK rules.

---

## Summary of Test Results ($n = 22,105$)

| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1-Score (Yes) | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (Most Frequent)** | 0.798 | 0.000 | 0.000 | 0.000 | 0.500 |
| **Decision Tree (`depth=6`)** | 0.581 | 0.301 | 0.814 | 0.439 | — |
| **Random Forest (`300 trees`)** | 0.580 | 0.303 | **0.832** | **0.445** | **0.726** |

* `lead_days` turned out to be by far the most important feature (`0.134` drop in F1 when shuffled, about 7× more important than `Age`).
* After generalizing data for **$k$-anonymity ($k = 5$)**, Random Forest F1 only dropped slightly from `0.445` to `0.438`.

---

## How to Run Our Code
1. Clone this repository.
2. Open `notebooks/medical_no_show_project.ipynb` in Google Colab.
3. Run all cells from top to bottom.

The notebook automatically downloads the dataset from Kaggle using `KaggleHub` and generates the `raw`, `staging`, and `curated` data files in the appropriate directories.

No manual CSV upload is required.