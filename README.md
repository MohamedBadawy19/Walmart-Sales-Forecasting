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
Models were evaluated using **Root Mean Squared Error (RMSE)** and **Mean Absolute Error (MAE)**.

| Model                  | RMSE (↓)        | MAE (↓)         |
|-------------------------|-----------------|-----------------|
| Linear Regression       | 2.91e-11        | 2.32e-11        |
| Random Forest Regressor | 2,034.18        | 602.16          |
| XGBoost Regressor       | 1,908.26        | 488.76          |

✅ *XGBoost performed best overall*, achieving the lowest RMSE and MAE.  
❌ Random Forest was slightly worse than XGBoost, but still strong.  
⚠️ Linear Regression showed extremely small error values — likely due to multicollinearity or data leakage in how features were prepared, meaning it may not generalize well.  

---

## 📊 Key Insights
- *Holidays and promotions* are strong drivers of sales spikes.  
- *Lag and moving average features* helped capture weekly sales trends.  
- *XGBoost outperformed other models*, but requires careful hyperparameter tuning.  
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
- Investigate **Linear Regression’s suspiciously low error** (likely caused by data leakage or overlapping features).  
- Hyperparameter tuning for Random Forest and XGBoost.  
- Trying *regularized linear models* (Ridge, Lasso, ElasticNet).  
- Time-series forecasting methods (Prophet, ARIMA, LSTM).  
- Building a *Streamlit/Flask app* for interactive sales prediction.  
