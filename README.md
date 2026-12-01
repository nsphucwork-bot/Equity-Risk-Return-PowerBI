markdown
# Stock Market Exchange & Portfolio Risk-Return Analysis (Power BI)

🔗 **[View Live Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTRiZjYxYmYtMzg3Ny00ZTRiLWJiNzUtM2U2YWU4MDU0NzcyIiwidCI6ImFmMWYzNzUzLTM5MjUtNGU2Zi05NDliLTk3YzAwNzMyMDgwMyIsImMiOjEwfQ%3D%3D)**  
📄 **[View Static PDF Report](Equity_Risk_Return_Dashboard.pdf)**

## 📌 Project Overview
This interactive Power BI dashboard evaluates the historical performance, volatility, and risk-adjusted returns of **12 major equities** from **January 2020 to December 2022**. Designed to support data-driven portfolio allocation, the report tracks key financial metrics including Price Return, Annualized Volatility, Sharpe Ratio, Maximum Drawdown, Value at Risk (VaR), and Market Beta.

## 🛠️ Technical Skills & Architecture
* **Data Modeling:** Implemented a clean Star Schema connecting historical equity price data with a dedicated `DimDate` table for accurate time-series filtering.
* **DAX Calculations:** Developed custom measures for annualized return & volatility, Sharpe Ratio, Maximum Drawdown, 1-day 95% VaR, Beta, stress-window returns, and cumulative growth indexing (Base 100).
* **Dashboard UX & Visualization:** Built a 5-page interactive report featuring custom page navigation buttons, dynamic slicers, conditional formatting, small multiples, and executive KPI cards.

## 📊 Dashboard Pages & Key Insights

* **1. Executive Summary:** High-level snapshot across all 12 stocks. The equal-weighted basket achieved a **0.64** price return with a **0.59** Sharpe Ratio and **1.00** Beta. **ABBV** delivered the strongest risk-adjusted return (Sharpe Ratio: **1.00**), while **AAL** experienced the deepest drawdown (**-70.33%**) and highest market sensitivity (Beta: **1.71**).
* **2. Risk vs. Return:** Comparative scatter and quadrant analysis mapping annualized volatility against price returns to identify efficient vs. high-risk assets.
* **3. Drawdown & Stress Testing:** Evaluates downside tail risk using Maximum Drawdown trajectories, **1-day 95% VaR (3.61%)**, **Worst Day Return (-25.22%)**, and performance during major market stress windows (COVID-19 crash Feb–Mar 2020 and 2022 bear market).
* **4. Stock Deep Dive:** Granular single-stock diagnostic view allowing users to inspect individual price trends, rolling volatility, and drawdown recovery periods.
* **5. Portfolio Lab:** Interactive simulation page enabling users to filter sectors or select custom stock combinations to compare portfolio risk-return trade-offs.

## 📂 Repository Files
* `Equity_Risk_Return_Dashboard.pbix` – Complete Power BI Desktop source file.
* `Equity_Risk_Return_Dashboard.pdf` – Full 5-page exported dashboard report.
