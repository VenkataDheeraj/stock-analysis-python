# stock-analysis-python

End-to-end financial analysis of 5 S&P 500 stocks (2010–2024) using Python, Pandas, DuckDB, and Plotly — answering 7 business questions through SQL queries on DataFrames and interactive visualizations.

---

## Objective

Analyze the historical performance of AMZN, GOOG, META, MSFT, and TSLA across 
2010–2024 to answer the following questions:

1. Which stock had the highest average daily return?
2. Which stock was most volatile?
3. How did prices trend over 14 years?
4. What would a $1,000 investment be worth today?
5. When was trading most active?
6. What is the correlation between all 5 stocks?
7. How did the rolling Sharpe ratio evolve over time?

---

## Dataset

- **Source**: [Kaggle — S&P 500 Stocks (daily updated) by Larxel](https://www.kaggle.com/datasets/andrewmvd/sp500-stocks)
- **Tickers**: AMZN, GOOG, META, MSFT, TSLA
- **Period**: January 2010 – December 2024
- **Rows**: 18,114 (after cleaning)
- **Price column used**: Adj Close (adjusted for splits and dividends)

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas | Data loading, cleaning, feature engineering |
| DuckDB | SQL queries on DataFrames |
| Matplotlib / Seaborn | Static charts (bar, heatmap) |
| Plotly | Interactive time-series charts |
| Jupyter Notebook | Analysis environment and deliverable |

---

## Project Structure
```
stock-analysis-python/
├── data/
│   └── raw/
│       └── sp500_stocks.csv
├── analysis.ipynb
└── README.md
```

---

## Key Findings

- **TSLA** delivered the highest average daily return (0.218%), turning a $1,000 
  investment into $265,040 — 8x AMZN's $33,398 and 21x GOOG's $12,460.
- **TSLA** was also the most volatile (daily std 3.61%), roughly 1.4x META's 2.51%, 
  confirming its high returns came with proportionally high risk.
- **GOOG and MSFT** were the most correlated pair (0.64), while TSLA moved largely 
  independently (max correlation 0.35), making it the only true diversifier in the group.
- **Rolling Sharpe analysis** shows no stock sustained consistently positive 
  risk-adjusted returns — all five dipped sharply below zero during the COVID crash 
  of March 2020 before rebounding.

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/VenkataDheeraj/stock-analysis-python.git
cd stock-analysis-python
```

2. Install dependencies
```bash
pip install pandas numpy duckdb matplotlib seaborn plotly jupyter
```

3. Download the dataset from Kaggle and place it at `data/raw/sp500_stocks.csv`

4. Launch Jupyter and open the notebook
```bash
jupyter notebook analysis.ipynb
```

5. Run all cells top to bottom

---

## Related Projects

| Project | Tools | Description |
|---|---|---|
| [stock-analysis-excel](https://github.com/VenkataDheeraj/stock-analysis-excel) | Excel, Power Query, Pivot Tables | Same dataset, same 5 core questions answered in Excel — the starting point of this analysis series |