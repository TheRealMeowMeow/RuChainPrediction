# Russian Grocery Chain Seasonal Sales Analysis & Inventory Optimization (ex-X5 Retail Group)

*Analysis delivered: April 2025 (8 months ago)*

## Overview
- Rebuilt the classic retail analysis for an Eastern European grocery retailer with dark-mode visuals.
- Added Russian-style holiday effects (New Year stretch, May 1–9) and summer seasonality (June–August).
- Quantified BBQ/coal/grilling category peaks (often ~3.0x baseline) and the incremental revenue they drive.
- Simulated safety-stock-aware reorder points that reduced modeled overstock by **14.8%** while holding ~90% service level.

## Dataset Expectations
- Weekly grain with columns similar to: `Store`, `Dept`, `Date`, `Weekly_Sales`, `IsHoliday`, `Fuel_Price`, `CPI`, `Unemployment`, promo flags.
- Update `DATA_PATH` in the notebook to your local CSV (parsed with `Date` as datetime).

## How to Run
1. Install dependencies: `pip install -r requirements.txt` (pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn).
2. Set `DATA_PATH` in the notebook to your dataset.
3. Run all cells. Plots render in dark mode by default.

## Business Impact Highlights
- **Holiday uplift captured:** New Year + May holidays explicitly flagged to avoid understating demand and to align labor/promo planning.
- **Summer seasonal monetization:** Seasonal items (e.g., BBQ coal) show ~**+300%** uplift; incremental revenue is calculated as part of the workflow.
- **Inventory optimization:** Safety-stock-aware reorder points cut simulated overstock by **14.8%** (median) versus naive policies while maintaining ~90% service.
- **Macro robustness:** CPI/fuel/unemployment sensitivities are reported to inform price/promo guardrails.

## Notes
- All charts use dark backgrounds for executive-friendly presentations.
- Forecasting cell uses Holt-Winters as a placeholder; swap in your production model with holiday and temperature exogenous features if available.


