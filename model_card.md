# Model Card: Medical Appointment No-Show Predictor

## 1. Model Overview
* **Model:** `RandomForestClassifier` (`n_estimators=300`, `class_weight="balanced_subsample"`, `random_state=42`)
* **Preprocessing:** `ColumnTransformer` with `OneHotEncoder(handle_unknown="ignore")` for `Gender` and `Neighbourhood`, leaving numeric features as they are.
* **Baselines Compared:**
  * `DummyClassifier(strategy="most_frequent")`
  * `DecisionTreeClassifier(max_depth=6, class_weight="balanced", random_state=42)`
* **Authors:** Perihan Mert (`5003240007`) & İsmail Ferit Çeküç (`5003240006`)

---

## 2. Intended Use & Out-of-Scope Use
* **What it is for:** Helping clinic staff decide which patients should receive an extra reminder call or SMS, or which time slots might be safely offered to a waitlist.
* **What it is NOT for:** This model must **never** be used to refuse treatment, charge extra fees, or cancel a patient's appointment automatically. Its precision is low (`0.303`), so many flagged patients will still show up.

---

## 3. Data & Train-Test Split
* We used our curated dataset (`110,521` rows, `9` input features, `1` binary target).
* We split the data **80% train (`88,416` rows) / 20% test (`22,105` rows)** with `stratify=y` before fitting any encoders or models so no test information leaked into training.
* Because `No-show = Yes` is only `20.2%` of the data, we used balanced class weights in our tree models.

---

## 4. Test Set Performance ($n = 22,105$)

| Model | Accuracy | Precision (`Yes`) | Recall (`Yes`) | F1-Score (`Yes`) | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (Most Frequent)** | `0.798` | `0.000` | `0.000` | `0.000` | `0.500` |
| **Decision Tree (`depth=6`)** | `0.581` | `0.301` | `0.814` | `0.439` | — |
| **Random Forest (`300 trees`)** | `0.580` | `0.303` | **`0.832`** | **`0.445`** | **`0.726`** |

### Random Forest Confusion Matrix

| | Predicted: Attends (`No`) | Predicted: No-Show (`Yes`) |
| :--- | :---: | :---: |
| **Actual: Attends (`No`)** | `9,109` (TN) | `8,533` (FP) |
| **Actual: No-Show (`Yes`)** | `748` (FN) | `3,715` (TP) |

* **Why we prefer Random Forest over the baseline:** The baseline gets `79.8%` accuracy simply by predicting `"No"` for everyone, which catches `0` no-shows. Our Random Forest catches `3,715` out of `4,463` real no-shows (`83.2%` Recall). Although it creates `8,533` false alarms, making a reminder phone call costs very little compared to wasting a doctor's appointment slot.

---

## 5. Model Explanations (XAI)
### Which Features Matter Most? (Permutation Importance)
We shuffled each feature on the test set and measured how much the F1-score dropped:
1. **`lead_days`:** `0.134` F1 drop (by far the most important feature — ~7× bigger than `Age`)
2. **`Age`:** `0.019` F1 drop
3. **`Neighbourhood`:** `0.007` F1 drop
4. **`Hipertension` / `Diabetes`:** `0.002` each
5. **`Alcoholism` / `Handcap`:** `0.001` each
6. **`Scholarship` / `Gender`:** `~0.000`

### Three Individual Predictions (SHAP)
Starting from a base probability of `0.50`, we inspected three test patients:
1. **True Positive (`#82811` — Female, 53, Bonfim, `lead_days=18`):** Predicted `Yes` (`55.3%` risk). Waiting 18 days pushed her risk above the threshold, and she indeed missed the visit.
2. **True Negative (`#62676` — Female, 34, Jardim Camburi, `lead_days=0`):** Predicted `No` (`24.4%` risk). Same-day booking strongly lowered the predicted risk, and she attended.
3. **False Negative (`#18764` — Male, 8, Cruzamento, `lead_days=0`):** Predicted `No` (`31.3%` risk), but actually missed the appointment (`Yes`). Because it was a same-day booking, the model expected the child to attend. The features in our table cannot show external reasons like sudden sickness or a parent's work emergency.

*Note: SHAP and permutation importance show what patterns the model learned, not real-world causes.*

---

## 6. Fairness & Privacy Check
### Performance Across `Gender`

| Group | Patients | Accuracy | Recall (`Yes`) | Flagged Rate | False Positive Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Female (`F`)** | `14,273` | `0.567` | `0.858` | `0.577` | `0.507` |
| **Male (`M`)** | `7,832` | `0.604` | `0.786` | `0.512` | `0.442` |

* Female patients are flagged more often than male patients (`6.5` percentage point gap in false positive rate and `7.2` point gap in recall). Both groups have high false positive rates because we used balanced class weights.

### Effect of $k$-Anonymity ($k = 5$)
When we grouped `Age` into 10-year ranges and removed `Neighbourhood` and `Gender` to reach $k = 5$:
* **Original (`k = 1`):** Accuracy `0.580`, Precision `0.303`, Recall `0.832`, F1 `0.445`
* **Anonymized (`k = 5`):** Accuracy `0.584`, Precision `0.301`, Recall `0.801`, F1 `0.438`
* We lost very little F1 (`-0.007`) while making re-identification much harder.

---

## 7. Main Limitations
* Moderate `ROC-AUC` (`0.726`): good enough for prioritizing reminders, not for strict decisions.
* `SMS_received` had to be dropped to prevent leakage, so we could not measure whether SMS reminders actually helped.
* We only checked fairness across `Gender` so far; `Age` groups and `Neighbourhood` should also be checked.