# Threat Map, Privacy, Security and KVKK Notes

## 1. Pipeline threat map
| Pipeline stage | Privacy risk | Security / integrity risk | Mitigation used or proposed |
|---|---|---|---|
| Data collection and raw storage | Raw records include patient identifiers, demographic details, neighbourhood, and health-related fields. | Unintended public redistribution or modification of the source CSV. | Download from the documented Kaggle source; keep raw data out of the public Git repository; verify row/column counts and source. Restrict local access. |
| Staging and curation | Quasi-identifiers (age, gender, neighbourhood) may allow linkage even after direct IDs are removed. | Invalid values or incorrect transformations can silently affect results. | Remove unnecessary IDs from curated features; validate IDs, age range, target, date parsing and lead_days; keep row-count lineage; evaluate k-anonymity/generalization. |
| Model training | Train/test data and model artifacts may reveal patterns about individuals; repeat patients may cross the split. | Leakage, overfitting, or untrusted code/dependencies can invalidate the model. | Use a preprocessing Pipeline fitted within training folds; exclude `SMS_received`; consider group-based split by patient in future; use trusted packages and record parameters. |
| Explainability | Single-row explanations may expose combinations of age, neighbourhood and health attributes. | Users may mistake SHAP values or feature importance for causal explanations. | Use row indices rather than direct identifiers; limit access to individual explanations; state that explanations are associations, not causes. |
| Reporting and use | Small subgroup tables or risk lists may expose sensitive information or stigmatize groups. | Automation based on weak predictions may unfairly affect access to care. | Report aggregate results; require human oversight; use predictions only to prioritize optional reminders; never deny or cancel care based on the model. |

## 2. Re-identification and k-anonymity
The notebook evaluates `Age`, `Gender`, and `Neighbourhood` as quasi-identifiers:
1. Exact age + gender + neighbourhood: minimum group size k = 1.
2. Age grouped into 10-year bands while retaining gender and neighbourhood: k remains 1.
3. Removing neighbourhood, while retaining age bands and gender: k = 2.
4. Removing gender as well, leaving age bands: k = 5.

The notebook compares model performance before and after the k=5 generalization. The resulting F1 decreases from approximately 0.4446 to 0.4376. k-anonymity reduces one form of linkage risk but is not a guarantee of anonymity and does not address all attacks or sensitive-attribute disclosure.

## 3. KVKK considerations
The raw dataset contains direct identifiers and data about health conditions. Health-related attributes may be special-category personal data under KVKK. Other attributes such as age, gender, and neighbourhood can also be personal data when they relate to an identifiable person or can be linked with other information.

The curated model table excludes `PatientId`, `AppointmentID`, exact booking and appointment timestamps, and `SMS_received`. However, the presence of quasi-identifiers means the curated table should not automatically be described as anonymous.

In the notebook's follow-up diagnostic appendix, we also evaluated strictly past-only patient attendance history features (prior appointment and no-show counts) computed across records sharing a `PatientId`. Although those features raised Test ROC-AUC modestly (to `0.7367–0.7369`), they require linking longitudinal records through a direct patient identifier during feature engineering. Consistent with the KVKK principle of **data minimization**, these `PatientId`-derived history features are kept strictly inside the diagnostic appendix and are excluded from the primary model.

The project is an academic exercise, not a legal compliance assessment. Public availability of the source does not itself establish a lawful basis for every downstream use. Data minimization, purpose limitation, access controls, retention rules, and appropriate safeguards remain necessary.
