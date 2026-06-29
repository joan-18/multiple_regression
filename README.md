# Multiple Linear Regression – Multi-Channel Marketing Analysis

## Project Overview

This project demonstrates the implementation of a **Multiple Linear Regression (MLR)** model using Python to analyze the impact of multiple advertising channels on product sales. Unlike Simple Linear Regression, which examines the relationship between one predictor and a response variable, Multiple Linear Regression evaluates the combined influence of several independent variables on a single dependent variable.

The analysis uses advertising expenditures across three marketing channels—**TV**, **Radio**, and **Social Media**—to predict **Sales**. The project follows a complete data science workflow, including data exploration, multicollinearity assessment, model building, regression diagnostics, and interpretation of business insights.

The goal is to identify which advertising channels contribute significantly to sales performance and provide evidence-based recommendations for marketing budget allocation.

---

# Objectives

The objectives of this project are to:

* Load and explore the marketing dataset.
* Perform exploratory data analysis (EDA).
* Detect missing values and prepare the dataset.
* Examine relationships among variables using correlation analysis.
* Assess multicollinearity using both a correlation matrix and Variance Inflation Factor (VIF).
* Build a Multiple Linear Regression model using **statsmodels**.
* Evaluate the statistical significance of each predictor.
* Assess overall model performance using R-squared and Adjusted R-squared.
* Validate regression assumptions through residual diagnostic plots.
* Interpret regression coefficients in a business context.
* Recommend the most effective marketing channels based on statistical evidence.

---

# Dataset Description

The dataset contains advertising expenditures across multiple marketing channels and the resulting sales.

Typical variables include:

| Variable     | Description                                       |
| ------------ | ------------------------------------------------- |
| TV           | Advertising expenditure on television campaigns   |
| Radio        | Advertising expenditure on radio campaigns        |
| Social_Media | Advertising expenditure on social media platforms |
| Sales        | Product sales (target variable)                   |

---

# Technologies Used

* Python 3.x
* Jupyter Notebook
* pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* statsmodels

---

# Project Structure

```
Multiple-Linear-Regression-Marketing-Analysis/

│
├── multiple_regression_analysis.ipynb
├── marketing.csv
├── README.md
└── requirements.txt   (optional)
```

---

# Installation and Setup

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Multiple-Linear-Regression-Marketing-Analysis.git
```

Navigate into the project folder:

```bash
cd Multiple-Linear-Regression-Marketing-Analysis
```

---

## 2. Create a Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv
```

Activate the environment:

```bash
venv\Scripts\activate
```

### macOS/Linux

```bash
python3 -m venv venv
```

Activate:

```bash
source venv/bin/activate
```

---

## 3. Install Required Packages

Install all required libraries using pip:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels notebook
```

Or install from a requirements file (if provided):

```bash
pip install -r requirements.txt
```

---

## 4. Launch Jupyter Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
multiple_regression_analysis.ipynb
```

Run all notebook cells from top to bottom.

---

# Required Python Libraries

```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

import statsmodels.api as sm
from statsmodels.stats.outliers_influence import variance_inflation_factor

from scipy.stats import shapiro
```

---

# Project Workflow

The notebook follows the following workflow:

## 1. Data Loading

* Import dataset
* Preview records
* Inspect data types
* Generate descriptive statistics

---

## 2. Data Cleaning

* Check for missing values
* Remove or handle missing observations
* Verify data integrity

---

## 3. Exploratory Data Analysis

* Correlation matrix
* Pair plots
* Distribution inspection
* Variable relationships

---

## 4. Multicollinearity Analysis

To ensure predictors are not highly correlated, the project computes:

* Correlation Matrix
* Variance Inflation Factor (VIF)

This helps determine whether predictor variables should remain in the regression model.

---

## 5. Multiple Linear Regression

The model predicts Sales using:

```
Sales = β₀ + β₁(TV) + β₂(Radio) + β₃(Social Media)
```

The model is built using the Ordinary Least Squares (OLS) implementation from **statsmodels**.

---

## 6. Model Evaluation

The fitted model is evaluated using:

* R-squared
* Adjusted R-squared
* F-statistic
* Coefficient estimates
* Standard errors
* t-statistics
* p-values
* Confidence intervals

---

## 7. Diagnostic Analysis

Regression assumptions are evaluated using:

### Residual vs Predicted Plot

Used to assess:

* Linearity
* Homoscedasticity

---

### Histogram of Residuals

Evaluates whether residuals appear approximately normally distributed.

---

### Q-Q Plot

Checks whether residuals follow a normal distribution.

---

### Shapiro-Wilk Test

Provides a statistical test for residual normality.

---

# Business Interpretation

The regression coefficients quantify the expected change in Sales associated with a one-unit increase in each advertising channel while holding all other channels constant.

Example interpretation:

> Holding Radio and Social Media spending constant, every additional $1,000 invested in TV advertising is associated with an estimated increase of **X** units in Sales.

Similarly:

* Positive coefficients indicate an increase in Sales.
* Negative coefficients indicate a decrease in Sales.
* Predictors with p-values less than 0.05 are considered statistically significant.

---

# Key Findings

The analysis enables marketers to:

* Identify statistically significant advertising channels.
* Detect redundant predictors caused by multicollinearity.
* Understand the individual contribution of each marketing channel.
* Allocate advertising budgets more efficiently.
* Make evidence-based marketing decisions supported by statistical analysis.

---

# Expected Outputs

Running the notebook will produce:

* Dataset summary
* Correlation heatmap
* Pair plots
* VIF table
* Multiple Linear Regression summary
* Residual plots
* Histogram of residuals
* Q-Q plot
* Shapiro-Wilk normality test
* Business interpretation of coefficients
* Marketing budget recommendation

---

# Future Improvements

Potential extensions of this project include:

* Feature engineering
* Interaction effects among predictors
* Polynomial regression
* Cross-validation
* Ridge Regression
* Lasso Regression
* Elastic Net Regression
* Model comparison using machine learning algorithms

---

# Conclusion

This project demonstrates the practical application of Multiple Linear Regression for marketing analytics. By combining exploratory data analysis, multicollinearity diagnostics, statistical modeling, and residual analysis, the notebook provides a comprehensive framework for understanding how multiple advertising channels influence sales performance. The resulting insights can help organizations prioritize marketing investments, improve return on advertising spend, and make informed, data-driven business decisions.

---

# License

This project is intended for educational and learning purposes.
#   m u l t i p l e _ r e g r e s s i o n  
 