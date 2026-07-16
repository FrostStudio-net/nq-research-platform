# NQ Research Platform

Personal research tool for testing NQ futures trading setups around the 8:30 AM NY open.

## Contents
- `01_first_data_pull.ipynb` — main notebook: data pipeline, backtest engine, 
  parameter sweeps, morning dashboard, trade journal
- `trade_journal.csv` — log of real trades with auto-attached setup context
- `requirements.txt` — Python dependencies

## Setup
1. `python3 -m venv venv && source venv/bin/activate`
2. `pip install -r requirements.txt`
3. Open the notebook in VS Code, select the `venv` kernel, run cells top to bottom

## Findings so far
- ORB (opening range breakout): no robust edge, fails out-of-sample
- Gap fade: promising in-sample, doesn't hold out-of-sample
- Both need more historical data (60 days too small) to draw firm conclusions