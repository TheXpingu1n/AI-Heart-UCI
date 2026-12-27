# AI-Heart-UCI

An exploratory machine learning notebook for predicting the presence of heart disease using the UCI Heart Disease dataset format.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TheXpingu1n/AI-Heart-UCI/blob/main/Untitled0.ipynb)

## Overview

The notebook combines data preprocessing, statistical feature analysis, visualization, and several classification models to compare approaches for heart-disease prediction.

The project covers:

- Removing duplicate records
- Validating discrete feature values and dropping missing values
- Capping continuous outliers with the IQR method
- Filling missing continuous values with column means
- Converting numeric values stored as strings
- Exploring feature-target relationships with correlation, point-biserial, chi-square, and Spearman analysis
- Training and evaluating logistic regression, ID3-like decision tree, SVM, and KNN models

## Dataset

The notebook expects a file named `heart.csv` in the notebook's working directory:

```python
df = pd.read_csv("heart.csv")
```

The repository does **not** currently include `heart.csv`, so the notebook will need the dataset supplied before it can run. The dataset should use the expected feature columns, including `age`, `sex`, `cp`, `trestbps`, `chol`, `fbs`, `restecg`, `thalach`, `exang`, `oldpeak`, `slope`, `ca`, `thal`, and `target`.

Place the CSV next to `Untitled0.ipynb`, or upload it to the Colab working directory.

## Notebook Workflow

1. Preprocess and clean the dataset.
2. Generate a correlation heatmap.
3. Analyze continuous, nominal, and ordinal features.
4. Select eight influential features:
   `ca`, `cp`, `oldpeak`, `thal`, `exang`, `thalach`, `slope`, and `sex`.
5. Split the data into training and test sets.
6. Train and evaluate:
   - Logistic regression
   - Decision tree with the entropy criterion
   - SVM with linear, RBF, polynomial, and sigmoid kernels
   - KNN with cross-validation over `k` values

## Run with Google Colab

1. Open the notebook with the **Open in Colab** badge above.
2. Upload `heart.csv` to the Colab session.
3. Ensure the CSV is in the notebook's current working directory.
4. Run the cells from top to bottom.

## Run Locally

Use Python 3 and Jupyter:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn
jupyter notebook Untitled0.ipynb
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Copy `heart.csv` into the repository directory before running the notebook.

## Models

| Model | Main configuration |
| --- | --- |
| Logistic regression | `liblinear` solver, `C=10.0` |
| Decision tree | Entropy criterion, random state 42 |
| SVM | Linear, RBF, polynomial, and sigmoid kernels |
| KNN | Five-fold cross-validation used to select `k` |

Model accuracy depends on the dataset variant and split. Add a fixed train/test split and document a repeated evaluation run for reproducible benchmark results.

## Project Structure

```text
AI-Heart-UCI/
├── Untitled0.ipynb
└── README.md
```

## Disclaimer

This project is for learning and experimentation and is not a medical diagnostic tool.
