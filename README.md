# Remote Work Mental Health Analytics

## Project Overview

This project analyzes how remote work conditions relate to employee work-life balance and mental health indicators using data preprocessing, statistical analysis, and machine learning models.

Main tasks performed in the analysis:
- data preprocessing
- missing value imputation
- categorical encoding
- feature scaling
- class balancing
- predictive modeling
- hyperparameter optimization

Multiple machine learning models, including Logistic Regression, Decision Trees, and Random Forest, were evaluated to identify patterns related to employee work-life balance.

---

## Dataset

Dataset: [Remote Work and Mental Health](https://www.kaggle.com/datasets/waqi786/remote-work-and-mental-health)

Source: Kaggle

---

## Repository Structure

```text
remote-work-mental-health-analytics/
│
├── dataset/        # Dataset files
├── notebooks/      # Main project notebook
├── references/     # Supporting methodology notebooks
├── images/         # Project visualizations
├── README.md
├── requirements.txt
└── .gitignore
```

---


## Technologies Used

- Data Analysis: Pandas, NumPy
- Machine Learning: Scikit-learn, Imbalanced-learn
- Visualization: Matplotlib, Seaborn
- Environment: Jupyter Notebook

---

## Objectives

1. Handle missing data (imputation). [[1](references/01-missing-data-imputation.ipynb)]
2. Encode categorical variables. [[2](references/02-ordinal-encoding.ipynb), [3](references/03-one-hot-encoding.ipynb)]
3. Feature scaling and normalization. [[4](references/04-multiple-linear-regression.ipynb)]
4. Balance classes (Oversampling or Undersampling). [[5](references/05-multiclass-logistic-regression.ipynb)]
5. Training and validation:
   - Multiple Linear Regression [[6](references/06-linear-regression-with-categorical-features.ipynb)]
     - e.g. Predict weekly working hours based on age, years of experience, and work-life balance rating.
   - Logistic Regression [[7](references/05-multiclass-logistic-regression.ipynb)]
     - e.g. Classify whether an employee has a Good (rating >= 3) or Poor (rating < 3) work-life balance.
   - Decision Tree [[8](references/07-multiclass-decision-tree.ipynb)]
     - e.g. Classify the employee's work-life balance based on age, years of experience, hours worked, etc.
   - Random Forest [[9](references/08-random-forest-classification.ipynb)]
6. Optimize hyperparameters using GridSearchCV

---

## Model Results and Visualizations

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### Decision Tree Visualization

![Decision Tree](images/decision_tree.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

### Random Forest Overfitting

![Random Forest Overfitting](images/random_forest_overfitting.png)

---

## Reference Notebooks

This repository also includes supporting notebooks developed during the project workflow and learning process.

These notebooks were used to explore, validate, and document preprocessing and machine learning techniques later applied in the final analysis, including:

- Missing data imputation
- Ordinal and One-Hot Encoding
- Linear Regression
- Logistic Regression
- Decision Trees
- Random Forest Classification

All notebooks were independently developed using Python and Scikit-learn to reinforce the methodologies used in the main project.

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/Emedina-KM/Remote-Work-Mental-Health-Analytics.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebooks using Jupyter Notebook or Google Colab.

## Additional Notes

The project uses an auxiliary notebook called:

```text
pandas_missing_extension.ipynb
```

This notebook contains helper functions and utilities used during the preprocessing stage and must remain inside the `references/` directory for proper execution.

---

## Google Colab Access

A shared Google Drive folder containing the main notebook and supporting reference notebooks is also available for users who prefer working with Google Colab:

[Open Google Drive Folder](https://drive.google.com/drive/folders/1X-voEWHplztYLUgJ7MQzKpK2gok4Hm49?usp=sharing)

---

## Conclusions

- Missing values in `Physical_Activity` and `Mental_Health_Condition` were handled using mode imputation.
- Categorical variables were transformed using One-Hot Encoding, while numerical features were standardized using `StandardScaler`.
- Multiple Linear Regression was applied to predict weekly working hours using age, years of experience, and work-life balance rating as predictors.
- Work-life balance was converted into a binary classification problem (Good/Poor) and modeled using Logistic Regression.
- Oversampling and undersampling techniques improved class balance and allowed better evaluation of classification performance.
- Decision Tree analysis revealed clear overfitting at higher `max_depth` values, with optimal performance achieved around depth 3–5.
- Random Forest outperformed the single Decision Tree model, showing more stable classification performance across the dataset.
- `GridSearchCV` was successfully used to optimize Random Forest hyperparameters and improve model performance.

---

## Author

Developed by Eduardo Medina as part of a machine learning and statistical analysis portfolio focused on applied Data Science techniques.