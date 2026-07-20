# 📈 NatGas Storage Pricing Model

> A quantitative approach to forecasting natural gas prices and optimizing storage contract valuations.

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Enabled-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-white.svg)](https://matplotlib.org/)

## 📖 Overview

Commodity trading relies heavily on accurate price predictions and strategic storage management. This project delivers a robust data science solution tailored for the energy sector. It combines **Time Series Forecasting** with **Financial Contract Valuation** to model future natural gas prices and estimate the net present value of storage contracts based on physical constraints.

## ✨ Key Features

*   **Predictive Modeling:** Utilizes a 4th-degree Polynomial Regression model to learn from historical natural gas prices and forecast future trends up to 12 months ahead.
*   **Dynamic Price Estimation:** Features an intuitive `estimate_gas_price(date)` utility that instantly retrieves the projected price of natural gas for any specified future date.
*   **Storage Contract Valuation Engine:** Simulates complex real-world storage strategies. It accounts for:
    *   Specific injection (buying) and withdrawal (selling) dates.
    *   Maximum injection and withdrawal flow rates.
    *   Total storage capacity limits.
    *   Monthly storage costs and carrying fees.
*   **Visual Analytics:** Generates clear, actionable visualizations comparing historical data against forecasted trends.

## 🛠️ Technology Stack

*   **Core:** Python
*   **Data Processing:** `pandas`, `numpy`
*   **Machine Learning:** `scikit-learn` (Polynomial Regression)
*   **Visualization:** `matplotlib`
*   **Algorithms:** Advanced state-tracking using `collections.defaultdict` for storage volume validation

## 🚀 How It Works

1.  **Data Ingestion:** Loads historical price data from `Nat_Gas.csv`.
2.  **Model Training:** Transforms dates into ordinal values and fits a robust polynomial regression model to capture seasonal pricing curves.
3.  **Forecasting & Visualization:** Generates a 12-month forward curve, overlaying predictions on top of historical baselines.
4.  **Financial Valuation:** Runs a storage contract simulation based on user-defined injection/withdrawal schedules and physical constraints, ultimately outputting the **Estimated Contract Value** in dollars.

---
*Built for quantitative analysis and energy commodity modeling.*
