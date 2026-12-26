# Predictive Maintenance | Industrial Machine Learning

## Project Overview

This project aims to predict machine failure using industrial operating parameters and machine learning techniques.

The objective is to demonstrate how predictive analytics can support industrial maintenance planning, equipment monitoring and operational decision-making.

## Dataset

The AI4I 2020 Predictive Maintenance Dataset contains 10,000 synthetic records representing industrial operating conditions.

| Machine Status | Records | Percentage |
|---|---:|---:|
| Normal Operation | 9,661 | 96.61% |
| Machine Failure | 339 | 3.39% |

The dataset presents a significant class imbalance, making Precision, Recall and F1-Score particularly important for model evaluation.

Dataset license: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Input Features

| Feature | Description |
|---|---|
| Type | Product quality category |
| Air Temperature | Ambient temperature (K) |
| Process Temperature | Process temperature (K) |
| Rotational Speed | Rotational speed (RPM) |
| Torque | Torque (Nm) |
| Tool Wear | Tool wear duration (minutes) |
| Temperature Difference | Engineered temperature difference feature |

Identifier columns and failure-specific indicators were excluded to prevent irrelevant identifiers and target leakage from affecting model training.

## Methodology

- Exploratory Data Analysis (EDA)
- Data Quality Assessment
- Class Imbalance Analysis
- Correlation Analysis
- Feature Engineering
- One-Hot Encoding
- Feature Scaling
- ColumnTransformer
- Automated Machine Learning Pipelines
- Classification Model Comparison
- Model Evaluation and Serialization

## Feature Engineering

A new feature was created by calculating the difference between process temperature and air temperature.

Two feature sets were evaluated:

- X1: Six original input features.
- X2: Original features plus Temperature Difference.

Nine classification algorithms were evaluated for each feature set, resulting in 18 trained models.

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Gradient Boosting
- Extra Trees
- AdaBoost
- Naive Bayes
- XGBoost

## Model Performance

Gradient Boosting with the expanded feature set was selected based on its F1-Score and balance between Precision and Recall.

### Feature Engineering Comparison

| Metric | Original Features | Expanded Features |
|---|---:|---:|
| Accuracy | 98.55% | 98.95% |
| Precision | 88.24% | 89.83% |
| Recall | 66.18% | 77.94% |
| F1-Score | 0.7563 | 0.8346 |
| ROC-AUC | 0.9697 | 0.9732 |

### Confusion Matrix

| Actual / Predicted | Normal | Failure |
|---|---:|---:|
| Normal | 1926 | 6 |
| Failure | 15 | 53 |

The selected model correctly identified 53 out of 68 machine failures in the holdout dataset while generating six false alarms.

## Automated Preprocessing Pipeline

The Scikit-learn Pipeline combines:

- StandardScaler for numerical features
- OneHotEncoder for categorical features
- ColumnTransformer for column-specific preprocessing
- Gradient Boosting for classification

The trained pipeline is saved as a single PKL file.

Temperature Difference is calculated before passing the input data to the pipeline.

## Potential Industrial Applications

- Predictive maintenance
- Equipment condition monitoring
- Industrial failure detection
- Maintenance planning
- Manufacturing analytics
- Industry 4.0 applications
- Operational decision support

## Streamlit Integration

This project is the fifth module of the ongoing Applied AI & Data Science Studio portfolio.

An interactive machine failure prediction simulator is planned as part of the centralized Streamlit application.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib

## Environment

- Python 3.13
- Scikit-learn 1.6.1
- XGBoost 3.4.1

## Limitations

The dataset is synthetic and does not represent measurements collected from an actual production facility.

The holdout dataset was used for model comparison and selection. Independent validation using real industrial data is required before production deployment.

The model predicts machine failure status rather than the remaining useful life or exact time of a future failure.

## Dataset Source

[AI4I 2020 Predictive Maintenance Dataset – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i)

## Author

Murat Çetin
