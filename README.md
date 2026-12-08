# Bank Marketing Campaign Effectiveness Analysis

An end-to-end Data Science project focused on analyzing bank marketing campaigns, understanding customer behavior, and predicting term deposit subscriptions using Machine Learning.

## Project Overview

This project analyzes customer and campaign data from a Portuguese banking institution. It explores customer characteristics, identifies subscription patterns, compares machine learning classification models, and derives business insights to support marketing decisions.

## Dataset

**Source:** [UCI Machine Learning Repository – Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)

- Records: 45,211
- Original columns: 17
- Input features: 16
- Target variable: `y` (yes/no)
- Problem type: Binary Classification

**Dataset Citation:**

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- SQLite
- Scikit-learn
- Jupyter Notebook
- Joblib

## Project Workflow

1. Data Understanding and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. SQL-Based Business Analysis
5. Data Visualization
6. Machine Learning Model Development
7. Model Evaluation and Comparison
8. Customer Segmentation and Business Insights
9. Final Reporting

## Machine Learning

Two classification algorithms were implemented:

- Logistic Regression
- Random Forest Classifier

### Model Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The trained Random Forest model and its feature-column information are saved using Joblib.

The `duration` feature was excluded from model training to avoid using call-duration information that would only be available after a call.

## Key Analysis

- Customer subscription distribution
- Job-wise and education-wise subscription patterns
- Age-group analysis
- Monthly campaign effectiveness
- Contact-channel analysis
- Previous campaign outcome analysis
- Customer segmentation
- Feature importance
- Business KPIs and recommendations

## Project Structure

```text
Marketing_Campaign_Analysis/
│
├── data/
│   ├── raw/
│   │   └── bank-full.csv
│   └── processed/
│       └── bank_cleaned.csv
│
├── models/
│   ├── random_forest_model.pkl
│   └── feature_columns.pkl
│
├── reports/
│   ├── final_project_report.md
│   ├── business_kpis.csv
│   ├── business_recommendations.csv
│   ├── customer_segment_analysis.csv
│   ├── monthly_campaign_analysis.csv
│   ├── contact_channel_analysis.csv
│   └── age_group_analysis.csv
│
├── 01_data_understanding.ipynb
├── 02_data_cleaning.ipynb
├── 03_data_visualization.ipynb
├── 04_machine_learning.ipynb
│
├── README.md
└── .gitignore
```

## Running the Project

1. Clone the repository.
2. Install the required Python libraries.
3. Open the notebooks in Jupyter Notebook or VS Code.
4. Run the notebooks in numerical order.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter sqlalchemy joblib
```

The notebooks use the dataset files inside the `data/` directory.

