# 6BUIS017W CW1: S&P 500 Stock Segmentation Using Weekly Return, Beta and Adapted RFM

Coursework for 6BUIS017W CRM & CM with Business Intelligence, University of Westminster.

## Contents
- `6BUIS017W_1CW.ipynb`: Google Colab notebook containing the full analysis
- `sp500_tickers.csv`: S&P 500 constituent list retrieved from Wikipedia
- `adj_close.csv`, `close.csv`, `volume.csv`, `benchmark.csv`: daily price and volume data snapshots
- `exclusion_log.csv`, `split_log.csv`: validation outputs
- `weekly_returns.csv`, `market_weekly_returns.csv`: weekly returns
- `feature_table.csv`: one row per included share (mean weekly return, beta, R, F, M, sector)
- `*_clusters.csv`, `*_scores.csv`, `*_sector_composition.csv`: clustering results
- `*.png`: figures used in the report

## Key details
- **Ticker list retrieved:** 28 November 2026
- **Study period:** 1 January 2021 to 1 January 2025 (end date exclusive)
- **Observation date:** 31 December 2024
- **Data source:** yfinance (Yahoo Finance)
- **Benchmark:** ^GSPC (S&P 500 index)
- **Shares:** 503 tickers retrieved, 17 excluded, 486 included (see `exclusion_log.csv`)
- **Package versions:** pandas 2.2.3, numpy 2.4.6, yfinance 0.2.66

## How to run
Open the notebook in Google Colab and select **Runtime → Run all**.
Note: re-running downloads fresh data, which may differ slightly from the saved snapshots. The CSV files in this repository are the exact data used in the report.
