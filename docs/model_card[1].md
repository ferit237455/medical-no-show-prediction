# Model Card: Medical Appointment No-Show Predictor

## 1. Model details
- **Task:** Predict whether an appointment is missed (`No-show = Yes`) or attended (`No`).
- **Selected model for explanation:** `RandomForestClassifier`.
- **Pipeline:** `ColumnTransformer` + `OneHotEncoder(handle_unknown="ignore")` for `Gender` and `Neighbourhood`, followed by Random Forest.
- **Configuration in the currently committed notebook:** `n_estimators=300`, `max_depth=15`, `min_samples_leaf=5`, `class_weight="balanced_subsample"`, `random_state=42`.
- **Authors:** Perihan Mert and İsmail Ferit Çeküç.

## 2. Intended use
The model is an educational prototype that could help prioritize optional appointment reminders for further human review. It must not be used to deny care, cancel appointments, penalize patients, or make decisions about access to healthcare. Any real deployment would require clinical, legal, privacy, and fairness review.

## 3. Data and evaluation setup
- Curated data: 110,521 rows, 9 input features, 1 target.
- Train/test split: 88,416 / 22,105 (80/20), stratified by target, `random_state=42`.
- Target balance: approximately 79.81% `No`, 20.19% `Yes`.
- `PatientId`, `AppointmentID`, raw timestamps, and `SMS_received` were not used as model inputs.

## 4. Test-set results from the committed notebook
| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1 (Yes) |
|---|---:|---:|---:|---:|
| Baseline (most frequent) | 0.7981 | 0.0000 | 0.0000 | 0.0000 |
| Balanced Decision Tree | 0.5806 | 0.3009 | 0.8138 | 0.4393 |
| Random Forest | 0.5801 | 0.3033 | 0.8324 | 0.4446 |

Random Forest ROC-AUC reported in the notebook: 0.7259.

The baseline's high accuracy is misleading: it predicts the majority class for every appointment and detects no `Yes` cases. The Random Forest finds more missed appointments but produces many false positives. Its precision for `Yes` is about 0.30, so many flagged appointments are actually attended.

## 5. Explainability
### Global importance
Permutation importance using F1-score decrease (not causal effects) in the committed notebook:
| Feature | Mean F1 decrease |
|---|---:|
| `lead_days` | 0.134149 |
| `Age` | 0.018705 |
| `Neighbourhood` | 0.007417 |
| `Hipertension` | 0.002055 |
| `Diabetes` | 0.001806 |
| `Alcoholism` | 0.001216 |
| `Handcap` | 0.000630 |
| `Scholarship` | 0.000210 |
| `Gender` | -0.000092 |

### Three local examples
The notebook selects and explains three test-set cases with SHAP:
- True Positive, row 82811: actual `Yes`, predicted `Yes`, predicted no-show probability 55.28%.
- True Negative, row 62676: actual `No`, predicted `No`, predicted no-show probability 24.38%.
- False Negative, row 18764: actual `Yes`, predicted `No`, predicted no-show probability 31.34%.

SHAP and permutation importance describe how this fitted model uses patterns in the available features. They do not establish causation or explain unobserved circumstances.

## 6. Fairness and privacy findings
The notebook compares performance by Gender:
| Group | n | Accuracy | Precision (Yes) | Recall (Yes) | F1 (Yes) | Positive prediction rate | False positive rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| Female (F) | 14,273 | 0.5668 | 0.2991 | 0.8579 | 0.4435 | 0.5772 | 0.5065 |
| Male (M) | 7,832 | 0.6044 | 0.3120 | 0.7863 | 0.4468 | 0.5119 | 0.4419 |

The notebook's k-anonymity generalization obtains k=5 after grouping age into 10-year ranges and removing neighbourhood and gender. On the same test indices, the model comparison output was:
- Original: accuracy 0.5801, precision 0.3033, recall 0.8324, F1 0.4446.
- Generalized: accuracy 0.5843, precision 0.3010, recall 0.8013, F1 0.4376.

## 7. Limitations and cautions
- Results are moderate and dataset-specific; external validation is absent.
- Appointment-level random splitting may place repeat patients in both train and test sets.
- The dataset is from 2016 and one city.
- Precision is low, so false alarms are common.
- Group fairness is currently checked for Gender only; age and neighbourhood analyses should be expanded.
- Hyperparameter selection and repeated use of the same holdout set can make the reported test result optimistic. A fresh holdout or nested validation would be preferable for a final study.
- For cost-sensitive reminder workflows, future evaluation should complement F1 with threshold-independent and recall-weighted metrics (such as PR-AUC, F2-score, and precision@k), alongside patient-grouped splitting (`GroupKFold` / `GroupShuffleSplit` on `PatientId`).
- A model score should only support a voluntary reminder workflow with human oversight, not clinical or eligibility decisions.

## 8. Follow-up diagnostic and improvement experiments
An appendix at the end of `notebooks/medical_no_show_project.ipynb` investigates why test performance remains moderate without altering the core 9-feature model above:
- **Train vs. test check:** Train ROC-AUC `0.7653` vs. Test ROC-AUC `0.7258` (F1 `0.4659` vs. `0.4444`) shows that the main bottleneck is feature signal strength rather than severe overfitting.
- **`lead_days` ablation:** Using only `lead_days` yields `0.6987` Test ROC-AUC (`0.4335` F1); excluding `lead_days` drops Test ROC-AUC to `0.5790` (`0.3338` F1).
- **Feature and model experiments:** Adding leakage-free date/time features reaches `0.7325` Test ROC-AUC (`HistGradientBoosting`, F1 `0.4472`). Adding strictly past-only patient history (`36.1%` row coverage) reaches `0.7369` Test ROC-AUC (`0.4508`–`0.4509` F1), though it is excluded from the primary model due to `PatientId`/privacy considerations. Tuning the decision threshold via 5-fold OOF (`t = 0.520`) trades Recall (`0.8322 → 0.7629`) for higher Precision (`0.3032 → 0.3152`) and Accuracy (`0.5799 → 0.6174`) with minimal F1 gain (`0.4461`).
- **Takeaway:** On this 6-week dataset, leakage-free models plateau near `0.74` ROC-AUC and `0.45` F1; substantial improvements would require additional data sources (e.g., clinic specialty, transport/distance, or longer-term patient history).
