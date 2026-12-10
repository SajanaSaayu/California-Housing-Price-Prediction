# California-Housing-Price-Prediction
House Price Prediction using Regression Algorithms
# California Housing Price Prediction Using Regression Algorithms

## 1. Project Overview

This project focuses on predicting median house values in California using the California Housing dataset available in the Scikit-learn library.

Five different regression algorithms are implemented and compared to identify the best-performing model for predicting house prices.

## 2. Project Objective

The main objectives of this project are:

- Load and understand the California Housing dataset.
- Perform data preprocessing and feature scaling.
- Explore the dataset through statistical analysis and visualizations.
- Implement different regression algorithms.
- Evaluate and compare model performance.
- Identify the best and worst-performing regression models.

## 3. Dataset Information

- **Dataset Name:** California Housing Dataset
- **Source:** Scikit-learn
- **Total Records:** 20,640
- **Total Columns:** 9
- **Independent Features:** 8
- **Target Variable:** MedHouseVal

### Features Description

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Population |
| AveOccup | Average household occupancy |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |
| MedHouseVal | Median house value (target) |

## 4. Technologies and Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Workflow

### A. Data Loading and Preprocessing

- Loaded the California Housing dataset using `fetch_california_housing()`.
- Converted the dataset into a Pandas DataFrame.
- Checked for missing values.
- Handled missing values using mean imputation.
- Separated independent and dependent variables.
- Applied feature scaling using StandardScaler.

### B. Exploratory Data Analysis

Performed data exploration and visualization to understand the distribution of housing features and their relationship with median house values.

### C. Regression Algorithm Implementation

Implemented the following five regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

### D. Model Evaluation

Evaluated the performance of all five regression models using:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R-squared Score (R²)

Compared the evaluation results to identify the best and worst-performing algorithms.

## 6. Model Comparison

The performance of the five regression algorithms is compared using MSE, MAE, and R² score.

The best-performing model is identified based on its evaluation results, considering higher R² and lower error values.

## 7. Conclusion

This project provides practical experience in data preprocessing, exploratory data analysis, regression modelling, and model evaluation.

By comparing five different regression algorithms, the project aims to identify a suitable model for predicting median house values in California.


## 10. Project Files

- `California_Housing_Regression.ipynb` – Complete project implementation and analysis.
- `README.md` – Project overview and documentation.


## Author

Sajana P Sadhan
