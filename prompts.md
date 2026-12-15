# AI Use Log

This log is a draft based on the documented project workflow. Both team members should review it and replace or expand entries so it accurately records the prompts actually used, the outputs received, human edits, and the checks performed. Do not claim a prompt or validation step that did not occur.

## Entry 1 — Dataset and task planning
- **Purpose:** Understand the Medical Appointment No Shows dataset, select a binary classification target, and plan an end-to-end pipeline.
- **Prompt summary:** Asked for help understanding the dataset and planning a course-project pipeline.
- **AI assistance:** Suggested using `No-show` as the target, checking class imbalance and data quality, and organizing work into raw, staging, and curated datasets.
- **Human work / changes:** The team selected the dataset and checked the columns, row counts, and target distribution in the notebook.
- **Validation:** Verified the loaded CSV structure and target counts with pandas and reviewed the Kaggle source.

## Entry 2 — Data preparation
- **Purpose:** Parse dates, investigate invalid ages and negative appointment lead times, and create a curated model table.
- **Prompt summary:** Asked for step-by-step help preparing the data and explaining each code operation.
- **AI assistance:** Suggested datetime parsing, age validation, deriving `lead_days`, reviewing negative values, and excluding identifiers and `SMS_received` from model features.
- **Human work / changes:** The team inspected one negative-age record and five negative-lead-time records, removed them from the appropriate downstream tables, and saved staging and curated outputs.
- **Validation:** Checked row counts, missing values, duplicate appointment IDs, age bounds, target labels, and lead_days bounds.

## Entry 3 — Model training and evaluation
- **Purpose:** Train a baseline and compare scikit-learn classifiers.
- **Prompt summary:** Asked for explanations and guided implementation of train-test split, DummyClassifier, Decision Tree, Random Forest, class weighting, and evaluation metrics.
- **AI assistance:** Explained stratified splitting, Accuracy, Precision, Recall, F1, class imbalance, cross-validation, and Grid Search.
- **Human work / changes:** The team ran the experiments in the notebook and selected Random Forest for further explanation because it achieved the highest Yes-class Recall/F1 among the models in the committed notebook.
- **Validation:** Reviewed classification reports, confusion matrix, ROC-AUC, and comparison tables in the notebook.

## Entry 4 — Explainability, fairness, and privacy
- **Purpose:** Interpret model behaviour and investigate group differences and re-identification risk.
- **Prompt summary:** Asked for explanations of permutation importance, SHAP, fairness metrics, k-anonymity, and privacy/security risks.
- **AI assistance:** Explained how to interpret global and local explanations, compare Gender groups, and document privacy limitations.
- **Human work / changes:** The team implemented the analyses in the notebook and should record any further changes made after reviewing AI suggestions.
- **Validation:** Compared the Markdown documentation with the committed notebook's outputs.

## Entry 5 — Repository documentation review
- **Purpose:** Check the README and project documentation for missing files and factual inconsistencies.
- **Prompt summary:** Asked for a GitHub repository audit, documentation structure, and consistency checks against the notebook.
- **AI assistance:** Identified root-level documentation files despite README describing a `docs/` folder, the absence of `prompts.md`, and several model-result / workflow statements that required alignment with the committed notebook.
- **Human work / changes:** Documentation was reorganized and revised. Both authors should review and approve the final wording.
- **Validation:** Compared claims with notebook source and saved outputs; remaining caveats are listed in the project audit response.
