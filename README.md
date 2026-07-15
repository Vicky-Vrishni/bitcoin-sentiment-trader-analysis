# Bitcoin Market Sentiment vs Trader Performance Analysis

## Objective
Explore the relationship between Bitcoin market sentiment (Fear/Greed Index) and trader
performance using historical trading data from Hyperliquid, to uncover patterns that can
inform smarter trading strategies.

## Datasets
1. **Bitcoin Fear & Greed Index** (2,644 rows) — daily sentiment classification (Fear,
   Extreme Fear, Neutral, Greed, Extreme Greed) from 2018 to 2025.
2. **Historical Trader Data (Hyperliquid)** (211,224 rows) — individual trade records
   including account, side, size, closed PnL, timestamps, etc.

## Methodology
1. Cleaned and converted timestamps (millisecond epoch) to date format for both datasets.
2. Merged datasets on `date` to attach a sentiment label to every trade.
3. Dropped ~12.8% of trades (26,961 rows) that fell outside the Fear/Greed dataset's date
   coverage (May 2025 – June 2025 had no sentiment data available).
4. Final clean dataset: 184,263 trades across 32 unique trader accounts.

## Key Findings
- **Greed periods are the most profitable on average** (avg PnL ₹87.9 per trade), while
  Fear periods see the highest trade volume but lower average profit (₹50/trade).
- **Extreme Fear was absent** from the dataset's date range — no trades occurred/were
  logged during Extreme Fear days in this sample.
- Only 32 unique accounts trade in this dataset, suggesting this is largely
  institutional/high-volume trader activity rather than retail.
- The most profitable trader (`0xb1231a4a...`) has a relatively low win rate (34%),
  indicating a high-risk, high-reward trading style, while another trader
  (`0x75f7eeb8...`) achieves an 80.93% win rate with smaller consistent gains.
- Trade direction (Buy/Sell) stays roughly balanced across all sentiment regimes — no
  strong directional bias tied to sentiment.
- Trade sizes are most volatile during Fear (max single trade: ~₹35 lakh), suggesting a
  subset of traders take large positions during market fear, possibly buying the dip.

## Tools Used
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook (VS Code)

## Files
- `analysis.ipynb` — full analysis notebook
- `data/` — raw datasets
- `README.md` — this file