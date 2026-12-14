# Datasheet: Medical Appointment No-Shows Dataset

## 1. Basic Info & Source
* **Dataset Name:** Medical Appointment No Shows (`KaggleV2-May-2016.csv`)
* **Where we got it:** Kaggle (`joniarroba/noshowappointments`, downloaded automatically via `KaggleHub`; data comes from public health clinics in Vitória, Brazil).
* **Time Period:** Appointments scheduled between April and June 2016 (mostly May 2016).
* **License & Usage Terms:** `CC BY-NC-SA 4.0` (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International); used strictly for non-commercial academic and educational analysis within the AIDE2107 course.
* **Why it fits our task:** It has over 110,000 rows, a clear binary target (`No-show`), sensitive demographic columns (`Age`, `Gender`, `Neighbourhood`), and real data quality issues that needed cleaning.

---

## 2. Dataset Size & Target Variable
* **Raw data:** `110,527` rows, `14` columns.
* **Curated data (after cleaning):** `110,521` rows, `10` columns.
* **Missing values & duplicates:** There were `0` `NaN` values and `0` exact duplicate rows in the raw CSV.
* **Target (`No-show`):**
  * `No` (patient attended): `88,208` rows (`79.81%`)
  * `Yes` (patient missed appointment): `22,319` rows (`20.19%`)

### What Each Column Means

| Column | Raw Type | What We Did With It | Description |
| :--- | :--- | :--- | :--- |
| `PatientId` | `float64` | **Dropped** | Patient ID number. Dropped for privacy and because IDs should not be features. |
| `AppointmentID` | `int64` | **Dropped** | Unique ID for each appointment. Checked uniqueness before dropping. |
| `Gender` | `object` | **Kept** | `F` (Female) or `M` (Male). |
| `ScheduledDay` | `object` | **Used & Dropped** | Timestamp when the patient booked the appointment. |
| `AppointmentDay` | `object` | **Used & Dropped** | Date of the actual appointment. |
| `lead_days` | `int64` | **Created (New)** | Days between `ScheduledDay` and `AppointmentDay`. |
| `Age` | `int64` | **Kept** | Patient's age (`0` to `115` after cleaning). |
| `Neighbourhood` | `object` | **Kept** | Clinic/patient district in Vitória (`81` different neighbourhoods). |
| `Scholarship` | `int64` | **Kept** | `1` if the patient receives *Bolsa Família* financial aid, `0` otherwise. |
| `Hipertension` | `int64` | **Kept** | `1` if the patient has hypertension, `0` otherwise. |
| `Diabetes` | `int64` | **Kept** | `1` if the patient has diabetes, `0` otherwise. |
| `Alcoholism` | `int64` | **Kept** | `1` if the patient has alcoholism, `0` otherwise. |
| `Handcap` | `int64` | **Kept** | Disability level (`0` to `4`). |
| `SMS_received` | `int64` | **Dropped** | Whether an SMS reminder was sent (`0` or `1`). Dropped to prevent data leakage. |
| `No-show` | `object` | **Target** | `Yes` = missed appointment, `No` = showed up. |

---

## 3. Data Cleaning & ETL Process
We followed an **ETL (Extract, Transform, Load)** approach rather than ELT. We downloaded the raw CSV via `KaggleHub` into `data/raw/`, loaded it into `pandas`, fixed date formats, engineered `lead_days`, removed invalid rows in `data/staging/`, and saved the clean final table to `data/curated/` before training any model.

### Row Removal Table

| Step | Rows Left | Rows Removed | Why We Removed Them |
| :--- | :---: | :---: | :--- |
| **Raw Data** | `110,527` | `0` | Starting dataset (`data/raw/`). |
| **Age Cleaning** | `110,526` | `1` | Found one row (`index 99832`) with `Age = -1`, which is impossible. |
| **`lead_days` Cleaning** | `110,521` | `5` | Found 5 rows where `AppointmentDay` was earlier than `ScheduledDay` (`lead_days < 0`). |

### Checks We Wrote in Code
We added three `assert` checks before saving the curated dataset:
1. `AppointmentID` has no duplicates (`110,527` unique IDs in raw data).
2. All `Age` values are between `0` and `120`, and `lead_days >= 0`.
3. `No-show` has no missing values and only contains `"Yes"` or `"No"`.

---

## 4. Known Limitations of the Data
* **Single city & short timeframe:** All records are from Vitória, Brazil in 2016, so results might look different in other cities or years.
* **Repeat patients:** Some patients booked more than one appointment. Since we removed `PatientId` and used a random stratified split, the same patient can appear in both the train and test sets.
* **Sensitive columns:** `Age`, `Gender`, and `Neighbourhood` are sensitive attributes, and `Neighbourhood` can indirectly reflect income or distance to the clinic.