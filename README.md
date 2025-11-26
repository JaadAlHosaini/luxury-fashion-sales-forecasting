# Luxury Fashion Sales Forecasting (Machine Learning Project)

This project builds an end-to-end machine learning pipeline to forecast luxury fashion sales across multiple brands, countries, and sales channels. It simulates a real-world forecasting scenario similar to what luxury retail companies use for demand planning and business insights.

---

## Project Overview

Goal:  
Predict future units sold and revenue for luxury fashion products using machine learning models.

Objectives:  
- Generate a realistic synthetic dataset (50,000+ transactions)  
- Perform exploratory data analysis (EDA)  
- Engineer business and time-based features  
- Train multiple models (Linear Regression, Random Forest, XGBoost)  
- Evaluate performance using R², MAE, and RMSE  
- Forecast January 2024 sales and revenue  

---

## Dataset Description

The dataset is synthetic but designed to reflect realistic luxury retail behavior.

Features included:
- date  
- country (Saudi Arabia, United Arab Emirates, Qatar, Kuwait, Bahrain, Oman, Malaysia)  
- brand (Gucci, Dior, Chanel, YSL, Prada, Louis Vuitton)  
- category (Fashion, Beauty, Fragrance, Accessories)  
- sales_channel (Online or Store)  
- is_promo  
- marketing_spend  
- price  
- units_sold (target)  
- revenue  

The dataset is generated directly in the notebook and saved as `luxury_fashion_sales.csv`.

---

## Exploratory Data Analysis (EDA)

The analysis explores:
- Revenue trends over time  
- Revenue by country  
- Revenue by brand  
- Comparison of online vs store performance  
- Impact of promotions  
- Distribution of units sold  
- Correlation heatmap  

These visualizations provide insight into sales patterns and help guide feature engineering and model development.

---

## Feature Engineering

Advanced feature engineering significantly improved model performance.

Time-based features:
- year  
- month  
- day  
- day_of_week  
- week_of_year  
- is_weekend  
- holiday_season flag  

Business features:
- marketing_per_price ratio  
- price buckets  
- lag_1 (previous day's units sold)  
- rolling_7 (seven-day moving average of units sold)  

Categorical encoding:
- One-hot encoding for country, brand, category, and sales channel  

This resulted in a comprehensive feature set suitable for model training.

---

## Machine Learning Models

Three models were trained and compared:

Linear Regression  
- R² Score: approximately 0.46  
- MAE: approximately 1.54  
- RMSE: approximately 1.97  

Random Forest  
- R² Score: approximately 0.43  
- MAE: approximately 1.57  
- RMSE: approximately 2.00  

XGBoost  
- Performed similarly or slightly better depending on parameter tuning  

Visualizations included:
- Actual vs predicted plots  
- Feature importance (Random Forest and XGBoost)  
- Model performance comparison  

---

## Future Forecasting (January 2024)

Using the final XGBoost model, the notebook forecasts:

- Daily units sold  
- Daily revenue  
- Revenue by brand  
- Revenue by country  
- Revenue by channel (online vs store)  

This simulates a realistic forecasting scenario that can support budget planning, inventory allocation, and marketing strategy.

Example insights include:
- Daily revenue peaks and lower-demand periods  
- Top-performing markets such as Saudi Arabia and the United Arab Emirates  
- Strong-performing luxury brands  
- Differences in performance between online and store channels  

---

## Key Learnings

- How to generate synthetic retail datasets based on realistic assumptions  
- How to build a complete end-to-end machine learning pipeline  
- How business features such as marketing, pricing, and seasonality affect model performance  
- The importance of lag and rolling features for forecasting problems  
- How machine learning can be applied to support retail decision-making  

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-Learn  
- XGBoost  
- Google Colab or Jupyter Notebook  

---

## How to Run the Project

1. Open the notebook (`.ipynb`) in Google Colab or Jupyter Notebook.  
2. Run the dataset generation cell (this will create the CSV file).  
3. Execute all notebook cells in order:
   - Load the dataset  
   - Perform EDA  
   - Run feature engineering  
   - Train and evaluate models  
   - Run future forecasting steps  

---

## Future Enhancements

- Hyperparameter tuning for XGBoost  
- Explore ARIMA or Prophet for time-series forecasting  
- Develop a Streamlit or Dash dashboard for interactive visualization  
- Integrate business performance KPIs  
- Train separate forecasting models per brand or country  

---

