# Car Price Prediction Using Machine Learning

## Project Overview

This project aims to predict car prices using machine learning regression techniques. Multiple regression models were built and evaluated to identify the best-performing model for accurate car price prediction.

---

## Dataset Information

The dataset contains information about different cars and their specifications, including dimensions, engine characteristics, fuel system, horsepower, and brand information.

### Target Variable

* Price

---

## Data Preprocessing

The following preprocessing steps were performed:

* Data Cleaning
* Feature Engineering
* Handling Categorical Variables
* One-Hot Encoding
* Train-Test Split
* Feature Scaling using StandardScaler

---

## Models Implemented

### Linear Regression

A baseline regression model used to establish initial performance.

### Ridge Regression

A regularized regression model that applies L2 regularization.

### Lasso Regression

A regularized regression model that applies L1 regularization and performs feature selection.

---

## Hyperparameter Tuning

GridSearchCV was applied to Lasso Regression to identify the optimal alpha value.

### Best Alpha Value

```text
alpha = 10
```

---

## Model Performance

| Model                  | MSE         | R² Score |
| ---------------------- | ----------- | -------- |
| Linear Regression      | 8066356.70  | 0.8978   |
| Ridge Regression       | 9288532.46  | 0.8823   |
| Lasso Regression       | 7613286.95  | 0.9036   |
| Tuned Lasso Regression | 10016921.83 | 0.8731   |

---

## Residual Analysis

Residual analysis was performed to evaluate model prediction errors.

### Observations

* Residuals were centered around zero.
* The residual plot showed a reasonably random distribution.
* The residual distribution was approximately bell-shaped.
* A slight right skew indicated the presence of a few larger prediction errors.

These observations suggest that the model captured the underlying relationship reasonably well.

---

## Key Findings

* Vehicle dimensions and engine-related features significantly influenced car prices.
* Brand information played an important role in prediction performance.
* Lasso Regression automatically reduced the impact of less important features.
* Hyperparameter tuning did not improve performance beyond the default Lasso model.

---

## Final Conclusion

Among all the evaluated models, Lasso Regression achieved the best performance with the highest R² Score and the lowest Mean Squared Error.

### Final Model Selected

**Lasso Regression**

### Final Performance

* R² Score: **0.9036**
* MSE: **7,613,286.95**

The results indicate that Lasso Regression is the most suitable model for predicting car prices in this dataset.
