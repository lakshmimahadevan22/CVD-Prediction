# Cardiovascular Disease Prediction using Ensemble Learning

## Project Overview

Cardiovascular disease (CVD) remains one of the leading causes of mortality worldwide. Early detection and preventive intervention are crucial to reducing its impact. This project applies supervised machine learning and ensemble learning techniques to predict the presence of cardiovascular disease using patient demographic, clinical, and lifestyle data.

The project implements a full end-to-end machine learning pipeline, starting from data exploration and preprocessing to advanced ensemble modeling, calibration analysis, and multi-layer stacking. The focus is not only on predictive performance but also on robustness, generalization, and interpretability.

---

## Dataset 

The dataset contains patient-level health information grouped into three categories:

### Feature Categories

* Objective Features: Age, Height, Weight, Gender
* Examination Features: Systolic Blood Pressure, Diastolic Blood Pressure, Cholesterol, Glucose
* Subjective Features: Smoking, Alcohol Intake, Physical Activity

### Target Variable

* cardio: Binary label indicating the presence of cardiovascular disease

  * `0`: No CVD
  * `1`: CVD present

---

## Project Workflow

### 1. Data Loading and Inspection

* Read dataset using `pandas`
* Identified number of samples and features
* Analyzed class distribution (CVD vs Non-CVD)
* Verified data types and feature uniqueness

### 2. Data Preprocessing

#### Duplicate and Missing Data Handling

* Checked for duplicate records and removed them
* Verified absence of missing values
* Discussed imputation strategies (mean/median/mode) for general applicability

#### Outlier Detection and Treatment

* Used the Interquartile Range (IQR) method on numerical features
* Identified potential outliers across age, height, weight, and blood pressure
* Applied outlier capping instead of removal to preserve data
* Observed that the dataset was already relatively clean

---

### 3. Feature Transformation

#### Scaling Numerical Features

* Applied Standardization (Z-score scaling) to continuous variables
* Ensured fair contribution of features for distance-based and linear models

#### Encoding Categorical Features

* Ordinal Encoding for ordered features (cholesterol, glucose)
* One-Hot Encoding for nominal features (gender, smoking, alcohol, activity)

All preprocessing steps were implemented using a `ColumnTransformer` to prevent data leakage.

---

### 4. Class Balance Analysis

* Visualized class distribution using bar plots
* Confirmed that the dataset is nearly balanced

#### Sampling Techniques Demonstrated

* Oversampling (SMOTE): Generated synthetic minority samples
* Undersampling (RandomUnderSampler): Reduced majority class size

---

### 5. Exploratory Data Analysis (EDA)

#### Distribution Analysis

* Histograms for numerical features
* Bar plots for categorical features
* Feature distributions stratified by CVD presence

#### Bivariate Analysis

* Scatter and density plots of Systolic vs Diastolic Blood Pressure
* Cholesterol level distribution by disease class

#### Correlation Analysis

* Pearson correlation heatmap
* Identified strong correlation between systolic and diastolic BP
* Moderate correlation between age, cholesterol, and CVD

---

### 6. Train–Test Split

* Performed an 80/20 stratified split
* Ensured identical class distribution in train and test sets
* Preprocessing fitted on training data only

---

### 7. Cross-Validation Strategy

Stratified K-Fold (5 folds) was performed due to balanced classes and classification nature of the problem.

---

### 8. Feature Selection using Boruta

* Applied Boruta feature selection with Random Forest as the base estimator
* Identified Age and Systolic Blood Pressure as the most important predictors
* Low-importance features were removed to reduce noise and overfitting

---

### 9. Model Development and Optimization

The following classification models were trained using selected features:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)
5. K-Nearest Neighbors (KNN)

#### Hyperparameter Optimization

* Used GridSearchCV with Stratified K-Fold
* Optimization metric: ROC-AUC

#### Evaluation Metrics

* Confusion Matrix
* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

---

### 10. Probability Calibration Analysis

* Generated calibration (reliability) curves for all models
* Computed Brier Scores to quantify calibration quality

#### Key Findings

* Logistic Regression showed strong calibration
* Random Forest achieved the lowest Brier score
* Decision Tree exhibited overconfidence
* KNN showed weaker probability reliability

---

### 11. Multi-Layer Stacking Ensemble

A three-layer stacking architecture was implemented:

#### Layer 1: Base Models (4)

* Logistic Regression
* Random Forest
* Gradient Boosting
* KNN

Out-of-fold predictions were generated using Stratified K-Fold CV.

#### Layer 2: Meta-Learners (3)

* Logistic Regression
* Random Forest
* Gradient Boosting

These models learned from Layer 1 predictions.

#### Layer 3: Final Meta-Learners (2) + Voting

* Logistic Regression
* Gradient Boosting
* Final predictions combined using Soft Voting

---

### 12. Final Evaluation

* Evaluated stacked model on held-out test set
* Metrics reported:
  * Accuracy
  * Precision
  * Recall
  * F1-score

#### Observations

* Final Logistic Regression achieved the highest recall
* Gradient Boosting improved precision
* Soft voting balanced both objectives
* Stacking improved generalization over individual models

---

## Key Takeaways

* Ensemble learning significantly improves robustness in healthcare prediction tasks
* Feature selection simplifies models without sacrificing performance
* Calibration is critical when probabilistic outputs are used in decision-making

---

This project was completed as part of an assignment for CS6140: Machine Learning at Northeastern University.