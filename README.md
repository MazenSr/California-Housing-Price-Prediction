# California Housing Price Prediction

## Overview

This project develops an end-to-end Machine Learning pipeline to predict California housing prices using demographic and geographic information. The workflow covers data exploration, feature engineering, preprocessing, model training, hyperparameter tuning, and evaluation.

## Dataset

The project uses the California Housing dataset, which contains information about housing districts in California, including:

* Median income
* Housing age
* Average rooms
* Average bedrooms
* Population
* Households
* Latitude and longitude
* Ocean proximity

Target variable:

* `median_house_value`

## Project Workflow

### 1. Data Exploration

* Dataset inspection
* Missing value analysis
* Duplicate detection
* Statistical summaries

### 2. Exploratory Data Analysis

* Feature distributions
* Correlation analysis
* Skewness inspection
* Categorical feature analysis

### 3. Feature Engineering

Custom features were created to improve predictive performance, including:

* Rooms per Household
* Bedrooms per Room
* Population per Household

### 4. Data Preprocessing

* Median imputation for numerical features
* Standard scaling
* One-Hot Encoding for categorical features
* Scikit-learn ColumnTransformer pipeline

### 5. Model Benchmarking

The following models were evaluated:

* Linear Regression
* Polynomial Regression
* Support Vector Regression (SVR)
* Random Forest Regressor
* XGBoost Regressor

### 6. Hyperparameter Tuning

* GridSearchCV
* RandomizedSearchCV

### 7. Final Evaluation

The best-performing model was selected and evaluated using:

* R² Score
* RMSE (Root Mean Squared Error)

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost

## Repository Structure

```text
california-housing-price-prediction/
│
├── notebooks/
├── images/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Future Improvements

* Deploy the model using Streamlit
* Experiment with additional feature engineering techniques
* Perform advanced hyperparameter optimization using Optuna
* Add model explainability with SHAP

## Author

Mazen Mahmoud

Data Science Student | Machine Learning Enthusiast
