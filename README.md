# Rainfall Prediction with Machine Learning

## Project Overview

This project explores whether it will rain the following day using historical Australian weather observations. It treats `RainTomorrow` (Yes/No) as a binary classification target and compares several machine-learning approaches.

## Notebook

Open `Rainfall_Prediction_with_ML.ipynb` to review the complete workflow, including exploratory data analysis, preprocessing, feature selection, model training, and evaluation.

## Techniques and Models

The notebook explores:
- Exploratory data analysis and visualisation
- Missing-value handling using `IterativeImputer` (MICE-style imputation)
- Categorical encoding and class-imbalance handling
- Feature selection using Chi-Square and Random Forest
- Logistic Regression
- Decision Tree
- Multi-Layer Perceptron (Neural Network)
- Random Forest
- LightGBM
- CatBoost
- XGBoost
- Hyperparameter tuning with `GridSearchCV`

## Dataset

The notebook expects a file named `weatherAUS.csv` in the same working directory as the notebook.

The dataset is not included in this repository/package. Obtain the Australian weather dataset from its original provider or an authorised distribution source, review its licence/terms, and place `weatherAUS.csv` beside the notebook before running it.

## Setup

Use Python 3.9 or later. From this project directory, install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Then open `Rainfall_Prediction_with_ML.ipynb` and run the notebook cells.

## Important Note on Evaluation

This repository preserves the supplied notebook. Before treating its reported scores as a reliable estimate of real-world performance, review the data-splitting and preprocessing order. Resampling, imputation, encoding, feature selection, and other learned preprocessing steps should be fitted using training data only (ideally through a scikit-learn pipeline) and then applied to the held-out test data. This helps prevent data leakage and overly optimistic evaluation.

## Tools & Packages

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, CatBoost, LightGBM, and MLxtend.

## Author

**Deewakar Mandal**

- GitHub: https://github.com/DeewakarMandal213
- LinkedIn: https://linkedin.com/in/deewakar-mandal-03b844285/
