# Customer Lifetime Value Prediction

## Project Overview

This project uses machine learning to predict customer lifetime value based on customer spending, purchase frequency, engagement, tenure, and behavioral characteristics.

The objective is to identify high-value customers and provide data-driven recommendations for customer retention and marketing strategy.

## Objectives

- Analyze customer purchasing behavior
- Explore factors affecting customer lifetime value
- Engineer customer-level features
- Build regression models
- Compare Random Forest and Gradient Boosting
- Evaluate prediction performance
- Identify high-value customers
- Identify potentially at-risk valuable customers

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## Machine Learning

The project treats Customer Lifetime Value as a regression problem.

Models used:

1. Random Forest Regressor
2. Gradient Boosting Regressor

Evaluation metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Features

The model uses:

- Age
- Tenure
- Monthly Spend
- Purchase Frequency
- Average Order Value
- Support Tickets
- Discount Usage
- Website Visits
- Email Engagement
- Recency
- Mobile Usage
- Annual Spend
- Purchase Intensity
- Engagement Score

## Business Analysis

The project identifies:

- Average customer lifetime value
- High-value customers
- Customer value by membership level
- Customer value by tenure
- Factors influencing CLV
- High-spending customers with long purchase recency

## Outputs

The notebook generates:

- `customer_lifetime_value_analysis.csv`
- `high_value_customers.csv`

## Business Applications

Customer lifetime value predictions can support:

- Marketing budget allocation
- Customer retention
- Loyalty programs
- Personalized offers
- Customer prioritization
- Revenue forecasting

## Future Improvements

- Train on real transaction data
- Add historical purchase sequences
- Predict customer churn alongside CLV
- Add XGBoost and LightGBM
- Deploy the model as an API
- Build a Power BI customer-value dashboard
- Store customer data in PostgreSQL
- Automate model retraining

