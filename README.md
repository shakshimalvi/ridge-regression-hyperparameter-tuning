# ridge-regression-hyperparameter-tuning

## Project Overview

This project demonstrates the concepts of Underfitting, Overfitting, and Regularization using Ridge Regression. The objective is to understand how model complexity affects performance and how Ridge Regression helps improve generalization by reducing coefficient magnitudes.

## Problem Statement

Machine Learning models often face two major challenges:

* **Underfitting**: Model is too simple and fails to capture patterns in the data.
* **Overfitting**: Model memorizes training data and performs poorly on unseen data.

To address overfitting, Ridge Regression introduces L2 Regularization, which penalizes large coefficient values.

## Dataset Features

The dataset contains the following features:

* House_Size
* Bedrooms
* Bathrooms
* Age
* Distance_City
* Parking

### Target Variable

* Price

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn

## Project Workflow

1. Data Preparation
2. Train-Test Split
3. Linear Regression Model
4. Ridge Regression Model
5. Hyperparameter Tuning using Alpha Values
6. Coefficient Comparison
7. Visualization and Analysis

## Models Implemented

### Linear Regression

Used as the baseline model to understand feature influence without regularization.

### Ridge Regression

Applied L2 Regularization to shrink coefficient values and reduce overfitting.

## Hyperparameter Tuning

Tested multiple alpha values:

```python
alphas = [0.01, 0.1, 1, 10, 100]
```

The performance of each model was evaluated using the R² Score.

## Visualizations

### Coefficient Comparison

Compared Linear Regression coefficients with Ridge Regression coefficients.

### Alpha vs Coefficient Analysis

Observed how increasing alpha values gradually shrink coefficient magnitudes.

### Actual vs Predicted Values

Visualized model prediction performance.
<img width="1120" height="684" alt="Screenshot 2026-06-04 180756" src="https://github.com/user-attachments/assets/7159c738-bf19-4ab7-8798-a1d28e7dc5f9" />
<img width="1105" height="677" alt="Screenshot 2026-06-04 180746" src="https://github.com/user-attachments/assets/e26bf344-2d07-48fa-bc6b-9915cc69d8be" />



## Key Findings

* Linear Regression produced larger coefficient values.
* Ridge Regression successfully reduced coefficient magnitudes.
* Regularization improved model stability.
* Increasing alpha increased regularization strength.
* Ridge Regression helped control overfitting and improved generalization.

## Results

| Feature       | Linear Coefficient | Ridge Coefficient |

| ------------- | -----------------: | ----------------: |
| House_Size    |             313.41 |            361.04 |
| Bedrooms      |            5217.71 |          -1173.51 |
| Bathrooms     |           16846.86 |           -199.14 |
| Age           |           10806.14 |           3820.92 |
| Distance_City |          -14863.94 |           1319.88 |
| Parking       |          -48282.27 |          -3907.98 |

## Conclusion

Ridge Regression effectively reduced coefficient inflation and controlled model complexity. By applying L2 Regularization, the model became more robust and less prone to overfitting, making it a better choice for datasets with highly influential or correlated features.

## Author

Shakshi Malvi

Aspiring Data Scientist | Python Developer | Machine Learning Enthusiast
