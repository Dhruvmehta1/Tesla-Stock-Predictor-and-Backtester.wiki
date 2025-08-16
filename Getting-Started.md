Getting Started

Welcome to the Tesla Stock Predictor and Backtester! This guide will walk you through setting up your environment, installing dependencies, configuring your API key, and running your first prediction or backtest.

---

## 1. Prerequisites

- **Python 3.x** (recommended: 3.8 or newer)
- **Git** (for cloning the repository)
- A [Polygon.io](https://polygon.io/) account and API key (for fetching TSLA stock data)

---

## 2. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/YourUsername/Tesla-Stock-Predictor-and-Backtester.git
cd Tesla-Stock-Predictor-and-Backtester
```

---

## 3. Install Dependencies

Install the required Python packages using pip:

```bash
pip install -r requirements.txt
```

If you use a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## 4. Set Up Your Polygon.io API Key

1. Sign up at [Polygon.io](https://polygon.io/) and obtain your API key.
2. Set the API key as an environment variable:

   **On macOS/Linux:**
   ```bash
   export POLYGON_API_KEY='your_api_key_here'
   ```

   **On Windows (Command Prompt):**
   ```cmd
   set POLYGON_API_KEY=your_api_key_here
   ```

   **On Windows (PowerShell):**
   ```powershell
   $env:POLYGON_API_KEY="your_api_key_here"
   ```

---

## 5. Running the Pipeline

To run the main pipeline and generate predictions/backtests, use:

```bash
python -m tesla_stock_predictor.main
```

- This will fetch data (if not cached), engineer features, train models, and run the backtest.
- Results and trade logs will be saved in the `debug/` directory.

---

## 6. Next Steps

- Explore the [Feature Engineering](Feature-Engineering) page to learn about the features used.
- Check out [Model Architecture](Model-Architecture) for technical details on the models and ensemble.
- See [Troubleshooting & FAQ](Troubleshooting-&-FAQ) if you encounter any issues.

---

If you have questions or run into problems, please open an issue or check the [Troubleshooting & FAQ](Troubleshooting-&-FAQ) page!