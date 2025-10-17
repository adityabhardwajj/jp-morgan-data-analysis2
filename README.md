# Natural Gas Storage Contract Pricing Model

This repository contains a Jupyter Notebook prototype that implements a natural gas storage contract pricing model. It loads monthly natural gas price snapshots, constructs a daily price series via interpolation, fits a simple seasonal price model, and provides a prototype pricer for storage contracts that enforces operational constraints.

Contents
--------
- `natural_gas_pricing.ipynb` — Main notebook with data loading, preprocessing, price modeling, contract pricer, visualizations, and interactive widgets.

Quick summary
-------------
- Data: Monthly natural gas end-of-month prices (Oct 31, 2020 → Sep 30, 2024) are used as the input snapshot series and are interpolated to a daily series for valuation purposes.
- Modeling: A Ridge regression with trend and seasonal (Fourier + month dummies) features is used to fit and extrapolate prices 12 months beyond the last observed month.
- Pricer: `StorageContract` class simulates injection/withdrawal operations, enforces capacity and rate constraints, calculates operation costs, and returns cashflows and contract value.

How to run
----------
1. Install Python 3.8+ and create a virtual environment (recommended):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate
pip install -r requirements.txt
```

2. Place your price CSV in the repository root. By default the notebook expects `Nat_Gas.csv` with columns `date` and `price`.

3. Open the notebook in VS Code or Jupyter and run the cells top-to-bottom.

Key files
---------
- `natural_gas_pricing.ipynb` — Notebook to open and run. Contains:
  - Data loading & preprocessing
  - Seasonal analysis & Ridge regression price model
  - `StorageContract` class and contract valuation example
  - Interactive widgets for parameter exploration

Dependencies
------------
The minimal Python packages required are listed in `requirements.txt`. Typical packages used:

- pandas
- numpy
- matplotlib
- scikit-learn
- scipy
- ipywidgets

Design notes & assumptions
-------------------------
- The model uses interpolated daily prices derived from monthly end-of-month snapshots. This smooths intra-month volatility and is suitable for indicative pricing, not tick-level desk trading.
- Interest rates are assumed to be zero; discounting is not applied.
- Injection/withdrawal rates are enforced per operation date. If you need per-day ramping or multi-day fills, extend the pricer to accept rates per day.
- Storage cost is modeled as a simple per-unit cost; feel free to replace with more realistic fee schedules.

Suggested next steps
--------------------
- Add a `requirements.txt` (I can add this for you).
- Add unit tests for key pricer behaviors (edge cases, invalid operations).
- Extend the pricer to simulate per-day injections and withdrawals (multi-day fills).
- Wrap as a small FastAPI service to expose the estimator via HTTP.

Contact / Notes
---------------
If you'd like, I can:
- Add the `requirements.txt` and push it.
- Create a polished PDF export of the notebook.
- Convert the pricer into a standalone script or API.

Enjoy — open `natural_gas_pricing.ipynb` and run the notebook to reproduce the analysis.
