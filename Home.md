# Tesla Stock Predictor and Backtester Wiki

Welcome to the Tesla-Stock-Predictor-and-Backtester wiki!

This wiki provides comprehensive documentation, guides, and resources for using, understanding, and contributing to the Tesla Stock Predictor and Backtester project.

---

## 📚 Table of Contents

- [Project Overview](#project-overview)
- [Getting Started](#getting-started)
- [Feature Engineering](#feature-engineering)
- [Model Architecture](#model-architecture)
- [Backtesting Logic](#backtesting-logic)
- [Reproducibility & Caching](#reproducibility--caching)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Changelog](#changelog)
- [References & Links](#references--links)

---

## Project Overview

**Tesla Stock Predictor and Backtester** is a machine learning pipeline for predicting TSLA stock movements using an ensemble of Random Forest, Decision Tree, and LightGBM models. The system emphasizes robust backtesting, realistic trading logic, and reproducibility.

---

## Getting Started

- **Installation:** Step-by-step instructions for setting up your environment and installing dependencies.
- **API Key Setup:** How to configure your Polygon.io API key.
- **Running the Pipeline:** Example commands to fetch data, engineer features, train models, and run backtests.

---

## Feature Engineering

- Detailed descriptions of all engineered features, including technical indicators, lags, volatility, and custom interactions.
- Explanation of how data leakage is prevented.

---

## Model Architecture

- Overview of the models used (Random Forest, Decision Tree, LightGBM).
- Details on the ensemble method and Optuna optimization.
- Explanation of training, validation, and test split logic.

---

## Backtesting Logic

- How trades are simulated using daily data.
- Stop-loss and take-profit logic.
- Handling of transaction costs and trade logging.

---

## Reproducibility & Caching

- How data hash tracking and snapshotting work.
- Cache file locations and how to clear them for retraining.
- Steps to ensure fully reproducible results.

---

## Troubleshooting & FAQ

- Solutions to common issues (API errors, data problems, model errors).
- Debugging tips and best practices.

---

## Changelog

- Major technical changes and updates to the project.

---

## References & Links

- [README](../blob/main/README.md): Quickstart and project overview
- [DOCUMENTATION](../blob/main/DOCUMENTATION.md): Technical details and advanced usage
- [STORY](../blob/main/STORY.md): Development journey and debugging narrative
- [Polygon.io](https://polygon.io/): Data provider
- [scikit-learn](https://scikit-learn.org/), [lightgbm](https://lightgbm.readthedocs.io/): ML libraries

---

Feel free to explore the sections above for more detailed information, and contribute to the wiki to help improve the project!
