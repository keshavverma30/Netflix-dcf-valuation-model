# Netflix-dcf-valuation-model
3-Statement Financial Model (2026–2030) and Unlevered DCF Valuation of Netflix, Inc. (NFLX) in Excel.
# Netflix, Inc. (NFLX) — 3-Statement Financial Model & DCF Valuation

A dynamic, 10-tab Excel financial model forecasting Netflix's financial performance from **2026E to 2030E** and estimating intrinsic value via an **Unlevered Discounted Cash Flow (DCF)** valuation with a Gordon Growth terminal value.

## Valuation Snapshot
* **Implied Share Price:** $50.51
* **Reference Market Price:** $61.89
* **Implied Upside / (Downside):** (18.39%)
* **Enterprise Value (EV):** $212.81B ($212,812,536 thousand)
* **Equity Value:** $207.41B ($207,412,059 thousand)
* **WACC:** 11.72% *(Cost of Equity: 12.11% | After-Tax Cost of Debt: 4.74%)*
* **Terminal Growth Rate ($g$):** 3.00%
* **PV of Terminal Value as % of EV:** 72.35%

---

## Workbook Architecture (10 Tabs)
1. **`Summary`** — Executive dashboard with valuation outputs, WACC/growth assumptions, and 2024A–2030E financial snapshot.
2. **`P&L`** — Historical Consolidated Statements of Operations (2023A–2025A).
3. **`Balance Sheet Input`** — Historical Consolidated Balance Sheets (2024A–2025A).
4. **`Revenue Modelling`** — Bottom-up regional streaming revenue forecast across **UCAN, EMEA, LATAM, and APAC** using 2-year historical average YoY growth rates.
5. **`Other Items`** — Operating expense ratios (% of revenue) and working capital drivers (DPO for Accounts Payable; % of revenue for Accrued Expenses, Deferred Revenue, Current Content Liabilities, and Other Current Assets).
6. **`Schedule`** — Roll-forward schedules for **PP&E**, **Content Assets** (additions and amortization), and **Long-Term Debt / Interest Expense**.
7. **`P&L (FORECASTED)`** — Integrated 2026E–2030E Income Statement projections.
8. **`Balance Sheet`** — Fully balanced 2026E–2030E Balance Sheet (`Assets = Liabilities + Equity` check across all periods).
9. **`CashFlow Statement`** — Unlevered Free Cash Flow (UFCF) build from NOPAT, D&A, working capital changes, content additions, and CapEx.
10. **`DCF`** — WACC calculation, discounted cash flows (2026E–2030E), Gordon Growth terminal value, EV-to-equity bridge, sanity checks, and a two-way **WACC vs. Terminal Growth** sensitivity matrix.

---

## Key Modeling Notes & Takeaways
* **Top-Line Growth:** Total streaming revenue grows from **$45.18B (2025A)** to **$95.27B (2030E)** (~16.0%–16.2% blended annual growth), led by APAC (19.28%) and EMEA (17.26%).
* **Content & CapEx Intensity:** Annual content additions are modeled at **$16.75B/year** alongside **$744.0M/year** in PP&E CapEx, reflecting Netflix's ongoing content reinvestment requirements.
* **Sensitivity Range:** Across a WACC range of **8.0%–16.0%** and terminal growth of **2.0%–5.0%**, implied share values span **$30.60 to $146.15**.

## Files Included
* [`Netflix_DCF_Model.xlsx`](./Netflix_DCF_Model.xlsx) — Full dynamic 10-tab Excel workbook (with formulas)
* [`Netflix_DCF_Model.pdf`](./Netflix_DCF_Model.pdf) — Complete PDF export of all 10 model tabs for quick browser viewing
* [`Netflix_DCF_Summary.pdf`](./Netflix_DCF_Summary.pdf) — One-page executive valuation summary & investment memo
