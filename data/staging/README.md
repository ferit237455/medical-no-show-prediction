
# Staging Data

This directory stores the intermediate dataset generated during the ETL process.

## Why are the CSV files not included?

Staging files are intermediate processing outputs. They can be regenerated from the original dataset by running the notebook, so storing them in GitHub would create unnecessary duplication.

## How are the files generated?

When the notebook is executed, the ETL pipeline performs the required data processing steps and automatically saves the intermediate CSV files in this directory.

**No manual file creation or upload is required.**
