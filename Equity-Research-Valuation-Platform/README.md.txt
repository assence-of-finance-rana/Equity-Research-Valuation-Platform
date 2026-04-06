# VALKYRIE — Equity Research & Valuation Platform

Institutional-grade equity research and valuation platform designed to replicate professional investment banking, sell-side research, and valuation workflows.

---

## Project Overview

VALKYRIE is a flagship financial modeling and valuation platform integrating:

- Discounted Cash Flow (DCF)
- Relative valuation multiples
- Football field valuation
- SQL / MySQL data warehouse
- Monte Carlo simulation engine
- Sensitivity analysis
- Interactive dashboards
- Portfolio backtesting
- Drawdown analytics
- Mispricing signal framework

---

## Core Valuation Methods

- DCF
- EV / Sales
- EV / EBITDA
- EV / EBIT
- P / E

---

## Database Architecture

The platform includes a structured financial data warehouse built using SQL and MySQL.

### Core Tables

- company_master
- assumptions_core
- financials_income_historical
- financials_balance_historical
- financials_cashflow_historical
- scenario_assumptions
- simulation_runs
- sensitivity_grid

This enables scalable institutional-style equity research workflows.

---

## Files

### Notebook
- `phase6_valuation_engine.ipynb`

### SQL
- `valkyrie_financial_data_warehouse.sql`
- `valkyrie_flagship.db`

### Excel Model
- `VALKYRIE_Equity_Research_Valuation_Dashboard.xlsx`

### Interactive Dashboard
- `interactive_valuation_surface.html`

---

## Sample Outputs

### Fair Value by Method
![Fair Value](outputs/fair_value_by_method.png)

### Football Field Valuation
![Football Field](outputs/football_field_python.png)

### Equity Curve
![Equity Curve](outputs/equity_curve.png)

### Drawdown Curve
![Drawdown](outputs/drawdown_curve.png)

### Mispricing Signal
![Mispricing](outputs/mispricing_signal_pro.png)

---

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- SQL
- MySQL
- SQLite
- Excel Financial Modeling

---

## Author

Rana Aryaveer