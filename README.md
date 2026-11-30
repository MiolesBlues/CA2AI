# CA2 Artificial Intelligence – Food Delivery Prediction

**Team:** Thu-10  
**Module:** COMP H2003 – Artificial Intelligence  
**University:** TU Dublin  
**Academic Year:** 2026–2027

## Project Overview

This project aims to develop machine learning models for Bia Now, a fictional food delivery company operating in Dublin.

The project focuses on two prediction tasks:

- **Classification:** predicting whether an order will arrive more than five minutes after the promised delivery time.
- **Regression:** predicting the actual delivery time in minutes.

## Data Exploration and Findings

The original dataset contains 3,026 orders and 16 columns.

During exploratory data analysis, we identified four types of data quality issues:

| Problem | Findings | Action taken |
|---|---|---|
| Duplicates | 26 duplicate rows | Removed |
| Unknown values | 52 rows containing special codes, such as `999` and `-1` | Removed |
| Missing values | 40 rows containing missing values in `distance_km` and `prep_min` | Removed |
| Inconsistent labels | 57 incorrect food category labels | Standardised |

No additional impossible values or distance outliers were identified during the corresponding cleaning checks.

### Target Variable Analysis

- 2,376 orders (78.5%) arrived on time according to the classification target.
- 650 orders (21.5%) were classified as late.
- Average delivery time: 36.11 minutes.
- Median delivery time: 34.6 minutes.
- Minimum delivery time: 8 minutes.
- Maximum delivery time: 110.6 minutes.

The dataset shows a class imbalance. Therefore, classification accuracy alone may not provide a reliable evaluation of model performance. Recall is also important when assessing the ability to identify late deliveries.

## Data Cleaning Results

| Metric | Result |
|---|---:|
| Original rows | 3,026 |
| Removed rows | 118 |
| Remaining rows | 2,908 |
| Corrected category labels | 57 |
| Retained records | 96.1% |

## Feature Preparation

After cleaning, the dataset was transformed into 25 input features.

The data was divided into training and testing sets using an 80/20 split with `random_state=42` and stratification based on the classification target.

| Dataset | Samples | Features |
|---|---:|---:|
| Training set | 2,326 | 25 |
| Testing set | 582 | 25 |

StandardScaler was fitted exclusively on the training data and then applied to both datasets to prevent data leakage during scaling.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## Project Progress

- [x] Data generation
- [x] Exploratory data analysis
- [x] Data cleaning
- [x] Feature preparation
- [x] Training and testing split
- [x] Feature scaling
- [ ] Classification models
- [ ] Regression models
- [ ] Fairness analysis
- [ ] Feature importance
- [ ] Final model evaluation

## Conclusion

The data exploration and preprocessing stages identified four major data quality issues. After removing invalid records and standardising categorical labels, the cleaned dataset contains 2,908 orders and is ready for machine learning model development.
