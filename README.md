# Stock Price Prediction

Stock market learning project with:

1. `stock_pred.py` for training an LSTM model on TATA NSE data.
2. `stock_app.py` for a Dash dashboard that shows historical and predicted prices.
3. `datasetsandcodefilesstockmarketprediction/` for dataset and notebook files.

## Setup

```bash
pip install -r requirements.txt
```

## Run

1. Train model:

```bash
python stock_pred.py
```

2. Start dashboard:

```bash
python stock_app.py
```

## Notes

- This is a learning project and currently expects data files in project-relative paths.
- The trained model is saved as `saved_model.h5`.
