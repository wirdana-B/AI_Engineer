# Feature Engineering and Model Evaluation

## Project Overview

This project focuses on Feature Engineering, Model Evaluation, Cross-Validation, and Hyperparameter Tuning using Python and Scikit-learn.

Using the Titanic dataset, this project explores how data preprocessing techniques and machine learning models can be applied to predict passenger survival.

Two classification algorithms are evaluated:
- Logistic Regression
- Random Forest Classifier

Additionally, GridSearchCV is implemented to find the best hyperparameters for the Random Forest model and improve its predictive performance.

## Project Structure

```text
Feature_Engineering_and_model_evaluation/
│
├── Cross_validation_and_Hyperparameter_tuning.ipynb
└── README.md
```

### File Description

| File | Description |
|---|---|
| `Cross_validation_and_Hyperparameter_tuning.ipynb` | Jupyter Notebook containing feature engineering, model training, cross-validation, and hyperparameter tuning. |
| `README.md` | Project documentation. |

## Dataset

**Dataset:** Titanic Dataset

**Source:** [Titanic Dataset - GitHub](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

The dataset contains passenger information, including:

- Passenger Class (`Pclass`)
- Gender (`Sex`)
- Age (`Age`)
- Ticket Fare (`Fare`)
- Embarkation Port (`Embarked`)
- Survival Status (`Survived`)

**Target Variable:** `Survived`

- `0` = Did not survive
- `1` = Survived

## Technologies & Libraries

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Scikit-learn** – Machine learning and model evaluation.
- **StandardScaler** – Feature scaling for numerical features.
- **OneHotEncoder** – Encoding categorical features.
- **ColumnTransformer** – Applying different preprocessing techniques to different features.
- **Cross-Validation** – Evaluating model performance across multiple folds.
- **GridSearchCV** – Hyperparameter optimization.

## Workflow

### 1. Import Libraries

Import the required libraries for data preprocessing, model training, and evaluation.

```python
import pandas as pd

from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.model_selection import cross_val_score, GridSearchCV
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
```

### 2. Load Dataset

Load the Titanic dataset using Pandas.

```python
url = "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
df = pd.read_csv(url)
```

### 3. Feature Selection

Select relevant features for the prediction task.

```python
df = df[['Pclass', 'Sex', 'Age', 'Fare', 'Embarked', 'Survived']]
```

The selected features are used to predict passenger survival.

### 4. Handle Missing Values

Handle missing values in the dataset using median and mode imputation.

```python
df['Age'].fillna(df['Age'].median(), inplace=True)

df['Embarked'].fillna(df['Embarked'].mode()[0], inplace=True)
```

- **Age:** Missing values are replaced with the median.
- **Embarked:** Missing values are replaced with the most frequent category (mode).

### 5. Define Features and Target

Separate independent variables (features) from the target variable.

```python
X = df.drop(columns=['Survived'])
y = df['Survived']
```

- `X` contains passenger information.
- `y` contains survival labels.

### 6. Feature Engineering and Preprocessing

Apply different preprocessing techniques to numerical and categorical features using ColumnTransformer.

```python
preprocessor = ColumnTransformer(
    transformers=[
        ('num', StandardScaler(), ['Age', 'Fare']),
        ('cat', OneHotEncoder(), ['Pclass', 'Sex', 'Embarked'])
    ]
)

X_preprocessed = preprocessor.fit_transform(X)
```

**Preprocessing techniques:**

- StandardScaler: Standardizes numerical features such as Age and Fare.
- OneHotEncoder: Converts categorical features into numerical representations.
- ColumnTransformer: Combines multiple preprocessing operations.

### 7. Model Evaluation with Cross-Validation

Evaluate two classification models using 5-fold cross-validation.

**Logistic Regression**

```python
log_model = LogisticRegression()

log_scores = cross_val_score(
    log_model,
    X_preprocessed,
    y,
    cv=5,
    scoring='accuracy'
)

print(log_scores.mean())
```

**Random Forest Classifier**

```python
rf_model = RandomForestClassifier()

rf_scores = cross_val_score(
    rf_model,
    X_preprocessed,
    y,
    cv=5,
    scoring='accuracy'
)

print(rf_scores.mean())
```

Cross-validation divides the dataset into five folds to evaluate model performance across different training and validation splits.

### 8. Hyperparameter Tuning with GridSearchCV

Define the hyperparameter search space for the Random Forest model.

```python
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [None, 10, 20],
    'min_samples_split': [2, 5, 10]
}
```

Perform Grid Search using 5-fold cross-validation.

```python
grid_search = GridSearchCV(
    estimator=RandomForestClassifier(random_state=42),
    param_grid=param_grid,
    scoring='accuracy',
    cv=5,
    n_jobs=-1
)

grid_search.fit(X_preprocessed, y)
```

GridSearchCV evaluates different hyperparameter combinations to identify the configuration with the highest cross-validation accuracy.

## Model Evaluation Results

The following results were obtained from the executed notebook.

<text_placeholder />

| Model | Accuracy |
|---|---:|
| Logistic Regression | 0.79 |
| Random Forest | 0.80 |
| Random Forest (GridSearchCV) | 0.83 |

### Best Hyperparameters

The best hyperparameter combination identified by GridSearchCV:

```python
{
    'max_depth': 10,
    'min_samples_split': 5,
    'n_estimators': 100
}
```

**Best Cross-Validation Accuracy: 0.83 (83%)**

### Performance Comparison

The results show that:

- Logistic Regression achieved an average accuracy of 79%.
- Random Forest achieved an average accuracy of 80%.
- Hyperparameter tuning improved the best cross-validation accuracy to 83%.

This demonstrates how hyperparameter optimization can improve model performance.

## Key Learning Objectives

Through this project, I practiced and improved my understanding of:

1. Selecting relevant features for machine learning.
2. Handling missing values using statistical methods.
3. Applying feature scaling and categorical encoding.
4. Using ColumnTransformer for preprocessing.
5. Understanding and implementing 5-fold cross-validation.
6. Training and evaluating classification models.
7. Comparing Logistic Regression and Random Forest.
8. Optimizing model parameters using GridSearchCV.
9. Interpreting model accuracy and evaluation results.

## Future Improvements

- Implement Scikit-learn Pipeline to prevent data leakage during cross-validation.
- Compare additional classification algorithms.
- Evaluate models using Precision, Recall, F1-Score, and ROC-AUC.
- Perform feature importance analysis.
- Experiment with RandomizedSearchCV.
- Improve model performance through additional feature engineering.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/wirdana-B/AI_Engineer.git
```

### 2. Navigate to the Project Folder

```bash
cd AI_Engineer
cd Feature_Engineering_and_model_evaluation
```

### 3. Install Required Libraries

```bash
pip install pandas scikit-learn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Cross_validation_and_Hyperparameter_tuning.ipynb` and execute the notebook cells sequentially.

---

**Author:** Wirdana

**Programming Language:** Python

**Project Category:** Machine Learning / Feature Engineering / Model Evaluation
