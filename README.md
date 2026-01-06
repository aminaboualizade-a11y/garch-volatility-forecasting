# GARCH Volatility Forecasting & Forward-Looking VaR (AAPL)

This project uses a GARCH(1,1) model to estimate and forecast time-varying volatility in AAPL daily returns. The goal is to convert volatility forecasts into **forward-looking market risk metrics**, including 95% daily Value-at-Risk (VaR).

This work builds on prior time-series and risk modeling projects as part of my Quant / Risk Analyst learning path.

---

## 🎯 Objectives

- Model **time-varying volatility** using GARCH(1,1)
- Forecast volatility over the next 30 trading days
- Convert volatility forecasts → **95% VaR**
- Compare forward-looking VaR vs historical risk
- Interpret results for portfolio risk monitoring

---

## 📊 Key Results

| Metric | Value |
|--------|------|
| Historical Daily Volatility | **~1.82%** |
| Historical 95% VaR | **~–2.72%** |
| Forward-Looking 95% VaR | **~–2.09%** |

### Interpretation
The GARCH model indicates that expected downside risk is currently **lower than historical averages**, suggesting a **moderate / stable volatility regime**. This highlights how GARCH improves upon static risk measures by allowing volatility to evolve over time.

---

## 🧪 Methods

1. Compute daily returns from Adjusted Close prices  
2. Fit **GARCH(1,1)** to model conditional variance  
3. Forecast 30-day volatility  
4. Convert volatility → **95% VaR** using:  
   \[
   VaR = -1.65\sigma
   \]
5. Compare to historical distributions

---

## 📂 Project Structure

```
garch-volatility-forecasting/
│
├── data/
│   ├── aapl_prices.csv
│   ├── aapl_returns.csv
│   ├── garch_conditional_volatility.csv
│   ├── garch_volatility_forecast.csv
│   └── garch_forward_var_95.csv
│
├── notebooks/
│   └── 01_garch_volatility.ipynb
│
├── outputs/
├── venv/
└── README.md
```

---

## 🛠 Tools

- Python
- pandas / numpy
- matplotlib
- **arch**
- statsmodels
- Jupyter Notebook

---

## 📌 Learning Takeaways

- Volatility is **time-varying and mean-reverting**
- Markets show **volatility clustering**
- Forward-looking risk ≠ historical risk
- GARCH supports **risk regime monitoring**

---

## 👤 Author

Amin Abooalizadeh — Aspiring Quant / Risk Analyst (Toronto)

