# Multiple Linear Regression: Marketing Spend Analysis

This repository contains a structured, end-to-end data science project utilizing **Multiple Linear Regression (OLS)** to analyze and model the relationship between different advertising channels (TV, Radio, Social Media, Influencer spend) and product **Sales**.

The project features a complete statistical pipeline: data preprocessing, dummy encoding, multicollinearity diagnostic checking (VIF), Ordinary Least Squares (OLS) modeling, visual residual assumption testing, and stakeholder-ready interpretation.

---

## 📈 Executive Summary

- **Overall Model Fit**: The Ordinary Least Squares (OLS) model achieves an **R-squared of 0.904** and an **Adjusted R-squared of 0.903**, meaning it explains **90.3%** of the variation in product Sales.
- **Statistical Significance**: The overall model is highly significant with an F-statistic p-value of **$1.82 \times 10^{-282}$**.
- **Core Drivers**: **TV advertising spend** is the single largest driver of sales performance, followed by **Radio spend**. **Social Media spend** and the selection of specific **Influencer categories** show no statistically significant relationship with Sales in this model.

---

## 📊 Dataset Description

The dataset (`marketing_sales_data.csv`) contains **572 rows** and **5 columns** representing marketing metrics:
- **TV**: Categorical indicator of TV marketing tier (`High`, `Medium`, `Low`).
- **Radio**: Continuous advertising spend on Radio spots.
- **Social Media**: Continuous advertising spend on Social Media platforms.
- **Influencer**: Categorical variable denoting influencer campaigns (`Mega`, `Macro`, `Micro`, `Nano`).
- **Sales**: Continuous revenue/sales outcome variable (target).

---

## ⚙️ Environment Setup

To run the analysis script or open the Jupyter notebook locally, clone this repository and install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy
```

---

## 🧠 Model Structure & Preprocessing

1. **Missing Data**: No missing values were present in this dataset. For future robustness, the pipeline includes a `df.dropna(inplace=True)` operation.
2. **Dummy Encoding**: Categorical features were converted to numeric values via dummy encoding (`pd.get_dummies(..., drop_first=True)`):
   - **TV Spend Baseline**: **High TV Spend** (coefficients for Low and Medium represent changes relative to High).
   - **Influencer Baseline**: **Macro Influencer** (coefficients represent changes relative to Macro).

---

## 🔬 Collinearity Diagnostics (VIF)

To rule out multicollinearity, we computed the **Variance Inflation Factor (VIF)** for all independent variables:

| Feature | VIF Value | Interpretation |
| :--- | :---: | :--- |
| **const** (Intercept) | 31.65 | Baseline intercept scale |
| **Radio** | 3.48 | Low Collinearity (Safe) |
| **Social Media** | 1.67 | Low Collinearity (Safe) |
| **TV_Low** | 4.08 | Low Collinearity (Safe) |
| **TV_Medium** | 2.23 | Low Collinearity (Safe) |
| **Influencer_Mega** | 1.59 | Low Collinearity (Safe) |
| **Influencer_Micro** | 1.62 | Low Collinearity (Safe) |
| **Influencer_Nano** | 1.63 | Low Collinearity (Safe) |

> [!NOTE]
> All predictors show VIF values well below the conservative threshold of **5.0**, confirming that multicollinearity is not an issue and ensuring stable coefficient estimates.

---

## 📐 OLS Regression Coefficients & Interpretations

The Multiple Linear Regression model yielded the following estimates:

| Term | Coefficient | Std Error | t-statistic | p-value | Significance | Interpretation (Stakeholder Ready) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **const** (Intercept) | **217.4784** | 6.584 | 33.031 | **0.000** | 🟢 High | Baseline Sales is **217.48 units** when TV is High, Influencer is Macro, and Radio/Social spend are 0. |
| **Radio** | **2.9735** | 0.235 | 12.644 | **0.000** | 🟢 High | **Highly Significant**. A 1-unit increase in Radio spend increases Sales by **2.97 units**, holding other factors constant. |
| **Social Media** | **-0.1391** | 0.676 | -0.206 | *0.837* | 🔴 None | **Not Significant**. No statistical evidence of a relationship between Social Media spend and Sales. |
| **TV_Low** | **-154.5736** | 4.949 | -31.231 | **0.000** | 🟢 High | **Highly Significant**. Switching from a High to Low TV tier reduces Sales by **154.57 units**, holding other factors constant. |
| **TV_Medium** | **-75.5947** | 3.647 | -20.726 | **0.000** | 🟢 High | **Highly Significant**. Switching from a High to Medium TV tier reduces Sales by **75.59 units**, holding other factors constant. |
| **Influencer_Mega** | **2.4948** | 3.462 | 0.721 | *0.471* | 🔴 None | **Not Significant**. Mega influencer performance does not significantly differ from Macro. |
| **Influencer_Micro** | **2.9391** | 3.378 | 0.870 | *0.385* | 🔴 None | **Not Significant**. Micro influencer performance does not significantly differ from Macro. |
| **Influencer_Nano** | **0.8015** | 3.346 | 0.240 | *0.811* | 🔴 None | **Not Significant**. Nano influencer performance does not significantly differ from Macro. |

---

## 🎨 Residual Diagnostics

Standard Ordinary Least Squares (OLS) assumptions were verified using the diagnostic plots below:

![Multiple Regression Residual Diagnostics](multiple_regression_diagnostics.png)

1. **Residuals vs Fitted (Top Left)**: Shows random scatter around the horizontal zero reference line, validating the **Linearity** assumption. There is no visible non-linear pattern.
2. **Normal Q-Q Plot (Top Right)**: Residuals lie closely along the theoretical 45-degree normal line, confirming the **Normality of errors** assumption.
3. **Scale-Location Plot (Bottom Left)**: The standardized residual spread remains roughly uniform across all fitted sales values, confirming **Homoscedasticity** (constant variance).
4. **Residual Histogram (Bottom Right)**: The histogram overlay closely matches the theoretical Normal PDF curve (red dashed line), confirming symmetric, normal error distributions.

---

## 🚀 Business Recommendations

1. **Prioritize TV Advertising**: Since TV spend tiers are the most powerful drivers (Low TV spend cuts Sales by 154 units; Medium cuts Sales by 75 units relative to High), maintaining or expanding the **High TV advertising spend** is critical to preserving peak sales numbers.
2. **Invest Heavily in Radio**: Radio spend displays a strong, statistically significant return on investment (+2.97 units of sales per unit of spend).
3. **Reallocate Social Media and Influencer Budgets**: Both Social Media spend and choice of Influencer tiers fail to show statistically significant effects on Sales in this model. Consider reallocating budget from these channels to Radio or TV to optimize overall marketing ROI.
