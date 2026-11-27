# TRIPLETEN---model-fitness-churn-analysis---Project_13
 Project 13 deals with Machine Learning (ML). We'll use it to predict gym member churn rate and segment customer behavior using Logistic Regression, Random Forest, and K-Means clustering in Python.

# Gym Chain "Model Fitness": Member Churn Prediction and Segmentation
Exploratory data analysis, churn prediction modeling, and behavioral clustering of gym member data to identify at-risk users and guide retention strategies.

## Project Overview
The goal of this project is to analyze member behavior, evaluate churn drivers, and group users into actionable behavioral segments to support retention initiatives through the following steps:
- **Exploratory Data Analysis & Feature Relationships:** Examining member demographics, contract/visit patterns, and correlations with churn (Churn), including checking redundant contract features (contract_period vs. month_to_end_contract).
- **Churn Prediction Modeling:** Training and comparing **Logistic Regression** and **Random Forest** classifiers—evaluating performance beyond raw accuracy on imbalanced classes and inspecting feature importance/coefficients.
- **User Segmentation:** Applying **K-Means clustering** (n = 5) to group members into distinct behavioral profiles and assess how churn varies across clusters.

## Key Takeaways
- **Work in Progress:** Polish pass underway to incorporate model feature importance/coefficients, verify multicollinearity between contract duration variables, clean up legacy commented cells, and tighten the executive summary.

*This section will be updated once the final polish pass is completed.*

## Libraries
- **Language:** Python 3.9+
- **Data Manipulation and Analysis:** pandas, numpy
- **Machine Learning & Preprocessing:** scikit-learn (StandardScaler, LogisticRegression, RandomForestClassifier, KMeans, train_test_split, evaluation metrics)
- **Visualization:** matplotlib, seaborn
- **Environment:** Jupyter Notebook

## Repository Structure
```text
├── notebook/
│   ├── English/
│   │   └── Project_13_en.ipynb
│   └── Portuguese/
│       └── Project_13.ipynb
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt

## License & Data Attribution

- **Code & Analysis:** Licensed under the MIT License.
- **Dataset:** The Model Fitness gym member dataset was provided as part of the TripleTen Data Analysis program and is omitted from this repository to respect course material boundaries.
