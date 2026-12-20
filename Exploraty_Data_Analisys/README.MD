# Exploratory Data Analysis (EDA) - Titanic Dataset

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) using Python to explore and understand the Titanic dataset.

The main objective is to perform data inspection, data cleaning, filtering, and visualization to identify patterns and gain insights into passenger survival, age distribution, passenger classes, and ticket fares.

This project demonstrates fundamental data analysis techniques using Python libraries such as Pandas, Matplotlib, and Seaborn.

## Project Structure

```text
Exploraty_Data_Analisys/
│
├── EDA.ipynb
└── README.MD
```

### File Description

| File | Description |
|---|---|
| `EDA.ipynb` | Jupyter Notebook containing data analysis, data cleaning, and visualization. |
| `README.MD` | Project documentation. |

## Dataset

**Dataset:** Titanic Dataset

**Source:** [Titanic Dataset - GitHub](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

The dataset contains information about Titanic passengers, including:

- Passenger ID
- Survival status
- Passenger class
- Name
- Gender
- Age
- Number of siblings and spouses aboard
- Number of parents and children aboard
- Ticket information
- Fare
- Cabin
- Embarkation port

**Dataset Overview:**

- Total Records: 891 passengers
- Total Features: 12 columns
- Target Variable: `Survived`

## Technologies & Libraries

The following Python libraries are used in this project:

- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.

## Data Analysis Process

### 1. Import Libraries

Import the required Python libraries:

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### 2. Load Dataset

Load the Titanic dataset directly from GitHub using Pandas:

```python
url = "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
df = pd.read_csv(url)
```

### 3. Data Inspection

Explore the dataset using:

- `df.info()` – Inspect column names, data types, and missing values.
- `df.describe()` – Generate descriptive statistical summaries.

Initial inspection shows that the dataset contains 891 records and 12 columns.

Some columns contain missing values, particularly `Age`, `Cabin`, and `Embarked`.

### 4. Handle Missing Values

Handle missing values in the `Age` and `Embarked` columns:

```python
df["Age"] = df["Age"].fillna(df["Age"].median())

df["Embarked"] = df["Embarked"].fillna(
    df["Embarked"].mode()[0]
)
```

- Missing `Age` values are replaced with the median age.
- Missing `Embarked` values are replaced with the most frequent embarkation port (mode).

### 5. Remove Duplicates

Remove duplicate records:

```python
df = df.drop_duplicates()
```

This step helps ensure that duplicate records do not affect the analysis.

### 6. Data Filtering

Filter passengers based on their passenger class.

Example: Select passengers traveling in First Class.

```python
first_class = df[df["Pclass"] == 1]

print(first_class.head())
```

## Data Visualization

This project uses three visualization techniques to explore the Titanic dataset.

### 1. Bar Chart - Survival Rate by Passenger Class

Calculate and visualize the average survival rate for each passenger class.

```python
survival_by_class = df.groupby("Pclass")["Survived"].mean()

survival_by_class.plot(kind="bar")
plt.title("Survival Rate by Class")
plt.ylabel("Survival Rate")
plt.show()
```

**Objective:**
- Compare survival rates across passenger classes.
- Identify differences in survival rates between First, Second, and Third Class passengers.

### 2. Histogram - Age Distribution

Visualize the distribution of passenger ages.

```python
sns.histplot(df["Age"], kde=True, bins=20)

plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()
```

**Objective:**
- Understand the age distribution of passengers.
- Identify the most common age ranges.
- Observe the overall distribution pattern.

### 3. Scatter Plot - Age vs Fare

Explore the relationship between passenger age and ticket fare.

```python
plt.scatter(df["Age"], df["Fare"], alpha=0.5)

plt.title("Age vs Fare")
plt.xlabel("Age")
plt.ylabel("Fare")
plt.show()
```

**Objective:**
- Examine the relationship between passenger age and ticket fare.
- Identify patterns and variations in ticket prices across different age groups.

## Key Learning Objectives

Through this project, I practiced and improved my understanding of:

1. Data loading and manipulation using Pandas.
2. Data inspection and statistical analysis.
3. Handling missing values using median and mode.
4. Removing duplicate records.
5. Filtering data using conditional statements.
6. Grouping and aggregating data.
7. Creating visualizations using Matplotlib and Seaborn.
8. Understanding patterns and relationships within a dataset.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/wirdana-B/AI_Engineer.git
```

### 2. Navigate to the Project Folder

```bash
cd AI_Engineer
cd Exploraty_Data_Analisys
```

### 3. Install Required Libraries

```bash
pip install pandas matplotlib seaborn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `EDA.ipynb` and execute the notebook cells sequentially.

## Future Improvements

- Perform deeper analysis of survival rates based on gender and age.
- Investigate correlations between numerical variables.
- Explore survival patterns based on family size.
- Create additional visualizations.
- Build an interactive dashboard using Power BI or Streamlit.
- Develop predictive models using Machine Learning.

---

**Author:** Wirdana

**Programming Language:** Python

**Project Category:** Data Analysis / Exploratory Data Analysis (EDA)
