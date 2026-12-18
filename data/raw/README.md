# Raw Data

This directory is reserved for the original dataset used in the project.

## Why is the dataset not included in this repository?

The raw records include patient identifiers and health-related attributes. To avoid unnecessary redistribution and additional privacy or re-identification risks, the CSV file is not committed to the public GitHub repository.

This decision is separate from the dataset's license terms. The Kaggle dataset page is the authoritative source for the current license notice. Project materials cite **CC BY-NC-SA 4.0**; verify the license directly on the source page before reusing or redistributing the dataset.

## How is the data obtained?

The dataset is downloaded automatically from Kaggle using KaggleHub when the notebook is executed.

**Dataset source:** [Medical Appointment No Shows — Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments)

The notebook then saves the original CSV file in this directory:

`data/raw/KaggleV2-May-2016.csv`

**You do not need to download or upload the dataset manually.** Simply run the notebook, and this directory will be populated automatically.
