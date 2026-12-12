
# Curated Data

This directory stores the final cleaned and prepared dataset used for machine learning tasks.

## Why are the CSV files not included?

The curated dataset is derived from the original patient appointment data. Although some identifiers and unnecessary columns are removed during processing, the resulting data may still contain information that could contribute to re-identification.

To avoid unnecessary redistribution of patient-related data, the generated CSV files are not included in this public repository.

## How are the files generated?

The notebook automatically creates the curated dataset after completing the ETL and data-cleaning steps.

The resulting files are saved in this directory and used by subsequent machine learning tasks.

**Run the notebook to generate the curated dataset. No manual upload is needed.**
