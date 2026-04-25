# Heart Failure Prediction

This repository contains the notebook `heart-faliure-prediction.ipynb` for exploratory analysis, preprocessing, and binary classification of heart disease using the Heart Failure Prediction dataset.

## Context
Cardiovascular diseases (CVDs) are the number 1 cause of death globally, taking an estimated 17.9 million lives each year, which accounts for 31% of all deaths worldwide. Four out of 5CVD deaths are due to heart attacks and strokes, and one-third of these deaths occur prematurely in people under 70 years of age. Heart failure is a common event caused by CVDs and this dataset contains 11 features that can be used to predict a possible heart disease.

People with cardiovascular disease or who are at high cardiovascular risk (due to the presence of one or more risk factors such as hypertension, diabetes, hyperlipidaemia or already established disease) need early detection and management wherein a machine learning model can be of great help.

##  Dataset 

Kaggle - https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction





## Models Included

- `LogisticRegression`
- `LogisticRegressionCV` (L1, L2)
- `KNeighborsClassifier`
- `SVC`
- `DecisionTreeClassifier`
- `RandomForestClassifier`
- `GradientBoostingClassifier`
- `AdaBoostClassifier`

  
## Modeling and evaluation:
   - Logistic Regression
   - Logistic Regression (L1 / L2 regularized with CV)
   - KNN (including K sweep and elbow/F1 visualization)
   - SVM (baseline + GridSearchCV tuning)
   - Decision Tree
   - Random Forest (baseline + GridSearchCV tuning)
   - Gradient Boosting (GridSearchCV tuning)
   - AdaBoost (GridSearchCV tuning)


## Model Accuracies

The following metrics are taken from the notebook's saved outputs:

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 0.8841 | 0.9030 |
| Logistic Regression (L1, CV) | 0.8949 | 0.9124 |
| Logistic Regression (L2, CV) | 0.8986 | 0.9157 |
| KNN (k=1) | 0.8261 | 0.8509 |
| KNN (k=9) | 0.8768 | 0.8994 |
| SVM (default) | 0.8623 | 0.8848 |
| SVM (tuned: C=100, linear) | 0.8768 | 0.8970 |
| Decision Tree | 0.8116 | 0.8385 |
| Random Forest (default) | 0.8768 | 0.8994 |
| Random Forest (tuned) | 0.8913 | 0.9123 |
| Gradient Boosting (tuned) | 0.9058 | 0.9240 |
| AdaBoost (tuned) | 0.9022 | 0.9208 |





