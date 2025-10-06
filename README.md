
# Stock Price Prediction using Machine Learning (Tesla TSLA)

This repository contains an editable Jupyter notebook that demonstrates how to predict a **buy/not-buy** signal for Tesla (TSLA) stock using machine learning classifiers. 

## Files
- `stock_price_prediction.ipynb` — Jupyter notebook (main file)
- `requirements.txt` — Python package requirements
- `best_model_joblib.pkl` — (generated after running the notebook) saved best model + scaler

## How to run
1. Clone the repository.
2. (Recommended) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux / macOS
   venv\\Scripts\\activate    # Windows
   ```
3. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `stock_price_prediction.ipynb` and run the cells.

## Notes & Improvements
- The notebook uses `yfinance` to fetch historical stock data. If you prefer to supply your own CSV (e.g., `Tesla.csv`), replace the download block with `pd.read_csv`.
- This is an educational demo for classification (predict next-day up/down). It is **not** financial advice.
- Suggested improvements are included in the notebook (hyperparameter tuning, time-series cross validation, technical indicators, deep learning models).

## License
MIT
