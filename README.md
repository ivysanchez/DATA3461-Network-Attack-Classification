
# Network Attack Classification

**DATA 3461 — Machine Learning Final Project**

**Authors:** Ivy Sanchez and Faizah Khan

## Project Overview

This project explores whether supervised machine learning can distinguish normal network traffic from malicious traffic using the UNSW-NB15 dataset. We compare a majority-class Dummy Classifier, Logistic Regression, Random Forest, and XGBoost.

The task is binary classification:

- **0:** Normal network traffic
- **1:** Malicious network traffic

## Dataset

Download the [UNSW-NB15 dataset on Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15/data).

Extract the archive and locate these two files:

- `UNSW_NB15_training-set.csv`
- `UNSW_NB15_testing-set.csv`

The testing set csv file is not included in this repository, as the file is too large. To access that file it must be downloaded form kaggle. The other files in the archive are not required.

## How to Run

### Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/) and upload `Network_Attack_Classification.ipynb` using **File > Upload notebook**.
2. Open the Files sidebar and upload both CSV files to `/content` (not a subfolder).
3. If an import fails, install the missing dependencies using `pip` in a notebook cell.
4. Select **Runtime > Run all**.

A CPU runtime is sufficient; training may take several minutes.

### Local Jupyter

Clone this repository or download its ZIP from GitHub. Open a terminal in the extracted repository folder and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Place both CSV files in the repository root, alongside the notebook. Open the notebook and run all cells in order.

The notebook uses random seed `42`. Exact results may vary with package versions and runtime environment; the saved Colab package versions were not recorded.

## Methodology

1. Inspect missing values, extreme values, duplicates, and class distribution.
2. Remove conflicting-label predictor patterns and repeated predictor rows.
3. Split the filtered development data into stratified 80% training and 20% validation sets.
4. Fit preprocessing on training data using imputation, one-hot encoding, and MinMax scaling.
5. Compare original, correlation-selected, and engineered features using validation F1.
6. Test two additional XGBoost settings, retain the best validation configuration, and refit on combined development data.
7. Evaluate on the separate filtered test partition, examine permutation importance and errors, and demonstrate predictions on ten observations.

## Results

### Validation Performance

Validation F1 scores for the malicious class:

| Model | Original | Selected | Engineered |
| :--- | ---: | ---: | ---: |
| Logistic Regression | 84.15% | 64.51% | 83.93% |
| Random Forest | 94.91% | 79.13% | 94.95% |
| XGBoost | **95.71%** | 80.74% | 95.56% |

XGBoost with original features was selected. Neither additional tuning configuration improved its validation F1.

### Final Test Performance

| Final Test Metric | Reported Result |
| :--- | ---: |
| Accuracy | 84.90% |
| Attack Precision | 97.09% |
| Attack Recall | 70.94% |
| Attack F1 | 81.98% |
| ROC AUC | 97.19% |

These are the saved notebook's reported results on 99,607 filtered test records, not the full official benchmark. Filtering excludes development-overlapping patterns, conflicting labels, and repeated test patterns.

## Limitations and Future Work

Duplicate filtering disproportionately removes malicious records and may remove meaningful repeated attack behavior. The model has lower recall on the test partition than its strong validation performance might suggest, particularly for Fuzzers and Analysis attacks.

Future work could explore:

- Class weighting
- Alternative duplicate handling
- Validation-based threshold selection
- Evaluation using fresh independent data

## Repository Files

| File | Description |
| :--- | :--- |
| `Network_Attack_Classification.ipynb` | Complete workflow, saved outputs, interpretations, and demonstration. |
| `requirements.txt` | Python dependencies for local execution. |
| `data/README.md` | Dataset download and placement instructions. |
