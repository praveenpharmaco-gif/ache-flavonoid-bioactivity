# AChE Bioactivity Prediction — Flavonoids

Machine learning pipeline to predict flavonoid compound bioactivity against **AChE (Acetylcholinesterase)**.

## What this notebook does

1. Data cleaning (missing values, outlier removal, correlated feature removal)
2. Class balancing with **SMOTE**
3. Feature selection with **RFECV**
4. Trains and compares multiple classifiers:
   - Logistic Regression, Decision Tree, Random Forest, XGBoost, SVM, CatBoost, Gradient Boosting, Naive Bayes
5. Evaluation via ROC/AUC, accuracy, confusion matrices
6. Hyperparameter tuning (**Optuna**) and K-fold cross-validation
7. Screens an external compound database to identify top candidate hits

## How to run

### Option 1 — Google Colab (recommended, no setup)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveenpharmaco-gif/ache-flavonoid-bioactivity/blob/main/ache_flavmerk__2_.ipynb)


### Option 2 — Run locally

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
pip install -r requirements.txt
jupyter notebook
```

## Data files required

- `Bioactivity_prediction_dataachemerk.csv` — included in this repo
- `external_flavonoids_bioactivity_prediction_data.csv` — **too large for GitHub (475 MB)**. Download it from Google Drive here: [external_flavonoids_bioactivity_prediction_data.csv](https://drive.google.com/file/d/13t2zL0XcgT3SDr0CAMoxgmjslTdvXHAV/view?usp=sharing), then place it in the same folder as the notebook before running the external-screening section.

## Repository structure

```
├── ache_flavmerk__2_.ipynb
├── Bioactivity_prediction_dataachemerk.csv
├── external_flavonoids_bioactivity_prediction_data.csv
├── requirements.txt
└── README.md
```
