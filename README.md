# 📈 StockVision

**Stock Market Analysis and Price Prediction using Machine Learning**

An interactive, browser-based dashboard that turns stock time-series data into trends, technical indicators and a transparent linear regression forecast. Built as the Alternative Assessment Tool (AAT) Lab for **Data Analytics and Visualization (24AM5PDAV)** at B.M.S. College of Engineering, Bengaluru.

🔗 **Live demo:** https://praneethnandan.github.io/StockVision-DAV-AAT/

---

## Features

- **Stock explorer:** choose RELIANCE, TCS, INFY or HDFCBANK, and view the latest 30, 90, 365 or all sessions.
- **Summary statistics:** latest close, session change, period high and low.
- **Technical indicators:** 20-session simple moving average (SMA), 14-session RSI and daily return volatility.
- **Charts:** price line with SMA, trading volume bars, and a normalized comparison of all companies (indexed to 100).
- **ML forecast:** ordinary least squares regression on closing price vs. session index, with 7, 14 or 30 session forecasts.
- **Evaluation:** chronological 80/20 holdout with MAE and RMSE.
- **Import and export:** load your own CSV and download the forecast as CSV.
- **Accessible by design:** responsive layout, keyboard navigation, light and dark themes, and reduced-motion support.

## How it works

1. **Collect:** built-in synthetic data or a user-supplied CSV.
2. **Validate:** real YYYY-MM-DD dates, finite positive prices, non-negative optional volume.
3. **Clean:** deduplicate by date (later rows win) and sort chronologically.
4. **Select:** stock and period.
5. **Model:** SMA, RSI, volatility and regression.
6. **Visualize:** SVG charts, error metrics and forecast table.

Everything runs in the browser with plain **HTML, CSS, JavaScript and SVG**. No server, database, build step or external libraries are needed.

## Dataset

The built-in data is **synthetic**: 372 weekday records per company (1 Jan 2024 to 3 Jun 2025), generated deterministically. It is not exchange-verified market history.

To use your own data, upload a CSV with a header row (at least 10 unique dates):

```csv
Date,Close,Volume
2024-01-01,1300.00,1200000
2024-01-02,1315.50,950000
2024-01-03,1308.25,1100000
```

`Date` and `Close` are required. `Volume` is optional.

## Run locally

```bash
git clone https://github.com/praneethnandan/StockVision-DAV-AAT.git
cd StockVision-DAV-AAT
```

Then open `index.html` in any modern browser.

## Project structure

```
StockVision-DAV-AAT/
├── index.html   # the complete application (HTML, CSS, JS)
└── README.md
```

## Limitations

- Results use synthetic data and the assumptions of linear regression, so they do not show accuracy on real markets.
- No live market feeds, news, corporate actions or exchange holidays are modelled.
- The CSV parser handles simple comma-separated files only.
- **Educational prototype. Not financial advice.**

## Future work

Verified adjusted historical data, exchange calendars, walk-forward evaluation, baseline model comparisons, uncertainty estimates and advanced time-series models.

## Author

**Praneeth Nandan R** (1BF24AI136)
B.Tech, Artificial Intelligence and Machine Learning, B.M.S. College of Engineering
Faculty in-charge: Prof. Nida Mohammadi · Academic year 2026–2027
