# Integrated Retail Analytics for Store Optimization and Demand Forecasting

## Project Overview

This project applies data analytics and machine learning techniques to historical retail sales data to support store optimization, sales analysis, and demand forecasting.

The primary objective is to identify retail sales patterns, detect unusual sales behaviour, segment stores based on performance, explore department-level co-occurrence, and develop predictive models for weekly sales forecasting.

The project integrates data preprocessing, exploratory data analysis, statistical methods, and machine-learning algorithms to generate insights that can support retail business decisions.

## Project Objectives

1. Analyse and manage historical retail sales data.
2. Identify sales anomalies and investigate time-based sales patterns.
3. Segment retail stores based on sales performance and characteristics.
4. Explore department-level co-occurrence using association-rule analysis.
5. Develop machine-learning models for weekly sales forecasting.
6. Translate analytical findings into retail business recommendations.

## Dataset Description

The project uses three datasets:

- **Sales:** Store, department, date, weekly sales, and holiday indicator.
- **Features:** Temperature, fuel price, markdown information, CPI, unemployment, and holiday information.
- **Stores:** Store identifier, store type, and store size.

The datasets were integrated into a processed master retail dataset containing 421,570 records and 22 columns.

The historical data covers February 2010 to October 2012 and includes 45 stores and 81 departments.

## Project Structure

The project is divided into five Google Colab notebooks.

### Notebook 01 – Data Understanding, Preprocessing and EDA

- Dataset loading and inspection.
- Missing-value handling.
- Duplicate and data-quality checks.
- Data integration and preprocessing.
- Exploratory data analysis and visualizations.

### Notebook 02 – Sales Anomaly Detection and Time-Series Analysis

- IQR-based anomaly detection.
- Isolation Forest.
- Local Outlier Factor (LOF).
- Comparison of anomaly detection results.
- Weekly and monthly sales trend analysis.
- Investigation of holiday and markdown patterns.

### Notebook 03 – Store Segmentation and Market Basket Analysis

- Store-level feature engineering.
- K-Means clustering.
- Elbow method and silhouette evaluation.
- Aggregate department-level co-occurrence analysis.
- Apriori algorithm and association-rule evaluation.

Note: Individual customer transaction records were unavailable. Therefore, the association analysis explores aggregate department-level co-occurrence rather than conventional customer-level market basket behaviour.

### Notebook 04 – Demand Forecasting

- Forecasting dataset preparation.
- Categorical feature encoding.
- Chronological training and testing split.
- Random Forest Regression.
- Gradient Boosting Regression.
- Model evaluation and feature importance analysis.

### Notebook 05 – Business Strategy and Conclusion

- Overall retail performance analysis.
- Store and department performance evaluation.
- Monthly and holiday sales analysis.
- Inventory and promotional recommendations.
- Anomaly monitoring strategies.
- Real-world challenges and project limitations.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- MLxtend
- Joblib
- GitHub

## Machine Learning Algorithms

The following algorithms and techniques were implemented:

- IQR
- Isolation Forest
- Local Outlier Factor
- K-Means Clustering
- Apriori Association-Rule Analysis
- Random Forest Regressor
- Gradient Boosting Regressor

## Demand Forecasting Results

Two regression models were evaluated using a chronological train-test split.

| Evaluation Metric | Random Forest | Gradient Boosting |
|---|---:|---:|
| MAE | 2,084.12 | 4,512.77 |
| RMSE | 4,034.62 | 7,261.15 |
| R² Score | 0.9664 | 0.8913 |

Random Forest demonstrated better predictive performance in this experiment and was selected as the preferred forecasting model.

## Key Findings

- Store performance varies significantly across locations.
- Store segmentation identified two groups with different sales and store-size characteristics.
- Department-level sales contributions vary considerably.
- Holiday weeks showed higher average weekly sales than non-holiday weeks.
- Multiple anomaly detection techniques identified unusual sales observations.
- Random Forest outperformed Gradient Boosting in the forecasting experiment.

## Business Applications

The findings can support:

- Store-level inventory planning.
- Department-wise stock allocation.
- Seasonal demand planning.
- Promotional campaign evaluation.
- Unusual sales monitoring.
- Data-driven retail decision-making.

## Limitations

- The dataset contains historical records and may not represent current retail conditions.
- Individual customer transaction data was unavailable.
- Aggregate department co-occurrence cannot establish customer purchasing behaviour.
- Forecasting performance depends on the availability of input variables at prediction time.
- Real-world deployment would require ongoing monitoring, validation, and model retraining.

## Execution Environment

All five project notebooks were developed and executed using **Google Colab**. Google Drive was used to store the processed dataset,
