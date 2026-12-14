# Threat Map, Privacy & KVKK Notes

## 1. Pipeline Threat Map

| Pipeline Step | Privacy Risk | Security Risk | What We Did Against It |
| :--- | :--- | :--- | :--- |
| **1. Read Raw Data (`data/raw/`)** | The raw CSV contains personal IDs (`PatientId`, `AppointmentID`), age, gender, district, and medical conditions (`Hipertension`, `Diabetes`, `Alcoholism`, `Handcap`). | Someone could accidentally push sensitive raw data to a public repo, or the raw file could be modified by mistake. | Downloaded via `KaggleHub` into `data/raw/`, kept `data/raw/` unchanged as a read-only copy, and verified row/column counts right after loading. |
| **2. Clean & Prepare (`data/staging/` $\rightarrow$ `data/curated/`)** | Even without IDs, combining `Age` + `Gender` + `Neighbourhood` uniquely identifies `1,699` patients ($k = 1$). | Bad rows (like `Age = -1` or negative `lead_days`) could silently break model training if not caught. | Removed `PatientId` and `AppointmentID`, wrote `assert` checks for valid ranges, and tested $k$-anonymity generalization up to $k = 5$. |
| **3. Train Model (`notebooks/medical_no_show_project.ipynb`)** | Because `PatientId` was removed before splitting, the same patient can appear in both train and test sets, leaking personal visit habits. | Including `SMS_received` would cause target leakage and give unrealistically high scores. | Dropped `SMS_received` before training, used a stratified `80/20` split before encoding, and set `random_state=42`. |
| **4. Explain Model (XAI)** | Single-row SHAP plots show exact attributes (age, neighbourhood, chronic conditions) of real rows in the test set. | Clinic staff might misread SHAP scores as proof that a certain age or neighbourhood *causes* no-shows. | Reported only anonymous row numbers, focused on global feature importance (`lead_days`), and noted in `model_card.md` that explanations are correlations, not causes. |
| **5. Deployment & Use** | A list of "high no-show risk" patients could expose sensitive assumptions if shared outside scheduling staff. Also, women are flagged at a higher false positive rate (`50.7%` vs. `44.2%`). | If exposed as an open API, attackers could query the model repeatedly to guess training data patterns, or model accuracy could drift over time. | Restricted the intended use strictly to sending reminder calls/SMS (never denying care) and audited gender disparities. |

---

## 2. Re-Identification Risk ($k$-Anonymity)
We checked how easily a person could be re-identified using the quasi-identifiers **`Age`**, **`Gender`**, and **`Neighbourhood`**:

1. **`Age` + `Gender` + `Neighbourhood` $\rightarrow$ $k = 1$:** `1,699` rows had a completely unique combination of these three columns.
2. **`Age` grouped into 10-year bins + `Gender` + `Neighbourhood` $\rightarrow$ $k = 1$:** Still left unique combinations in smaller neighbourhoods.
3. **Removed `Neighbourhood` (kept 10-year `Age` bins + `Gender`) $\rightarrow$ $k = 2$:** Every group now had at least 2 people.
4. **Removed `Gender` (kept only 10-year `Age` bins) $\rightarrow$ $k = 5$:** Reached $k = 5$ while Random Forest F1-score only changed from `0.445` to `0.438`.

---

## 3. KVKK (Turkish Personal Data Protection Law) Check
* **Does our dataset contain personal data?**  
  **Yes.** Under KVKK, `PatientId`, `AppointmentID`, `Age`, `Gender`, and `Neighbourhood` are personal data, and health conditions (`Hipertension`, `Diabetes`, `Alcoholism`, `Handcap`) are **special categories of personal data (özel nitelikli kişisel veriler)**.
* **Which columns did we remove because the task does not need them?**
  * `PatientId` and `AppointmentID`: Removed because we only want to predict whether an appointment will be missed, not track individual people.
  * `ScheduledDay` and `AppointmentDay`: Replaced with `lead_days` so we do not keep exact booking timestamps.
  * `SMS_received`: Removed because it happens after booking (data leakage) and is not needed at prediction time.
  * As shown in our $k$-anonymity test, `Neighbourhood` and `Gender` can also be removed if stricter data minimization is required.