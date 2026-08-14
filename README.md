# Rohit Kumar

**Data Analyst** · Bengaluru, India

I turn operational and sales data into decisions, mostly in SQL, Python, Power BI and Excel.

The projects below run on public datasets, so the analysis can be checked rather than taken on
trust. Four of these repos ship a single `analysis/run_analysis.py` that recomputes every
published figure from the raw files, and the credit risk work is a notebook that runs end to end.
If a number here disagrees with the script, the script wins.

[Portfolio](https://rohits-portflio.vercel.app/) ·
[LinkedIn](https://linkedin.com/in/rohiiit/) ·
[knowwrohit@gmail.com](mailto:knowwrohit@gmail.com)

---

## Projects

### [Customer Segmentation and Retention Analysis](https://github.com/rohitctrl/customer-segmentation-rfm)
SQL · [live write-up](https://rohit-customer-segmentation.vercel.app)

- Modeled **1.07M raw transaction rows** into 794K clean invoice lines using CTEs, `NTILE(5)`
  scoring and `LAG` window functions.
- The **top 20% of customers generate 76.77% of net revenue**, while the bottom 60% contribute
  just 10.14%.
- Churn risk is defined behaviorally, as silence beyond a customer's own 80th-percentile purchase
  gap. That flags 50.44% of the base.

### [Retail Insights Dashboard](https://github.com/rohitctrl/retail-insights-dashboard)
Power BI · [live write-up](https://rohit-retail-insights.vercel.app)

- Version-controlled Power BI model (PBIP/TMDL) with DAX measures over **2.59M transactions,
  556 stores and 91,284 SKUs**.
- **109 of 556 stores generate 98% of sales**, and 14.12% of SKUs generate 80%.
- 81.6% of the catalogue sells under 12 times a year, yet it still defends 18.24% of net sales.
  That is the argument against cutting the tail.

### [Sales Dashboard and Forecasting](https://github.com/rohitctrl/sales-forecast-excel)
Excel · [live write-up](https://sales-forecast-excel.vercel.app)

- Dynamic Excel dashboard built on live SUMIFS/XLOOKUP, native charts and conditional formatting
  over **978,583 records**.
- The seasonal spine: **September to November carry 37.2% of annual revenue**, a 2.86x
  peak-to-trough swing.
- A linear regression forecast backtests at 5.49% MAPE on a held-out quarter. On a rolling
  backtest a seasonal-naive baseline beats it, 6.38% against 6.83%, so the simple thing wins and
  the repo says so.

### [Credit Risk Predictor](https://github.com/rohitctrl/credit-risk-predictor)
Python, Machine Learning · [live write-up](https://rohit-credit-risk-predictor.vercel.app)

- Compared KNN, XGBoost, CatBoost and LightGBM on **32,581 loan applications**, tuned by Bayesian
  optimization, with encoders and scalers fit on the training split only.
- Held out: 93.6% accuracy and 99.4% precision. The number underneath them is **71% recall**, so
  the model still approves 29% of defaulters. That is the trade-off a lender actually prices.
- The README documents two defects rather than hiding them: a leaked row index, and two features
  that sit downstream of the credit decision.

### Also here

- **[ecommerce-eda](https://github.com/rohitctrl/ecommerce-eda)** ·
  [live write-up](https://ecommerce-eda.vercel.app) · A resume bullet of mine claimed weekends
  were 65% of sales. Across 817,741 transaction lines the real figure is **42.61%**, because a
  weekend day does take 1.88x the revenue of a weekday but weekends are only 28.33% of the
  calendar. The repo exists because I checked my own number and it was wrong.
- **[sales-intelligence-agent](https://github.com/rohitctrl/sales-intelligence-agent)** ·
  End-to-end pipeline on the Olist e-commerce dataset, roughly 100k orders: raw CSVs to a cleaned
  star schema, SQL analysis, statistical anomaly detection, an LLM-written executive summary,
  Power BI exports, and an n8n workflow that runs the whole thing weekly.

---

## Skills

| | |
|---|---|
| **Languages** | Python, SQL |
| **Python** | Pandas, NumPy, scikit-learn, Matplotlib, Seaborn |
| **BI and visualization** | Power BI (DAX, dashboard development), Excel dashboards, KPI reporting |
| **Databases** | MySQL, PostgreSQL, joins, aggregations, subqueries, window functions, CTEs |
| **AI and ML** | LLMs, AI agents, regression, classification, model evaluation, forecast backtesting |
| **Tools** | Excel, Git, VS Code, SharePoint, data quality, web-based research |

---

## Background

**Founder, MindMic** · Jan 2025 to Sep 2025

A privacy-first macOS dictation app that transcribes offline, built and shipped solo. Launched
with active users. [mindmic.xyz](https://www.mindmic.xyz/)

**Graduate Engineer Trainee, Auto Ignition Limited** · Faridabad, Delhi NCR · Sep 2024 to Jan 2025

Testing and quality assurance of alternator components against industry specifications, plus
hands-on work with automotive electrical systems, circuit analysis and component validation.

**B.Tech, Electrical Engineering** with a minor in Computer Science, Maharashtra Institute of
Technology, Pune · 2020 to 2024 · CGPA 8.89

**Advanced Certification in Data Analytics with Generative AI**, Coding Ninjas, Certificate of
Excellence, July 2025 to June 2026
([certificate](https://certificate.codingninjas.com/view/a98b0213bc11f59f)). Coursework, not
applied experience.

---

Open to Data Analyst and BI roles. The fastest way to reach me is
[knowwrohit@gmail.com](mailto:knowwrohit@gmail.com).
