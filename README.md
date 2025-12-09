# Customer Churn Prediction

## Supervised Learning Project: Binary Classification

Predict which Telco customers are likely to churn using machine learning.

## What Was Found

[To be filled after analysis completion]

## Getting Started

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Download the dataset from [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/...)
4. Place the CSV file (`WA_Fn-UseC_-Telco-Customer-Churn.csv`) in the `data/` directory
5. Open and run `main_analysis.ipynb`

## About the Data

**Source:** IBM Sample Data via Kaggle  
**Dataset:** Telco Customer Churn  
**Rows:** 7,043 customers  
**Features:** 21 attributes  
**Target:** Churn (Yes/No)

## How It Was Done

1. **Data Cleaning:** Fixed TotalCharges data type (object → float), handled missing values
2. **EDA:** Analyzed churn distribution, feature correlations, numerical and categorical relationships
3. **Feature Engineering:** One-hot encoding for categorical variables, feature scaling
4. **Modeling:** Compared Logistic Regression vs Random Forest with hyperparameter tuning
5. **Evaluation:** ROC-AUC, F1-Score, and Accuracy metrics

## Technologies Used

- Python 3.x
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook

## Project Structure

```
telco-churn-prediction/
├── data/                          # Dataset (gitignored)
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── main_analysis.ipynb            # Main analysis notebook
├── requirements.txt               # Python dependencies
├── README.md                      # This file
└── .gitignore                    # Git ignore rules
```

## References

- Dataset: [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/...)
- Source: IBM Sample Data
- Scikit-learn Documentation: https://scikit-learn.org/
