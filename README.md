# Student Performance Analysis & Pass/Fail Prediction

<p align="center">
  <strong>An end-to-end data engineering and machine learning workflow for exploring student performance and predicting academic outcomes.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Project status">
</p>

---

## Overview

The **Student Performance Analysis & Pass/Fail Prediction** project explores academic and personal factors associated with student achievement and develops machine learning models to classify students according to their final academic outcome.

Using a dataset of **395 student records and 33 original columns**, the project follows a structured workflow: data exploration, data cleaning, feature engineering, data transformation, model preparation, training, and evaluation.

Three classification algorithms were compared—Logistic Regression, Decision Tree, and Random Forest. The Decision Tree model was selected because it achieved the highest recall for the Fail class on the test set, making it the strongest of the evaluated models for identifying students who actually failed.

## Project Objectives

- Explore the student dataset and understand its structure and distributions.
- Assess data quality, including missing values, duplicates, and potential outliers.
- Create meaningful features from existing student information.
- Prepare categorical and numerical variables for machine learning.
- Train and compare multiple classification models.
- Evaluate model performance and identify the most suitable model for the project objective.

## Dataset

The project uses the **Student Performance dataset** containing information about students in Portuguese secondary schools.

| Dataset property | Description |
|---|---:|
| Student records | 395 |
| Original columns | 33 |
| Numerical columns | 16 |
| Categorical columns | 17 |
| Missing values | 0 |
| Duplicate rows | 0 |

The data includes demographic, family, school, study, attendance, and academic performance information. Examples include age, study time, previous failures, absences, and the three period grades (G1, G2, and G3).

The original Excel dataset is stored in [data/raw/DTS_202_Dataset.xlsx](data/raw/DTS_202_Dataset.xlsx).

## Data Engineering Workflow

The project is organised into five sequential Jupyter notebooks.

| Stage | Notebook | Description |
|---|---|---|
| 01 | [Data Exploration](notebooks/01_data_exploration.ipynb) | Inspects the dataset structure, summary statistics, distributions, and relationships between variables. |
| 02 | [Data Cleaning](notebooks/02_data_cleaning.ipynb) | Checks data quality, missing values, duplicates, and potential outliers. |
| 03 | [Feature Engineering](notebooks/03_feature_engineering.ipynb) | Creates additional features, including grade category, attendance status, study load, and the Pass/Fail target. |
| 04 | [Data Transformation](notebooks/04_data_transformation.ipynb) | Encodes categorical variables and scales numerical variables using a preprocessing pipeline. |
| 05 | [Model Preparation & Training](notebooks/05_model_preparation_and_training.ipynb) | Splits the data, trains the classification models, and evaluates their performance. |

### Workflow at a glance

~~~mermaid
flowchart TD
    A[Raw Excel Dataset] --> B[Data Exploration]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering]
    D --> E[Data Transformation]
    E --> F[Train-Test Split]
    F --> G[Model Training]
    G --> H[Model Evaluation]
    H --> I[Selected Model: Decision Tree]
~~~

## Feature Engineering

The following features were created to support the analysis:

| Feature | Rule / Description |
|---|---|
| Grade_Category | Low: 0–9; Medium: 10–14; High: 15–20. |
| Attendance_Status | Regular when absences are 10 or fewer; otherwise Irregular. |
| Study_Load | Calculated as study time minus previous failures. |
| Pass_Fail | Pass when the final grade (G3) is 10 or above; otherwise Fail. |

The target variable is **Pass_Fail**. The resulting class distribution is:

- **Pass:** 265 students (67.09%)
- **Fail:** 130 students (32.91%)

To prevent target leakage, G3 and Grade_Category are excluded from the model predictors because they directly reveal or are derived from the final grade used to define the target.

## Data Transformation

The preprocessing workflow uses a column transformer to handle the two main feature types:

- **One-Hot Encoding:** converts categorical variables into numerical indicator columns.
- **Standard Scaling:** standardises numerical variables so they are on comparable scales.

The preprocessing pipeline is fitted on the training data and then applied to the test data. After transformation, the feature matrix contains **61 encoded features**.

## Model Development & Evaluation

The dataset was divided using a **70/30 stratified train-test split**, with a fixed random state of 42.

| Split | Records |
|---|---:|
| Training set | 276 |
| Testing set | 119 |

Three classification algorithms were trained and evaluated:

1. **Logistic Regression** — estimates the probability of a student belonging to a class.
2. **Decision Tree Classifier** — learns decision rules from the input features.
3. **Random Forest Classifier** — combines predictions from multiple decision trees.

### Model comparison

| Model | Accuracy | Fail Recall | Macro F1-score |
|---|---:|---:|---:|
| Logistic Regression | 89.92% | 92.31% | 88.96% |
| **Decision Tree** | **89.92%** | **97.44%** | **89.18%** |
| Random Forest | 89.08% | 89.74% | 87.98% |

<p align="center">
  <img src="outputs/figures/model_performance_comparison.png" alt="Comparison of model performance" width="850">
  <br>
  <em>Performance comparison of the three trained classification models.</em>
</p>

### Selected model: Decision Tree

The Decision Tree was selected because:

- It tied with Logistic Regression for the highest accuracy at **89.92%**.
- It achieved the highest recall for the Fail class at **97.44%**.
- It recorded the highest macro F1-score at **89.18%**.
- It correctly identified 38 of the 39 students who actually failed in the test set.

The high Fail-class recall is particularly relevant because the project's objective includes identifying students who may be at risk of failing.

<p align="center">
  <img src="outputs/figures/decision_tree_confusion_matrix.png" alt="Decision Tree confusion matrix" width="650">
  <br>
  <em>Confusion matrix for the selected Decision Tree model.</em>
</p>

### Additional evaluation visuals

<details>
  <summary><strong>View Logistic Regression confusion matrix</strong></summary>
  <p align="center">
    <img src="outputs/figures/logistic_regression_confusion_matrix.png" alt="Logistic Regression confusion matrix" width="650">
  </p>
</details>

<details>
  <summary><strong>View Random Forest confusion matrix</strong></summary>
  <p align="center">
    <img src="outputs/figures/random_forest_confusion_matrix.png" alt="Random Forest confusion matrix" width="650">
  </p>
</details>

The evaluation uses accuracy, precision, recall, F1-score, classification reports, and confusion matrices to assess model performance.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Interactive workflow and documentation |
| Pandas | Data loading, manipulation, and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Preprocessing, model training, and evaluation |
| OpenPyXL | Excel file support |

## Repository Structure

~~~text
Student-Performance-Data-Engineering/
├── data/
│   ├── raw/
│   │   └── DTS_202_Dataset.xlsx
│   └── processed/
│       ├── student_performance_cleaned.csv
│       └── student_performance_featured.csv
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_data_transformation.ipynb
│   └── 05_model_preparation_and_training.ipynb
├── outputs/
│   ├── figures/
│   │   ├── decision_tree_confusion_matrix.png
│   │   ├── logistic_regression_confusion_matrix.png
│   │   ├── model_performance_comparison.png
│   │   └── random_forest_confusion_matrix.png
│   └── metrics/
│       └── model_comparison.csv
├── .gitignore
├── requirements.txt
└── README.md
~~~

## Getting Started

### Prerequisites

- Python 3.x
- pip
- Jupyter Notebook or JupyterLab
- Git

### 1. Clone the repository

~~~bash
git clone https://github.com/botishbot/Student-Performance-Data-Engineering.git
cd Student-Performance-Data-Engineering
~~~

### 2. Create and activate a virtual environment

**Linux / macOS**

~~~bash
python3 -m venv .venv
source .venv/bin/activate
~~~

**Windows**

~~~powershell
python -m venv .venv
.venv\Scripts\activate
~~~

### 3. Install dependencies

~~~bash
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
~~~

### 4. Launch Jupyter Notebook

~~~bash
jupyter notebook
~~~

Open the notebooks directory and run the notebooks in numerical order, beginning with 01_data_exploration.ipynb.

> **Note:** Run the notebooks in sequence so that the processed datasets and intermediate outputs generated in earlier stages are available to later stages.

## Key Findings

- The dataset contains 395 student records and 33 original columns.
- No missing values or duplicate rows were found during the initial data quality checks.
- Potential outliers were identified in the absences feature and retained after review because they may represent genuine student attendance patterns.
- The engineered target contains 265 Pass records and 130 Fail records.
- Decision Tree achieved the strongest Fail-class recall among the three evaluated models.

## Limitations & Future Improvements

This project provides an experimental analysis using one student dataset and one stratified train-test split. The results should therefore be interpreted within that scope.

Possible future improvements include:

- Applying cross-validation for more robust model assessment.
- Performing hyperparameter tuning.
- Testing the workflow on additional student datasets.
- Investigating feature importance and model interpretability.
- Evaluating the model on independent data before considering practical deployment.

## Academic Context

This project was completed as part of the **DTS 202 Data Engineering** coursework. It demonstrates a structured data workflow from raw data inspection and preparation through feature engineering, machine learning, and model evaluation.

---

<p align="center">
  <strong>Student Performance Analysis & Pass/Fail Prediction</strong><br>
  Built with Python, Pandas, Jupyter Notebook, and Scikit-learn.
</p>
