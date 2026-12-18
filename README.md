# Macro Asset Risk & Correlation Analytics Engine

An end-to-end Business Intelligence and Data Engineering pipeline analyzing cross-asset performance, downside risk, and time-varying Pearson correlations across **Precious Metals** (Gold, Silver), **Equities** (S&P 500), and **Cryptocurrencies** (Bitcoin, Ethereum) from 2018 to 2026.

---

## Dashboard Previews

### 1. Macro Overview & Risk
Tracks normalized cumulative wealth growth (`Base = 100`), historical maximum drawdowns, and 30-day annualized rolling volatility across asset classes with interactive timeframe and asset-group slicing.

![Macro Overview & Risk](assets/macro_overview_risk.png)

### 2. Correlation Lab
Evaluates non-stationary 30-day rolling Pearson correlations against a zero-correlation baseline, annual correlation regimes via a heatmap matrix, and daily return dispersion with linear regression trendlines.

![Correlation Lab](assets/correlation_lab.png)

---

## Architecture & Data Pipeline

The solution separates data ingestion, relational modeling, analytical SQL transformations, and semantic BI reporting into distinct layers:

```text
[Market Data API] ──▶ [Python ETL] ──▶ [PostgreSQL 18 DWH] ──▶ [Power BI Semantic Model]
   (yfinance)          (pandas /         (Star Schema &          (DAX Measures &
                       SQLAlchemy)        Window Views)           Interactive UX)
```

### 1. Extraction, Transformation & Load (`Python`)
* **Calendar Alignment:** Synchronizes 24/7 cryptocurrency trading schedules with traditional exchange calendars using forward-fill (`ffill`) and explicit `trading_day_flag` markers.
* **Feature Engineering:** Computes daily percentage returns, cumulative growth indices (`Base = 100`), and 30-day rolling pairwise Pearson correlations.
* **Secure Ingestion (`transfer_data_to_postgres.py`):** Loads normalized datasets into PostgreSQL via `SQLAlchemy` and `psycopg`, managing credentials securely through environment variables (`python-dotenv`).

### 2. Data Warehouse & Analytical Views (`PostgreSQL 18`)
* **Star Schema Modeling:** Separates descriptive metadata (`dim_assets`) from granular daily OHLCV prices (`fact_daily_asset_prices`) and aggregated benchmark metrics (`fact_macro_group_comparison`) using enforced `PRIMARY KEY` and `FOREIGN KEY` constraints.
* **SQL Window Functions (`analytical_views.sql`):** Implements `vw_asset_risk_metrics` directly in the database layer using CTEs and window frames (`LAG`, `MAX() OVER`, `STDDEV() OVER (... ROWS BETWEEN 29 PRECEDING AND CURRENT ROW)`) to compute running peak-to-trough drawdowns and annualized volatility ($\sigma \times \sqrt{252}$).

### 3. Semantic Layer & Data UX (`macro_analytics.pbix`)
* **Data Model:** Star Schema in Power BI Import mode connected to a dedicated `Dim_Calendar` table and centralized `_Measures` container.
* **DAX Calculations:** Dynamic measures evaluating `Max Drawdown %`, `Avg Volatility 30D`, and pairwise rolling correlations across user-selected date ranges and asset classes.

---

## Key Analytical Insights

* **Asymmetric Risk-Return Profile:** While the Crypto basket achieved the highest cumulative growth index peak (`>800` from a `100` base), it experienced a **`-93.96%` maximum drawdown** and **`56.30%` average 30-day annualized volatility** (Ethereum at `64.19%` vs. Bitcoin at `48.41%`).
* **Regime-Dependent Equity Coupling:** Rolling 30-day correlations reveal that crypto-to-equity correlation is non-stationary—rising sharply during macroeconomic tightening cycles (peaking at **`0.53`** annual average with S&P 500 in 2022 and **`0.43`** in 2026) compared to near-zero coupling in 2019 (`-0.01`).
* **Portfolio Diversification:** Precious metals maintained low average correlation with both equities and cryptocurrencies across most market regimes, serving as an effective volatility dampener.

---

## Repository Structure

```text
Analitics_project/
├── assets/
│   ├── macro_overview_risk.png      # Page 1: KPI summary, growth index & volatility
│   └── correlation_lab.png          # Page 2: Rolling correlation, heatmap & scatter plot
├── analytical_views.sql             # Star Schema FK constraints & SQL window views
├── transfer_data_to_postgres.py     # Python PostgreSQL ETL loader
├── macro_analytics.pbix             # Power BI Desktop report & DAX model
├── .env.example                     # Environment variable template for DB credentials
├── .gitignore                       # Excludes .env, raw CSVs, and virtual environments
└── README.md                        # Project documentation
```

---

## Setup & Reproduction

1. **Clone the repository & install dependencies:**
   ```bash
   git clone https://github.com/timuridous/Analitics_project.git
   cd Analitics_project
   python -m venv .venv
   .venv\Scripts\activate
   pip install pandas sqlalchemy "psycopg[binary]" python-dotenv
   ```
2. **Configure environment variables:**
   Copy `.env.example` to `.env` and update your local PostgreSQL credentials:
   ```env
   DB_USER=postgres
   DB_PASS=your_password_here
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=macro_analytics
   ```
3. **Load data & deploy analytical SQL views:**
   ```bash
   python transfer_data_to_postgres.py
   psql -U postgres -d macro_analytics -f analytical_views.sql
   ```
4. **Explore in Power BI:**
   Open `macro_analytics.pbix` in Power BI Desktop and refresh the PostgreSQL connection if needed.


## Data Quality & Sensitivity Analysis

A methodological audit was conducted to evaluate the impact of different market trading calendars on cross-asset correlations.

- Calendar-day observations: 3,272
- Common trading-date observations: 2,252
- Original Crypto–S&P 500 correlation: 0.3079
- Calendar-aligned correlation: 0.3269
- Relative change: +6.17%

The largest annual difference in Bitcoin–S&P 500 correlation was observed in 2021, when the coefficient decreased from 0.3274 to 0.2616.

The analysis demonstrates that correlation estimates are sensitive to data alignment methodology, although the main historical patterns remained broadly consistent.

Limitations: matching trading dates does not guarantee synchronized market closing times, and the statistical significance of the differences has not been evaluated.