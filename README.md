# Bitcoin Weekly Price Forecasting: ARIMA vs ARIMAX

Forecasts the last 4 weeks of Bitcoin's weekly closing price with Auto ARIMA, then tests whether adding a Bitcoin search-interest index (`search_index`) as an exogenous variable improves the forecast.

![ARIMA vs ARIMAX on the 4 test weeks](images/arima_vs_arimax.png)

## What I did

1. **Prepared the data:** parsed dates, set a weekly frequency, checked for gaps, duplicates and missing values (281 weeks, 2020-12-27 to 2026-05-10, none missing).
2. **Explored the series:** the price has a clear trend and high volatility (weekly change std about 7.9%), so it is not stationary and needs differencing.
3. **Fitted ARIMA with `pmdarima.auto_arima`** on the first 277 weeks, then forecast the last 4 weeks with a 95% confidence interval.
4. **Fitted ARIMAX** on the same training set with `search_index` as an exogenous variable, using the real test-week values to forecast.
5. **Compared both** with MAE (mean absolute error), AIC and a combined chart.

The split is chronological (no shuffling), and the notebook checks that each final model converged, refitting the same order with more iterations if it did not.

## Results

| Model | Order (p,d,q) | AIC | MAE (USD) |
|---|---|---|---|
| ARIMA | (2,1,2) | 5371.0 | 2,330 |
| ARIMAX | (2,1,2) | 5368.9 | 1,762 |

In this run ARIMAX's MAE is about 24% lower than ARIMA's. **I would not read that as proof that `search_index` helps:**

- The test set is only 4 weeks, so one unusual week moves the MAE a lot.
- The AIC difference is about 2 points, so the models are close to equivalent.
- **The result is sensitive to the environment.** Re-running on a different machine with different library versions, Auto ARIMA picked a different ARIMAX order, (3,1,2), and ARIMA came out ahead (MAE about 2,330 vs about 2,974). The notebook's conclusion is generated from the numbers of each run, so it stays consistent with its own outputs.
- ARIMAX needs `search_index` for the weeks being forecast. I used the real test-week values, which are not known in advance in practice, so the ARIMAX result is optimistic.

## Repo layout

```
.
├── bitcoin_arima_arimax_forecasting.ipynb   # full analysis, executed outputs included
├── data/README.md                           # expected data format (dataset not included)
├── images/                                  # charts used in this README
├── requirements.txt
└── README.md
```

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# put merged_data.csv in data/ (see data/README.md)
jupyter notebook bitcoin_arima_arimax_forecasting.ipynb
```

`numpy<2` is pinned because `pmdarima` can fail to import with NumPy 2.

Outputs in the notebook were produced with Python 3.13, pmdarima 2.1.1, statsmodels 0.15.0, numpy 1.26.4, pandas 3.0.5 and matplotlib 3.11.2.

## Tech

Python, pandas, pmdarima (Auto ARIMA), statsmodels, matplotlib, Jupyter.

> This is a modelling exercise, not investment advice.
