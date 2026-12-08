# Bank Marketing Campaign Effectiveness Analysis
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

## Business Objective

The analysis aims to identify customer segments and campaign patterns associated with higher subscription rates, evaluate predictive models, and generate insights that may help improve marketing targeting and resource allocation.

## Disclaimer

This project is developed for educational and analytical purposes. Model predictions and observational findings should be validated before any real-world business implementation.

## Acknowledgement

Dataset provided by the UCI Machine Learning Repository. All dataset rights and attribution are subject to the original CC BY 4.0 license.
An end-to-end Data Science project analysing bank marketing
campaign data to understand customer behaviour and predict
term deposit subscriptions using Machine Learning.

## Objectives
- Analyse customer and campaign data.
- Identify high-potential customer segments.
- Evaluate marketing campaign effectiveness.
- Build machine learning classification models.
- Generate actionable business recommendations.

## Dataset
UCI Bank Marketing Dataset

- Total Records: 45,211
- Original Features: 17
- Target Variable: y (yes/no)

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

## Project Workflow
1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis
4. SQL Analysis
5. Data Visualisation
6. Machine Learning
7. Model Evaluation
8. Business Insights
9. Final Reporting

## Machine Learning Models
- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Structure
- data/: Raw and processed datasets
- models/: Saved machine learning models
- reports/: Analysis results and final report
- visualizations/: Project charts
- scripts/: Python scripts
- 01_data_understanding.ipynb: Data understanding
- 02_data_cleaning.ipynb: Data cleaning
- 03_data_visualization.ipynb: Visualisation
- 04_machine_learning.ipynb: Machine learning

## Business Outcome
The project identifies customer segments, campaign
patterns and predictive factors that can help improve
marketing targeting and resource allocation.

## Disclaimer
Model predictions and observational findings should be
validated before real-world business implementation.
