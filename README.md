🧠 Advanced Time Series Forecasting using State-Space Models and Kalman Filtering

This project demonstrates advanced time-series forecasting using a State Space Model (SSM) and a custom-implemented Kalman Filter, along with comparison against classical baseline forecasting methods.

📌 Overview

Time-series forecasting is critical in fields such as finance, energy, sales, and supply chain. Classical statistical models struggle with unobserved latent states such as trends and system dynamics.

This project implements:

A Local Linear Trend State Space Model

Kalman Filter (custom implementation in NumPy)

Multi-step forecasting

Model comparison against baseline

Forecast visualizations

Performance analysis

All filtering, prediction, and update steps are coded from scratch, satisfying the project requirement.

🚀 Features

✔ Fully custom Kalman Filter implementation
✔ No black-box statsmodels Kalman API
✔ Local Linear Trend state formulation
✔ Parameterized process & observation noise
✔ Train/test forecasting
✔ Comparison using RMSE/MAE/MAPE
✔ Automatic plots
✔ Clean code ready for deployment

📂 Methodology
🧩 Model Structure

State vector

x_t = [level_t, trend_t]^T


State equation

x_t = A x_(t-1) + w_t


Observation

y_t = H x_t + v_t


Matrices

A = [[1 1],
     [0 1]]

H = [[1 0]]


Process Noise Q
Observation Noise R

⚙ Algorithms
Implemented:

State prediction

Error covariance propagation

Innovation

Kalman Gain computation

Measurement update

Multi-step test forecasting

All implemented manually in Python.

📊 Evaluation Metrics

RMSE

MAE

MAPE

These metrics are calculated on held-out test data and compared against:

Exponential Smoothing Baseline

🧪 Dataset

Any univariate time-series can be used such as:

Airline Passengers

Stock Prices

Energy Demand

Example used here:

AirPassengers.csv


Columns:

Month

Passengers

🧱 Project Structure
.
├── air_passengers.csv
├── scripts
│   └── main.py
├── results_comparison.csv
└── README.md

🖥 Run
python scripts/main.py

🔍 Results Summary

The project compares forecasting performance of:

Custom Kalman Filter

Exponential Smoothing baseline

Typical results show Kalman Filter provides smoother long-term estimation and improved RMSE and MAE.

📈 Visual Output

Kalman filtered level estimation

Test forecasting curve

Baseline comparison

All automatically plotted during execution.

💡 Key Insights

Kalman Filtering is suitable for systems with latent components

SSM allows modelling trend + structural change

Estimation accuracy improves with measurement noise modelling

🧾 Requirements
numpy
pandas
matplotlib
scikit-learn
statsmodels
