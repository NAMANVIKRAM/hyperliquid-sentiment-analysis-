# Hyperliquid Trader Behavior vs Market Sentiment

Analyzing how Bitcoin Fear & Greed sentiment regimes affect trader behavior, performance, and risk-taking on Hyperliquid perpetuals.

## Project Structure

```
├── data/
│   └── raw/
│       ├── sentiment.csv      # Bitcoin Fear & Greed Index (daily)
│       └── trades.csv         # Hyperliquid execution data
├── notebooks/
│   └── hyperliquid_sentiment_research.ipynb
├── outputs/
│   └── charts/                # Auto-generated on notebook run
└── README.md
```

## Setup

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Run

```bash
jupyter notebook notebooks/hyperliquid_sentiment_research.ipynb
```

Then: **Kernel → Restart & Run All**

The notebook is fully self-contained — no extra dependencies or config needed.

## What's Inside

| Section | Description |
|---|---|
| Data Audit | Shape, missing values, duplicate check for both datasets |
| Data Cleaning | Timestamp normalization, label standardization, type coercion |
| Feature Engineering | Daily PnL, win rate, leverage, trade count, drawdown proxy, Sharpe proxy, L/S ratio |
| Sentiment Alignment | Joins sentiment (Fear/Greed) onto daily trader metrics by date |
| Analysis | Statistical comparison tables + 7 charts: PnL, leverage, volatility, position size by sentiment |
| Key Insights | 3 data-backed findings |
| Segmentation | Traders split by leverage, activity, consistency — with sentiment heatmaps |
| Strategy | 2 actionable rules based on findings |
| Clustering | K-Means behavioral archetypes (4 clusters) |
| Predictive Model | Logistic regression predicting next-day profitability from sentiment + behavior features |

## Key Findings

1. **PnL and win rate are higher on Greed days** — Fear days show wider dispersion and larger drawdowns
2. **Traders take more risk during Greed** — leverage and trade frequency both rise; Sharpe proxy falls
3. **High-leverage traders bear disproportionate risk on Fear days** — low-leverage and infrequent traders are most robust across regimes

## Strategy Recommendations

- **Sentiment-Gated Leverage Cap** — cap leverage at the 33rd percentile on Fear days, 66th percentile on Greed days
- **Frequency Throttle** — Hyperactive traders should halve trade count during sustained Fear regimes (2+ consecutive days)
