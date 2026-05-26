# Loan Approval Prediction with Feature Engineering

## Project Overview

This project predicts whether a loan application will be approved or not using Machine Learning classification algorithms.

The project includes:
- Data Cleaning
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Encoding Categorical Variables
- Feature Scaling
- Model Building
- Model Evaluation

Different ML algorithms are compared to find the best performing model.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Machine Learning Algorithms Used

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

---

## Dataset Features

Some important features used in the dataset:

- Gender
- Education Level
- Applicant Income
- Coapplicant Income
- Credit Score
- Employment Status
- Marital Status
- Loan Purpose
- Property Area
- DTI Ratio

Target Variable:
- Loan Approved (Yes / No)

---

## Data Preprocessing

The following preprocessing techniques were applied:

### Missing Value Handling
- Numerical columns → Mean Imputation
- Categorical columns → Most Frequent Imputation

### Encoding
- Label Encoding
- One Hot Encoding

### Feature Scaling
- StandardScaler used for normalization

---

## Exploratory Data Analysis (EDA)

EDA includes:
- Class distribution visualization
- Income distribution analysis
- Credit score analysis
- Correlation heatmap
- Outlier detection using boxplots

---

## Feature Engineering

Additional features created:
- DTI_Ratio_sq
- Credit_Score_sq

These transformed features improved model performance.

---

## Model Evaluation Metrics

Models were evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix

---

## Project Workflow

1. Load Dataset
2. Handle Missing Values
3. Perform EDA
4. Encode Categorical Variables
5. Scale Features
6. Train ML Models
7. Evaluate Performance
8. Perform Feature Engineering
9. Retrain and Compare Models

---

## Future Improvements

- Hyperparameter Tuning using GridSearchCV
- Cross Validation
- Deployment using Flask or Streamlit
- Advanced Ensemble Models
- SMOTE for handling class imbalance

---

## Author

Shanu
