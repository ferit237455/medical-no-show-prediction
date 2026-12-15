# AI Use Log

The prompts below are selected substantive examples from the project workflow. They are quoted in their original Turkish wording. This file is not a verbatim transcript of every interaction.

## Selected Prompts

### 1. Initial Dataset Inspection

> bunları hep ayrı ayrı kod hücrelerinde çalıştırdım ama böyle çok kötü göründü bir de bu veri seti zaten temizlenmiş proje için sıkıntı olur mu değerler şöyle:
> satır sayısı: 110527
> sütun sayısı: 14
> eksik değer: 0
> tekrarlanan satır: 0
> -----------------------------

### 2. Algorithm Selection

> farklı bir algoritma kullanmayı düşünsek random forest ya da diğerlerinden hangisi bizim veri setimizde en iyi sonuç verecekse

### 3. Notebook Organization and Cross-Validation

> tamam yapalım bir de bir sürü şey denedik artık o kod hücrelerini sileyim mi işimiz kalmadı değil mi notebbokun düzgün durmasını istiyorum bir de bu cros validation falan ne oluyor tam 5 fold

### 4. GitHub Repository and Documentation Review

> github repomun adresi burada bazı eksiklikler var ana readme dosyasındaki gibi docs klasörü yok onu onulşturup içine atar mısın .md dosyaları bir bilgi tutarsızlığı var mı ve eksikler neler mesela prompst.md de yok sanırım bana raporlar mısın

## AI Assistance

ChatGPT and Gemini were used as supporting tools during project development. Their assistance included explaining data inspection and preparation, providing step-by-step implementation guidance, discussing model alternatives and evaluation metrics, explaining cross-validation, helping debug code, and reviewing project documentation. AI suggestions were reviewed, adapted, and tested by the team in the project notebook.

## Student Work

The team ran the data preparation, model training, explainability, fairness, and k-anonymity analyses in Google Colab. The team reviewed notebook outputs, made the final modelling and reporting decisions, and checked the reported results against the executed notebook.

## Validation and Scope

Cross-validation, 5-fold validation, and GridSearchCV were discussed during development, but the currently committed notebook does not contain a completed cross-validation or GridSearchCV experiment. No results from those procedures are reported as project results.

The numerical results documented in the README, model card, and report should be checked against the outputs of the committed notebook. The prompts shown above are selected examples, not a complete transcript of every AI interaction.
