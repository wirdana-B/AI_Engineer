# Telco Customer Churn Prediction - Model Tuning and Optimization

## Project Overview

This project focuses on building, training, evaluating, and optimizing a Machine Learning classification model to predict customer churn using the Telco Customer Churn dataset.

Customer churn refers to customers discontinuing their services or subscriptions. Predicting customer churn can help businesses identify customers who are likely to leave and develop strategies to improve customer retention.

In this project, Random Forest Classifier is used as the primary machine learning algorithm. RandomizedSearchCV is implemented to find optimal hyperparameters and improve model performance.

The project also applies Cross-Validation to evaluate model performance across multiple data splits.

## Project Structure

```text
Model_tunig_and_optimization/
│
├── Optimization_project_building_and_tuning_final_model.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

### File Description

| File | Description |
|---|---|
| `Optimization_project_building_and_tuning_final_model.ipynb` | Jupyter Notebook containing data preprocessing, model training, hyperparameter tuning, and evaluation. |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Dataset containing customer information and churn status. |
| `README.md` | Project documentation. |

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains information about telecommunications customers, including their demographics, subscribed services, account information, and churn status.

### Dataset Information

- Total Records: 7,043 customers.
- Total Features: 21 columns.
- Target Variable: `Churn`.

**Target Variable:**
- `No` – Customer stays with the company.
- `Yes` – Customer leaves the company.

### Important Features

| Feature | Description |
|---|---|
| `gender` | Customer gender. |
| `SeniorCitizen` | Indicates whether the customer is a senior citizen. |
| `Partner` | Whether the customer has a partner. |
| `Dependents` | Whether the customer has dependents. |
| `tenure` | Number of months the customer has stayed. |
| `InternetService` | Type of internet service. |
| `Contract` | Customer contract type. |
| `MonthlyCharges` | Monthly service charges. |
| `TotalCharges` | Total charges accumulated by the customer. |
| `Churn` | Customer churn status (target variable). |

## Technologies & Libraries

The following tools and libraries are used:

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations and parameter generation.
- **Scikit-learn** – Machine Learning model development and evaluation.
- **LabelEncoder** – Encoding categorical variables.
- **StandardScaler** – Feature scaling.
- **RandomForestClassifier** – Classification algorithm.
- **RandomizedSearchCV** – Hyperparameter optimization.
- **Cross-Validation** – Model performance evaluation.

## Machine Learning Workflow

### 1. Import Libraries

Import the required libraries for data preprocessing, model development, and evaluation.

```python
import pandas as pd
import numpy as np

from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.model_selection import (
    train_test_split,
    RandomizedSearchCV,
    cross_val_score
)

from sklearn.ensemble import RandomForestClassifier

from sklearn.metrics import (
    accuracy_score,
    classification_report
)
```

### 2. Load Dataset

Load the Telco Customer Churn dataset using Pandas.

```python
df = pd.read_csv(
    'WA_Fn-UseC_-Telco-Customer-Churn.csv'
)
```

### 3. Data Inspection

Explore the dataset to understand its structure, data types, and target distribution.

```python
df.info()

print(df['Churn'].value_counts())

print(df.head())
```

The dataset contains 7,043 customer records and 21 columns.

The initial target distribution is:

- No Churn: 5,174 customers.
- Churn: 1,869 customers.

### 4. Handle Missing Values

Convert `TotalCharges` into a numerical data type and handle missing values using median imputation.

```python
df['TotalCharges'] = pd.to_numeric(
    df['TotalCharges'],
    errors='coerce'
)

df.fillna({
    'TotalCharges': df['TotalCharges'].median()
}, inplace=True)
```

This ensures that `TotalCharges` can be processed as a numerical feature.

### 5. Encode Categorical Variables

Convert categorical variables into numerical representations using LabelEncoder.

```python
label_encoder = LabelEncoder()

for column in df.select_dtypes(include=['object']).columns:
    if column != 'Churn':
        df[column] = label_encoder.fit_transform(
            df[column]
        )
```

Encode the target variable separately:

```python
df['Churn'] = label_encoder.fit_transform(
    df['Churn']
)
```

### 6. Feature Scaling

Apply StandardScaler to numerical features.

```python
scaler = StandardScaler()

numerical_features = [
    'tenure',
    'MonthlyCharges',
    'TotalCharges'
]

df[numerical_features] = scaler.fit_transform(
    df[numerical_features]
)
```

Feature scaling helps standardize numerical values to improve the consistency of the input features.

### 7. Define Features and Target

Separate independent variables and the target variable.

```python
X = df.drop(columns=['Churn'])
y = df['Churn']
```

- `X`: Customer information used for prediction.
- `y`: Customer churn status.

### 8. Train-Test Split

Split the dataset into training and testing sets.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

- 80% Training Data.
- 20% Testing Data.

### 9. Train Initial Random Forest Model

Build and train the initial Random Forest Classifier.

```python
rf_model = RandomForestClassifier(
    random_state=42
)

rf_model.fit(X_train, y_train)
```

### 10. Evaluate Initial Model

Evaluate the model using accuracy and classification report.

```python
y_pred = rf_model.predict(X_test)

accuracy_initial = accuracy_score(
    y_test,
    y_pred
)

print(f'Initial model accuracy: {accuracy_initial:.4f}')

print(classification_report(y_test, y_pred))
```

### 11. Hyperparameter Tuning with RandomizedSearchCV

Define the hyperparameter search space.

```python
param_dist = {
    'n_estimators': np.arange(50, 200, 10),
    'max_depth': [None, 5, 10, 15],
    'min_samples_split': [2, 5, 10, 20],
    'min_samples_leaf': [1, 2, 4]
}
```

Initialize RandomizedSearchCV:

```python
random_search = RandomizedSearchCV(
    estimator=RandomForestClassifier(
        random_state=42
    ),
    param_distributions=param_dist,
    n_iter=20,
    cv=5,
    scoring='accuracy',
    n_jobs=1,
    random_state=42
)

random_search.fit(X_train, y_train)
```

**Hyperparameter descriptions:**

| Parameter | Description |
|---|---|
| `n_estimators` | Number of decision trees in the Random Forest. |
| `max_depth` | Maximum depth of each decision tree. |
| `min_samples_split` | Minimum number of samples required to split a node. |
| `min_samples_leaf` | Minimum number of samples required at a leaf node. |

RandomizedSearchCV evaluates selected hyperparameter combinations using 5-fold cross-validation.

### 12. Get Best Hyperparameters

Retrieve the best hyperparameter combination.

```python
best_param = random_search.best_params_

print(best_param)
```

The best parameters obtained from the notebook are:

```python
{
    'n_estimators': 150,
    'min_samples_split': 10,
    'min_samples_leaf': 4,
    'max_depth': 5
}
```

### 13. Train the Optimized Model

Retrieve the best estimator identified by RandomizedSearchCV.

```python
best_model = random_search.best_estimator_
```

### 14. Evaluate the Optimized Model

Evaluate the optimized model using the testing dataset.

```python
y_pred_tuned = best_model.predict(X_test)

accuracy_tuned = accuracy_score(
    y_test,
    y_pred_tuned
)

print(f'Tuned model accuracy: {accuracy_tuned:.4f}')

print(classification_report(y_test, y_pred_tuned))
```

### 15. Cross-Validation Evaluation

Evaluate the optimized model using 5-fold cross-validation.

```python
cv_scores = cross_val_score(
    best_model,
    X,
    y,
    cv=5,
    scoring='accuracy'
)

print(cv_scores)
print(cv_scores.mean())
```

Cross-validation provides multiple accuracy scores to help assess model performance across different data splits.

## Model Evaluation Results

The notebook reports the following results:

| Evaluation | Accuracy |
|---|---:|
| Initial Random Forest | 100% |
| Tuned Random Forest | 100% |
| 5-Fold Cross-Validation Mean | 100% |

### Best Hyperparameters

| Parameter | Best Value |
|---|---:|
| `n_estimators` | 150 |
| `max_depth` | 5 |
| `min_samples_split` | 10 |
| `min_samples_leaf` | 4 |

**Important:** The reported 100% accuracy is the output recorded in the notebook, not yet a verified indication of real-world predictive performance. Further validation is necessary to rule out data leakage or other issues in the preprocessing and evaluation workflow.

## Key Learning Objectives

Through this project, I practiced and improved my understanding of:

1. Loading and inspecting real-world datasets.
2. Handling missing values using Pandas.
3. Encoding categorical variables.
4. Applying feature scaling using StandardScaler.
5. Splitting datasets into training and testing sets.
6. Building classification models using Random Forest.
7. Understanding hyperparameters and their effects on model performance.
8. Implementing RandomizedSearchCV for hyperparameter optimization.
9. Evaluating models using accuracy and classification reports.
10. Applying Cross-Validation to assess model performance.

## Future Improvements

- Remove irrelevant features such as `customerID`.
- Implement Scikit-learn Pipeline to prevent data leakage.
- Use stratified train-test splitting.
- Apply OneHotEncoder for categorical features.
- Compare Random Forest with Logistic Regression, XGBoost, and other classification algorithms.
- Evaluate performance using Precision, Recall, F1-Score, and ROC-AUC.
- Handle class imbalance using appropriate techniques.
- Improve model generalization and evaluate performance on unseen data.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/wirdana-B/AI_Engineer.git
```

### 2. Navigate to the Project Folder

```bash
cd AI_Engineer
cd Model_tunig_and_optimization
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Optimization_project_building_and_tuning_final_model.ipynb` and execute the notebook cells sequentially.

---

**Author:** Wirdana

**Programming Language:** Python

**Project Category:** Machine Learning / Model Optimization / Classification
