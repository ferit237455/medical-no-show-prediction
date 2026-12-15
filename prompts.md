# AI Use Log

This document records selected interactions with AI tools during the development of the Medical Appointment No-Shows project. The original user prompts are preserved in Turkish. The AI assistance and student actions are summarized in English. AI response descriptions are summaries, not verbatim transcripts.

## 1. Initial Dataset Inspection and Notebook Organization

**Original Prompt (Turkish)**

bunları hep ayrı ayrı kod hücrelerinde çalıştırdım ama böyle çok kötü göründü bir de bu veri seti zaten temizlenmiş proje için sıkıntı olur mu değerler şöyle:

satır sayısı: 110527

sütun sayısı: 14

eksik değer: 0

tekrarlanan satır: 0

-----------------------------

**AI Assistance**

ChatGPT explained that having no missing values or duplicate rows does not necessarily mean that a dataset is fully clean. It recommended checking data validity, especially impossible age values and inconsistencies between booking and appointment dates. It also explained how to organize notebook cells into meaningful sections instead of leaving separate exploratory cells without structure.

The assistant guided the data-preparation process, including date parsing, age validation, deriving `lead_days`, and separating raw, staging, and curated data.

**Student Actions**

The team inspected the original dataset using pandas and confirmed its initial dimensions (110,527 rows and 14 columns), missing-value count (0), and exact duplicate count (0). Further inspection identified one record with `Age = -1` and five records with negative `lead_days`. These records were handled during the preparation process.

**Validation**

The checks and resulting row counts were verified against the executed notebook. The final curated dataset contains 110,521 rows and 10 columns.

## 2. Comparing Machine Learning Algorithms

**Original Prompt (Turkish)**

farklı bir algoritma kullanmayı düşünsek random forest ya da diğerlerinden hangisi bizim veri setimizde en iyi sonuç verecekse

**AI Assistance**

ChatGPT explained the differences between candidate classification algorithms and discussed why accuracy alone would be misleading for this imbalanced dataset. It recommended comparing a simple majority-class baseline with class-weighted tree-based models and examining Precision, Recall, and F1-score for the positive `Yes` class.

The assistant also provided implementation guidance and explanations for model parameters, stratified train-test splitting, and evaluation metrics.

**Student Actions**

The team implemented and evaluated a DummyClassifier baseline, a balanced Decision Tree, and a Random Forest in the notebook. The Random Forest was configured with 300 trees, a maximum depth of 15, a minimum leaf size of 5, and `balanced_subsample` class weighting. The team selected it for the subsequent explainability, fairness, and privacy analyses based on the executed comparison.

**Validation**

The committed notebook reports the following test-set results:

| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1-score (Yes) |
|---|---:|---:|---:|---:|
| Baseline | 0.7981 | 0.0000 | 0.0000 | 0.0000 |
| Decision Tree | 0.5806 | 0.3009 | 0.8138 | 0.4393 |
| Random Forest | 0.5801 | 0.3033 | 0.8324 | 0.4446 |

These results were taken from the executed notebook rather than estimated from AI suggestions.

## 3. Notebook Cleanup and Cross-Validation

**Original Prompt (Turkish)**

tamam yapalım bir de bir sürü şey denedik artık o kod hücrelerini sileyim mi işimiz kalmadı değil mi notebbokun düzgün durmasını istiyorum bir de bu cros validation falan ne oluyor tam 5 fold

**AI Assistance**

ChatGPT explained how to distinguish useful experimental work from unnecessary exploratory cells and how to organize a notebook into a readable, reproducible sequence. It also explained cross-validation and the meaning of 5-fold validation: the training data is divided into five parts, and the model is evaluated across five training-validation iterations.

The assistant clarified that cross-validation is different from the final test-set evaluation and explained why the final test set should remain separate.

**Student Actions**

The team organized the notebook around the project's five main tasks and retained the cells needed to reproduce the reported results. The notebook was reviewed and executed as a complete workflow.

**Validation and Scope**

Cross-validation and GridSearchCV were discussed during development. GridSearchCV hyperparameter tuning is not part of the committed notebook and is not reported as a completed experiment (a 5-fold out-of-fold threshold-tuning check was later added separately in the notebook Appendix).

## 4. GitHub Repository and Documentation Review

**Original Prompt (Turkish)**

github repomun adresi burada bazı eksiklikler var ana readme dosyasındaki gibi docs klasörü yok onu onulşturup içine atar mısın .md dosyaları bir bilgi tutarsızlığı var mı ve eksikler neler mesela prompst.md de yok sanırım bana raporlar mısın

**AI Assistance**

ChatGPT reviewed the repository structure and compared its documentation with the project notebook and report. It identified missing or misplaced documentation and proposed organizing the project documentation under a `docs/` directory.

The assistant helped prepare the following documentation:
- `docs/datasheet.md` — dataset source, structure, fields, preparation steps, and limitations.
- `docs/model_card.md` — model configuration, evaluation results, intended use, and limitations.
- `docs/threat_map.md` — privacy, security, re-identification, and KVKK considerations.
- `README.md` — project overview, repository structure, workflow, and results.
- `prompts.md` — documentation of selected AI interactions and their role in the project.

It also checked documentation claims against the committed notebook, including model metrics, fairness results, SHAP examples, and k-anonymity findings. It distinguished experiments discussed during development from experiments actually present in the committed notebook.

**Student Actions**

The student provided the repository link and requested a review of its structure and consistency. The documentation structure and proposed contents were reviewed as part of the project documentation process. The team remains responsible for checking that the final documentation accurately represents its work and decisions.

**Validation**

Documentation claims were compared with the committed notebook outputs and project report. In particular, model metrics and privacy findings were checked against executed results. GridSearchCV hyperparameter tuning was not described as a completed experiment because it is absent from the committed notebook.

---

## Overall AI Use Statement

AI tools were used as supporting tools throughout the project. Their assistance included explaining concepts, providing implementation guidance, helping with debugging, discussing algorithm choices, explaining evaluation methods, and reviewing project documentation.

The students conducted the project experiments in Google Colab, reviewed the outputs, made the final project decisions, and are responsible for the correctness of the submitted work. AI-generated suggestions were not treated as experimental results without verification against the project implementation.

The prompts included above are selected substantive examples, not a complete transcript of every AI interaction.

In addition to ChatGPT (shown in the examples above), Gemini was also used as a secondary review tool for repository consistency checks and final documentation verification.
