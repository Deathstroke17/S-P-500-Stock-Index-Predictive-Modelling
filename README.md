📈 S&P 500 Stock Prediction
📌 Project Overview

This project provides a comprehensive framework for forecasting S&P 500 movements by leveraging both traditional econometric models and modern machine learning techniques.
The approach integrates global market indices, volatility modeling, and Monte Carlo simulations to achieve robust predictive performance and risk assessment.

Key highlights:

SARIMAX with AutoARIMA optimization achieved 98.53% accuracy

LSTM (deep learning) achieved 98.91% accuracy

Ensemble of methods ensures robustness and interpretability

📂 Features Implemented

Data Acquisition: Automated pipeline using Yahoo Finance (yfinance)

Preprocessing: Missing value handling, alignment of trading calendars, feature engineering

Exploratory Analysis: Stationarity tests, volatility clustering, correlation analysis

Models:

Simple & Multiple Linear Regression (SLR, MLR)

SARIMAX with AutoARIMA optimization

EGARCH (volatility modeling)

Monte Carlo simulations for risk quantification

Performance Metrics: Accuracy, MAPE, RMSE, R², Directional Accuracy

Risk Assessment: Value at Risk (VaR), Maximum Drawdown, Sharpe Ratio

⚙️ Requirements

Install the required Python libraries before running the notebook/script:

pip install numpy pandas matplotlib seaborn yfinance scikit-learn statsmodels pmdarima arch

🚀 How to Run

Clone this repository or download the .ipynb file.

Open in Jupyter Notebook / JupyterLab.

Run cells step by step:

Data acquisition

Preprocessing & feature engineering

Model implementation (SLR, MLR, SARIMAX, EGARCH)

Monte Carlo simulation for risk analysis

Review performance metrics and risk insights.

📊 Results
Model	Accuracy	MAPE	RMSE	R²	Directional Accuracy
SLR	89.23%	10.77%	145.82	0.894	76.32%
MLR	94.56%	5.44%	98.45	0.946	82.18%
SARIMAX	98.53%	1.47%	43.21	0.985	94.67%
LSTM	98.91%	-	-	-	-

The SARIMAX model performed exceptionally well due to exogenous variables and seasonal components, while LSTM provided slightly higher accuracy using deep learning.

🔮 Future Enhancements

Extend to multi-asset portfolios (stocks, bonds, commodities, crypto)

Add real-time data ingestion for live prediction

Enhance deep learning (LSTM/GRU/Transformers) with hyperparameter tuning

Develop a dashboard (Power BI / Streamlit) for interactive risk monitoring

👨‍💻 Author

Kartik Singh
Third-year Economics Undergraduate | Quantitative Finance & Data Science Enthusiast
