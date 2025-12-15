📈 Walmart Sales Forecasting App

A time series forecasting web application built using Facebook Prophet and Streamlit to predict future Walmart sales based on historical data.
The app allows users to upload their own sales data, visualize trends, generate forecasts, evaluate model performance, and download predictions.

🚀 Features
📂 Upload custom CSV sales data
🔁 Automatic time series preprocessing
🔮 Forecast future sales (Daily / Weekly / Monthly)
📊 Interactive visualizations (Plotly)
📈 Trend & seasonality decomposition
📉 Model evaluation using cross-validation
📥 Download forecast results as CSV
🖥️ User-friendly Streamlit web interface

🛠️ Tech Stack
Python
Pandas
Facebook Prophet
Matplotlib
Plotly
Streamlit

🧠 Forecasting Model
Uses Facebook Prophet, a robust additive time-series model

Automatically detects:
Trend
Seasonality
Holiday effects (if added)
Supports flexible forecasting horizons

📈 Model Evaluation
The model is evaluated using time-series cross-validation:
Initial window: 365 days
Period: 180 days
Forecast horizon: 60 days

Performance Metrics:
MAE
RMSE
MAPE
Coverage
MAPE is visualized over different horizons to assess accuracy.

📥 Output
Forecasted values with confidence intervals:
yhat
yhat_lower
yhat_upper
Downloadable forecast CSV
Interactive charts and performance metrics

🔮 Future Enhancements:
📆 Holiday & event-based forecasting
🏪 Store-wise forecasting
📊 Multiple model comparison (ARIMA, LSTM)
☁️ Cloud deployment (AWS / GCP)
📉 Automatic anomaly detection
