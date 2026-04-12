# 📊 FUTURE_ML_01  
## Sales Forecasting using Machine Learning with Time-Series Analysis and Visualization  

---

## 📌 Project Overview  
This project predicts future sales using historical business data.  
It applies time-series analysis and machine learning techniques to identify patterns and forecast future sales trends.

---

## 🎯 Objective  
The main objective of this project is to build a predictive model that helps businesses estimate future sales and make better decisions.

---

## 📂 Dataset  
The dataset contains the following features:
- Order Date  
- Sales  
- Profit  
- Customer details  

---

## ⚙️ Methodology  

The following steps were performed:

1. Data Cleaning  
   - Removed unwanted spaces in column names  
   - Converted date column into datetime format  

2. Data Aggregation  
   - Grouped data by Order Date  
   - Calculated total daily sales  

3. Data Smoothing  
   - Applied 7-day moving average to reduce noise  

4. Feature Engineering  
   - Created a numerical "Day" feature for modeling  

5. Model Training  
   - Used Linear Regression model  

6. Forecasting  
   - Predicted sales for the next 30 days  

---

## 📈 Output  

The model successfully forecasts future sales trends.

### 🔹 Forecast Visualization  
![Output](output.png)

---

## 🛠️ Tools & Technologies  

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## 📊 Model Insight  

The model captures the general trend in sales data and provides a simple yet effective way to forecast future demand.

---

## 💡 Business Insight  

Sales forecasting helps businesses:
- Plan inventory efficiently  
- Manage demand  
- Make informed decisions  

---

## 🚀 Future Scope  

- Implement advanced models like ARIMA or LSTM  
- Improve prediction accuracy  
- Add real-time forecasting system  

---

## 📌 Conclusion  

This project demonstrates how machine learning can be used to analyze historical sales data and predict future trends effectively.

---
