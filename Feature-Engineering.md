Feature Engineering

This page details all the engineered features used in the Tesla Stock Predictor and Backtester, how they are calculated, how feature selection is performed, and the steps taken to prevent data leakage.

---

## Table of Contents

- [Overview](#overview)
- [List of Engineered Features](#list-of-engineered-features)
  - [Moving Averages](#moving-averages)
  - [Bollinger Bands](#bollinger-bands)
  - [Supertrend](#supertrend)
  - [Lag Features](#lag-features)
  - [Volatility](#volatility)
  - [Custom Interactions](#custom-interactions)
- [How Features Are Calculated](#how-features-are-calculated)
- [Feature Selection](#feature-selection)
- [Preventing Data Leakage](#preventing-data-leakage)

---

## Overview

Feature engineering transforms raw stock data into meaningful signals for the machine learning models. All features are designed to use only information available up to the current day, ensuring no lookahead bias.

---

## List of Engineered Features

### Moving Averages

- **Simple Moving Average (SMA):**  
  Average of the closing price over a window (e.g., 5, 10, 20, 50 days).
  ```
  SMA_n = (Close_t-1 + Close_t-2 + ... + Close_t-n) / n
  ```
- **Exponential Moving Average (EMA):**  
  Weighted average that gives more importance to recent prices.

### Bollinger Bands

- **Upper Band:** SMA + (k × rolling standard deviation)
- **Lower Band:** SMA - (k × rolling standard deviation)
- **Squeeze Indicator:** Measures the width between bands to identify periods of low volatility.

### Supertrend

- Trend-following indicator based on ATR (Average True Range).
- Combines with time and support levels for richer signals.

### Lag Features

- Previous day’s close, volume, and returns.
- Example:  
  ```
  Lag_1_Close = Close price from previous day
  Lag_1_Return = (Close_t-1 - Close_t-2) / Close_t-2
  ```

### Volatility

- Rolling standard deviation of returns over a window (e.g., 10 days).
  ```
  Volatility_10 = std(Return_t-1, ..., Return_t-10)
  ```

### Custom Interactions

- Feature combinations such as Supertrend × time, Supertrend × support, etc.

---

## How Features Are Calculated

- All rolling calculations use the `.shift(1)` method to ensure only past data is used for each day’s feature.
- Example (in pandas):
  ```python
  df['SMA_10'] = df['Close'].shift(1).rolling(window=10).mean()
  df['Lag_1_Close'] = df['Close'].shift(1)
  df['Volatility_10'] = df['Return'].shift(1).rolling(window=10).std()
  ```
- Feature engineering scripts are located in the `features/` directory and cached in `features/features_cache.csv`.

---

## Feature Selection

Feature selection is the process of identifying and retaining the most relevant features for model training, which helps improve model performance and interpretability while reducing overfitting.

### How Feature Selection is Performed

- **Correlation Analysis:**  
  Highly correlated features are identified and redundant features may be dropped to avoid information overlap.
- **Feature Importance from Models:**  
  Tree-based models (Random Forest, Decision Tree, LightGBM) provide feature importance scores. Features with low importance may be removed in subsequent iterations.
- **Recursive Feature Elimination (RFE):**  
  Optionally, RFE or similar techniques can be used to iteratively remove the least important features based on model performance.
- **Domain Knowledge:**  
  Some features may be included or excluded based on financial/trading domain expertise.

### Implementation

- Feature selection is typically performed after feature engineering and before model training.
- The selected features are saved and used consistently across training, validation, and testing to ensure fair evaluation.
- Feature selection logic can be found in the relevant scripts in the `features/` or `models/` directory.

### Example (Pseudocode)

```python
from sklearn.ensemble import RandomForestClassifier

# Assume X is your feature matrix and y is your target
model = RandomForestClassifier()
model.fit(X, y)
importances = model.feature_importances_

# Select features above a certain importance threshold
selected_features = X.columns[importances > 0.01]
X_selected = X[selected_features]
```

### Best Practices

- Always perform feature selection using only the training data to avoid data leakage.
- Document which features were selected and why, especially if using domain knowledge.

---

## Preventing Data Leakage

- **No future data:** All features are calculated using only data available up to and including the previous day.
- **Rolling windows:** Always use `.shift(1)` before rolling calculations.
- **Chronological order:** Data is sorted by date before feature engineering.
- **Validation:** Backtesting and model validation are performed using strictly out-of-sample data.

---

If you want to add new features, update the scripts in the `features/` directory and ensure you follow the same anti-leakage and feature selection practices.