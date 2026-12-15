# Sales Prediction Using Python (Advertising ROI Modeling)

A supervised regression project built during my Data Science Internship at **CodeAlpha**, forecasting product sales from TV, Radio, and Newspaper advertising budgets using **Scikit-Learn**.

## Tech Stack
- **Python 3**
- **NumPy, Pandas & Scikit-Learn** (`train_test_split`, `LinearRegression`, `RandomForestRegressor`, `r2_score`, `root_mean_squared_error`)
- **Matplotlib** (multi-channel correlation scatter plots and actual vs. predicted diagnostics)
- **Google Colab**

## Results Summary
- **Multiple Linear Regression:** **$R^2 = 0.9336$** (93.36% variance explained) | **RMSE:** **1.24k units**
- **Random Forest Regressor:** **$R^2 = 0.8884$** (88.84% variance explained) | **RMSE:** **1.61k units**
- **Key Insight:** Radio ($+0.1819\text{k}$ units per $\$1\text{k}$) and TV ($+0.0453\text{k}$ units per $\$1\text{k}$) drive measurable sales growth, while Newspaper spend contributes negligible marginal lift.
