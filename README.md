
# Network Attack Classification

**DATA 3461 — Machine Learning Final Project**  
University of Texas at Arlington

**Authors:** Ivy Sanchez and Faizah Khan

## Project Overview

This project explores whether supervised machine learning can distinguish normal network traffic from malicious traffic using the UNSW-NB15 dataset.

We compare four classification models:

- Dummy Classifier (majority-class baseline)
- Logistic Regression
- Random Forest
- XGBoost

The task is binary classification:

- **0:** Normal network traffic
- **1:** Malicious network traffic

The project examines the effectiveness of different machine learning algorithms, feature selection, feature engineering, and hyperparameter tuning for network intrusion detection.

## Research Question

How effectively can supervised machine learning models distinguish malicious network traffic from normal traffic, and how do feature selection, feature engineering, and hyperparameter tuning affect classification performance?

The primary evaluation metric is the F1-score for the malicious class, which balances precision and recall.


## Dataset

This project uses the UNSW-NB15 dataset, which contains normal network traffic and various types of malicious network activity.

**Dataset Source:** [UNSW-NB15 Dataset on Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15/data)

The following two files are required to run this project:

- `UNSW_NB15_training-set.csv` — Included in this repository.
- `UNSW_NB15_testing-set.csv` — Must be downloaded separately from Kaggle.

### Dataset Availability

The training dataset is included in this repository. However, the testing dataset is not included due to GitHub file size limitations.

To access the testing dataset, download and extract the UNSW-NB15 archive from Kaggle and locate `UNSW_NB15_testing-set.csv`.

The other files in the archive are not required for this project.


## Technologies Used

- **Python** — Programming language
- **Pandas** — Data manipulation and preprocessing
- **NumPy** — Numerical computations
- **Scikit-learn** — Machine learning, preprocessing, and model evaluation
- **XGBoost** — Gradient boosting classification
- **Matplotlib** — Data visualization
- **Jupyter Notebook** — Interactive development environment
- **Google Colab** — Cloud-based notebook execution
- **Git and GitHub** — Version control and project documentation

## How to Run

### Google Colab (Recommended)

1. Download `Network_Attack_Classification.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook using **File > Upload notebook**.
4. Download and extract the UNSW-NB15 dataset from Kaggle.
5. Open the Files sidebar in Google Colab.
6. Upload both required CSV files directly to `/content`, not a subfolder.
7. If an import fails, install the missing dependencies using `pip` in a notebook cell.
8. Select **Runtime > Run all** to execute the notebook.

A CPU runtime is sufficient. Training and evaluation may take several minutes.

### Local Jupyter Notebook

Clone this repository or download its ZIP file from GitHub.

Open a terminal in the repository folder and install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Place both CSV files in the repository root, alongside `Network_Attack_Classification.ipynb`.

Open the notebook and run all cells in order.

### Reproducibility

The notebook uses a random seed of `42` to improve reproducibility. Exact results may vary depending on package versions and runtime environments. The package versions used during the original Google Colab execution were not recorded.

## Methodology

### 1. Exploratory Data Analysis

- Inspect the dataset structure and variable types.
- Examine missing values and extreme values.
- Identify duplicate records and conflicting labels.
- Analyze the distribution of normal and malicious network traffic.

### 2. Data Cleaning

- Remove predictor patterns associated with conflicting labels.
- Remove repeated predictor rows.
- Filter overlapping predictor patterns between the development and test partitions.

### 3. Data Splitting

The filtered development dataset is divided into:

- **80% Training Set**
- **20% Validation Set**

Stratified splitting is used to preserve class proportions.

A separate filtered test partition is retained for final model evaluation.

### 4. Data Preprocessing

The preprocessing workflow includes:

- Missing value imputation
- One-hot encoding of categorical variables
- MinMax scaling of numerical variables

Preprocessing is fitted on the training data to reduce the risk of data leakage.

### 5. Model Development

The following classification models are evaluated:

- Dummy Classifier
- Logistic Regression
- Random Forest
- XGBoost

The Dummy Classifier serves as a majority-class baseline for comparison.

### 6. Feature Selection and Engineering

Three feature configurations are compared:

- **Original Features:** Original predictor variables.
- **Selected Features:** Features retained through correlation-based feature selection.
- **Engineered Features:** Feature configuration incorporating engineered variables.

Model performance is compared using the validation F1-score for the malicious class.

### 7. Hyperparameter Tuning

Two additional XGBoost hyperparameter configurations are evaluated.

The configuration with the highest validation F1-score is selected and refitted using the combined development data.

### 8. Final Model Evaluation

The selected model is evaluated on the separate filtered test partition using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC AUC
- Permutation feature importance
- Error analysis

The notebook also demonstrates model predictions on ten observations.

## Results

### Validation Performance

The following table presents the validation F1-scores for the malicious class across the three feature configurations.

| Model | Original Features | Selected Features | Engineered Features |
| :--- | ---: | ---: | ---: |
| Logistic Regression | 84.15% | 64.51% | 83.93% |
| Random Forest | 94.91% | 79.13% | 94.95% |
| XGBoost | **95.71%** | 80.74% | 95.56% |

XGBoost with the original features achieved the highest validation F1-score of **95.71%** and was selected as the final model.

Neither of the two additional hyperparameter configurations improved its validation F1-score.

### Final Test Performance

| Evaluation Metric | Reported Result |
| :--- | ---: |
| Accuracy | 84.90% |
| Attack Precision | 97.09% |
| Attack Recall | 70.94% |
| Attack F1-score | 81.98% |
| ROC AUC | 97.19% |

These results are the saved notebook's reported performance on **99,607 filtered test records**, rather than the full official benchmark.

The filtering process excludes development-overlapping predictor patterns, conflicting labels, and repeated test patterns.

Therefore, these results should not be directly compared with published results that use the complete, unfiltered UNSW-NB15 benchmark.

## Key Findings

- XGBoost achieved the highest validation F1-score of 95.71% using the original features.
- Correlation-based feature selection reduced validation performance across all three evaluated machine learning models.
- Feature engineering slightly improved Random Forest performance but did not outperform the original XGBoost configuration.
- Additional XGBoost hyperparameter tuning did not improve validation performance.
- The final model achieved an attack precision of 97.09%, indicating that most observations classified as malicious were correctly identified.
- The final attack recall of 70.94% indicates that approximately 29.06% of malicious test records were not detected.
- The difference between validation and test performance highlights challenges in model generalization.
- A high ROC AUC does not necessarily guarantee high attack recall at the selected classification threshold.

Overall, XGBoost demonstrated the strongest validation performance among the evaluated models. However, the lower test recall highlights the importance of evaluating intrusion detection systems beyond accuracy alone.

## Visualizations

The following visualizations are intended to summarize model performance, classification errors, and feature importance.

<!--
Uncomment each visualization after uploading its corresponding
PNG file to the images folder.

### Model Performance Comparison

![Model Performance Comparison](images/model_comparison.png)

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### ROC Curve

![ROC Curve](images/roc_curve.png)

### Permutation Feature Importance

![Permutation Feature Importance](images/feature_importance.png)

### Attack Detection by Category

![Attack Detection by Category](images/attack_detection.png)
-->

Additional visualizations, saved outputs, and interpretations are available in `Network_Attack_Classification.ipynb`.

## Limitations

Although the selected model demonstrated strong validation performance, several limitations should be considered:

- Duplicate filtering disproportionately removes malicious records and may remove meaningful repeated attack behavior.
- The filtered test partition differs from the complete official UNSW-NB15 benchmark.
- The model demonstrated lower recall on the test partition than its validation performance might suggest.
- Certain attack categories, particularly Fuzzers and Analysis, were more difficult to detect.
- The binary classification approach distinguishes normal and malicious traffic but does not predict individual attack categories.
- Results from a single dataset may not generalize to other network environments or emerging attack patterns.
- The original Google Colab package versions were not recorded, which may affect exact reproducibility.

## Future Work

Potential improvements and extensions include:

- Exploring class weighting to improve malicious traffic detection.
- Investigating alternative duplicate-handling strategies.
- Optimizing classification thresholds using validation data.
- Exploring additional feature engineering techniques.
- Conducting more extensive hyperparameter optimization.
- Extending the project to multiclass attack classification.
- Evaluating model generalization using fresh, independent network traffic datasets.
- Investigating additional model explainability techniques.


## Repository Structure

```text
DATA3461-Network-Attack-Classification/
│
├── .gitignore
├── Network_Attack_Classification.ipynb
├── README.md
├── UNSW_NB15_training-set.csv
└── requirements.txt
```

### Repository Files

| File | Description |
| :--- | :--- |
| `Network_Attack_Classification.ipynb` | Complete machine learning workflow, including exploratory data analysis, data preprocessing, feature selection, feature engineering, model development, hyperparameter tuning, evaluation, visualizations, and prediction demonstrations. |
| `UNSW_NB15_training-set.csv` | Training dataset used for model development, training, and validation. |
| `requirements.txt` | Python dependencies required for local execution. |
| `README.md` | Project documentation, methodology, results, limitations, and execution instructions. |
| `.gitignore` | Specifies files that Git should ignore. |

**Note:** `UNSW_NB15_testing-set.csv` is not included in the repository due to its file size. It must be downloaded from [Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15/data) before running the notebook.


## Conclusion

This project demonstrates the application of supervised machine learning to network intrusion detection using the UNSW-NB15 dataset.

Among the evaluated models, XGBoost with the original features achieved the highest validation F1-score of 95.71%. The final model achieved a test accuracy of 84.90%, an attack F1-score of 81.98%, and a ROC AUC of 97.19%.

Although the model demonstrated strong precision and discrimination performance, its lower test recall highlights the challenges of detecting malicious network traffic and generalizing to unseen observations.

These findings emphasize the importance of careful data preprocessing, feature evaluation, model selection, and independent testing when developing machine learning solutions for cybersecurity applications.

## Acknowledgments

- UNSW Canberra Cyber for developing the UNSW-NB15 dataset.
- Kaggle for providing access to the dataset.

