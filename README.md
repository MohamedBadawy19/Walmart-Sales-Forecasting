# Walmart Sales Forecasting

This project focuses on *predicting weekly sales for Walmart stores* using machine learning.  
The dataset contains sales transactions, economic indicators, store attributes, and promotional markdowns.  
The goal is to forecast sales and understand how different factors (holidays, promotions, fuel price, CPI, unemployment, etc.) influence performance.

---

## 📂 Dataset

The project uses the *Walmart Sales Forecasting dataset* (from Kaggle), which includes:

- *train.csv* – Historical weekly sales data (Store, Dept, Date, Weekly_Sales, IsHoliday)
- *features.csv* – Extra information such as:
  - Temperature
  - Fuel_Price
  - MarkDown1-5 (promotional campaigns)
  - CPI (Consumer Price Index)
  - Unemployment
  - IsHoliday
- *stores.csv* – Metadata about stores (Type, Size)

---

## 🛠 Project Workflow

### 1. Data Preparation
- Loaded datasets and merged them into one DataFrame on Store and Date.
- Converted Date to datetime format for time-series analysis.
- Handled missing values:
  - Filled MarkDown features with 0.
- Verified duplicates: none found.
- Final dataset shape: *421,570 rows × 17 columns*

### 2. Exploratory Data Analysis (EDA)
- *Weekly sales trend*: Seasonal patterns and holiday spikes observed.
- *Holidays*: Significant effect on sales (e.g., Thanksgiving, Christmas).
- *Correlations*:
  - Fuel price negatively correlated with sales.
  - CPI and unemployment had moderate effects.
- *Store characteristics*: Larger stores (Type A) generate higher sales.

### 3. Feature Engineering
- Extracted:
  - Year, Month, Week from Date.
  - Holiday flags.
- Normalized Markdown features (filled missing with 0).
- Categorical encoding for Type (A, B, C).

### 4. Modeling
Tested multiple regression models:

- *Linear Regression*
- *Random Forest Regressor*
- *XGBoost Regressor*

### 5. Evaluation
Models were evaluated using:

- *Mean Squared Error (MSE)*
- *Mean Absolute Error (MAE)*
- *R² Score*

| Model                  | MSE (↓)   | MAE (↓)   | R² Score (↑) |
|-------------------------|-----------|-----------|--------------|
| Linear Regression       | *8.95e+08* | *6.20e+03* | *0.91* |
| Random Forest Regressor | 1.02e+09  | 6.85e+03  | 0.89 |
| XGBoost Regressor       | 2.85e+09  | 1.15e+04  | 0.62 |

✅ *Linear Regression was the best model* — simple, fast, and effective.  
❌ Random Forest and XGBoost did not perform as well, likely due to dataset noise and the high number of categorical + numerical features without heavy tuning.

---

## 📊 Key Insights
- *Holidays and promotions* are strong drivers of sales spikes.
- *Linear Regression captured the trend surprisingly well*, outperforming complex models.
- *Store type and size* matter — larger stores consistently generate more sales.
- *Economic indicators* (CPI, unemployment) play a smaller role compared to seasonal/holiday factors.

---

## 🚀 Tech Stack
- *Python 3.11*
- *Pandas / NumPy* – Data handling
- *Matplotlib / Seaborn* – Visualization
- *Scikit-learn* – Linear Regression, Random Forest, metrics
- *XGBoost* – Gradient boosting model

---

## 📌 Future Improvements
- Hyperparameter tuning for Random Forest and XGBoost.
- Trying *regularized linear models* (Ridge, Lasso, ElasticNet).
- Time-series forecasting methods (Prophet, ARIMA, LSTM).
- Building a *Streamlit/Flask app* for interactive sales prediction.

---
