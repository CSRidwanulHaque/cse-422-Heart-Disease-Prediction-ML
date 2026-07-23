# Heart Disease Prediction Project

This project implements a machine learning pipeline to predict the presence of heart disease based on clinical parameters. The workflow covers everything from data cleaning and feature engineering to model selection and performance evaluation.

## Project Overview

The goal is to accurately classify patients into two categories: those with heart disease (target=1) and those without (target=0).

## Data Preprocessing

1.  **Cleaning**: Renamed columns for readability and handled missing values by removing incomplete records.
2.  **Mapping**: Converted categorical numerical codes (Sex, Chest Pain Type, Rest ECG, ST Slope) into descriptive text labels for better analysis.
3.  **Outlier Removal**: Applied Z-score filtering to numerical features (Age, Blood Pressure, Cholesterol, Heart Rate) to remove extreme values (Z > 3).
4.  **Encoding**: Used one-hot encoding for categorical variables and Min-Max scaling for numerical features to prepare the data for machine learning algorithms.

## Exploratory Data Analysis (EDA)

We analyzed the relationships between clinical features and the target variable:

*   **Target Distribution**: Visualized the balance of the dataset. ![Target Distribution](1.png)
*   **Age vs. Health**: Observed age trends across different health outcomes. ![Age Distribution](2.png)
*   **Sex Demographics**: Analyzed the prevalence of heart disease by gender. ![Sex Mosaic Plot](3.png)
*   **Chest Pain Analysis**: Distribution of different chest pain types. ![Chest Pain Type](4.png)
*   **Resting ECG Results**: Visualized ECG categories. ![Rest ECG](5.png)

## Model Building & Evaluation

We tested multiple baseline models (Logistic Regression, SVM, Random Forest, XGBoost, etc.) using 10-fold cross-validation. Based on accuracy results, we selected the top performers for final testing:

*   **Random Forest Classifier**
*   **Extra Trees Classifier**
*   **Gradient Boosting Machine (GBM)**

### Final Performance Summary

| Model | Accuracy | F1 Score | ROC AUC |
| :--- | :--- | :--- | :--- |
| **Random Forest** | ~89.8% | 0.907 | 0.895 |
| **Extra Trees (ET100)**| ~89.8% | 0.906 | 0.896 |
| **GBM** | ~84.3% | 0.856 | 0.840 |

### Receiver Operating Characteristic (ROC) Curve

The ROC curves visualize the trade-off between sensitivity and specificity for our top models.
![ROC Curves](6.png)

## Conclusion
Both Random Forest and Extra Trees models demonstrated high predictive power, achieving nearly 90% accuracy on the test set.
