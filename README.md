# 🏠 House Price Prediction Project

This project predicts house prices using Machine Learning techniques on the California Housing dataset.

## 📌 Project Overview

The goal of this project is to:
- Perform data preprocessing
- Apply feature engineering
- Train multiple regression models
- Evaluate models using cross-validation
- Improve performance using tuning techniques

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- SciPy

## ⚙️ Features Implemented

- Data cleaning and preprocessing pipeline
- Feature engineering:
  - rooms_per_household
  - bedrooms_per_room
  - population_per_household
- Log transformation of target variable
- Model comparison using cross-validation
- HistGradientBoostingRegressor tuning
- Dendrogram (Hierarchical Clustering) analysis
- Example prediction function

## 📊 Model Evaluation Metrics

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

## 🚀 Example Usage

```python
example_pred = predict_house_price(...)
print(example_pred)
