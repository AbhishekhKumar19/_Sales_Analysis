# E‑commerce Sales Analysis

A Jupyter Notebook project that analyzes sales data from an e‑commerce platform using **Python** (Pandas, NumPy, Matplotlib/Seaborn, Plotly) and **MySQL** as the data source. The project demonstrates end‑to‑end data ingestion, cleaning, exploratory data analysis (EDA), visualizations, KPI calculations, cohort analysis, RFM segmentation, and exportable summaries for stakeholders.

---

## Features

### Core Analysis

* Data ingestion from MySQL: read transactional and master tables directly into Pandas DataFrames
* Data cleaning & validation: missing values handling, type conversion, deduplication, and basic anomaly detection
* Sales KPIs: revenue, orders, average order value (AOV), conversion rate, gross margin (if cost data available)
* Time series analysis: daily/weekly/monthly trends, seasonality, and moving averages
* Product & category performance: top products, top categories, revenue by product lifecycle
* Customer analysis: new vs returning customers, cohort retention, customer lifetime value (CLTV) estimation
* RFM segmentation: Recency, Frequency, Monetary segmentation and simple marketing cohorts
* Funnel & conversion analysis: sessions → add to cart → checkout → purchase (if session data available)

### Visualizations & Outputs

* Interactive and static plots (Matplotlib/Seaborn + Plotly) for dashboards
* Heatmaps for cohort retention and sales by weekday/hour
* Choropleth or map visualizations for geographic sales (if location available)
* Export CSV/Excel summary reports for stakeholders

---

## Prerequisites

* Python 3.8+ (3.10 recommended)
* JupyterLab or Jupyter Notebook
* MySQL server (or access to a MySQL instance)
* pip or conda for package installation

Python packages used (sample):

```
pandas
numpy
sqlalchemy
mysql-connector-python
mysqlclient  # optional
matplotlib
seaborn
plotly
scipy
scikit-learn
jupyterlab
openpyxl
xlrd
```

---

## Installation & Setup

1. Clone the repository

```bash
git clone <YOUR_REPO_URL>
cd ecommerce-sales-analysis
```

2. Create & activate a virtual environment (recommended)

```bash
python -m venv .venv
# Linux/Mac
source .venv/bin/activate
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Configure database connection

Set environment variables or update a `config.yaml` / `.env` file with your MySQL credentials. Example `.env` variables:

```
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=ecommerce_db
MYSQL_USER=db_user
MYSQL_PASSWORD=secret_password
```

Alternatively, update the SQLAlchemy connection string used in the notebook:

```python
from sqlalchemy import create_engine
engine = create_engine('mysql+mysqlconnector://user:password@host:3306/database')
```

---

## Database Schema (Expected)

This project expects typical e‑commerce tables (field names may vary):

* `orders` (order_id, customer_id, order_date, order_status, total_amount, currency, shipping_cost)
* `order_items` (order_item_id, order_id, product_id, quantity, unit_price)
* `products` (product_id, name, category_id, price, cost)
* `categories` (category_id, category_name)
* `customers` (customer_id, email, signup_date, country, city)
* `sessions` or `events` (optional: session_id, user_id, event_type, event_time)

If your schema differs, update the notebook SQL queries accordingly.

---

## How to Run

1. Start JupyterLab/Notebook

```bash
jupyter lab
# or
jupyter notebook
```

2. Open `notebooks/ecommerce_sales_analysis.ipynb` and run the cells in order. The notebook is organized into sections:

* 00_setup.ipynb (or first section) — imports, DB connection, helper functions
* 01_data_ingestion — SQL queries and raw data load
* 02_data_cleaning — preprocessing and validation
* 03_kpis_and_eda — KPI calculations and summary tables
* 04_visualizations — charts and interactive figures
* 05_customer_analysis — cohorts, RFM, CLTV
* 06_export_reports — export CSV / Excel summaries

3. Optional: run the notebook programmatically

```bash
papermill notebooks/ecommerce_sales_analysis.ipynb output/executed.ipynb -p MYSQL_USER user -p MYSQL_PASSWORD pass
```

---

## Example Queries

```sql
-- Total revenue by month
SELECT
  DATE_FORMAT(o.order_date, '%Y-%m') AS month,
  SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status IN ('completed', 'shipped')
GROUP BY month
ORDER BY month;

-- Top 10 products by revenue
SELECT p.product_id, p.name, SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_status = 'completed'
GROUP BY p.product_id, p.name
ORDER BY revenue DESC
LIMIT 10;
```

---

## Key Notebook Functions & Snippets

* `load_table(engine, table_name, limit=None)` — load table into Pandas DataFrame
* `clean_orders(df)` — standardizes dates, converts types, flags duplicates
* `calc_kpis(df_orders, df_items)` — returns revenue, AOV, orders_count
* `cohort_table(df_orders, period='M')` — builds cohort retention pivot
* `rfm_segmentation(df_orders)` — returns RFM scores and segments

Sample Python snippet to read from MySQL:

```python
import pandas as pd
from sqlalchemy import create_engine
engine = create_engine(DB_URL)
orders = pd.read_sql('SELECT * FROM orders WHERE order_date >= "2024-01-01"', con=engine)
```

---

## Testing & Validation

* Unit tests: add small pytest tests for helper functions (e.g., date parsing, KPI calculations)
* Data validation: check for NULLs in primary keys, negative prices, and unrealistic timestamps
* Integration test: run the notebook end‑to‑end on a sample dataset and verify expected KPI ranges

---

## Known Limitations

* Schema assumptions: Notebook assumes certain table/column names and types — you may need to adapt SQL
* Data freshness: Notebook reads data from the database at run time; consider ETL/warehouse for historical snapshots
* Performance: Pulling large tables into Pandas can be memory‑heavy. Consider running aggregations in MySQL or using chunked reads
* No authentication: The notebook assumes you have DB access; it does not provide secure token exchange or secrets management

---

## Future Enhancements

* Add prebuilt dashboards (Streamlit / Dash / Voila) for interactive stakeholder views
* Use a data warehouse (BigQuery / Redshift / Snowflake) for large datasets
* Implement scheduled ETL jobs to populate aggregated tables
* Add predictive models for demand forecasting and churn prediction
* Add unit and integration tests, CI pipeline to validate notebooks

---

## Project Structure

```
ecommerce-sales-analysis/
├── notebooks/
│   ├── 00_setup.ipynb
│   ├── 01_data_ingestion.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_kpis_and_eda.ipynb
│   ├── 04_visualizations.ipynb
│   ├── 05_customer_analysis.ipynb
│   └── 06_export_reports.ipynb
├── src/
│   ├── db.py           # DB helper functions (SQLAlchemy engine, connection helpers)
│   ├── utils.py        # data cleaning & KPI helper functions
│   └── viz.py          # plotting helper functions
├── data_samples/       # small CSVs for testing
├── requirements.txt
├── .env.example
└── README.md
```

---

## Technologies Used

* Python (Pandas, NumPy)
* MySQL (source of truth for transactions)
* SQLAlchemy / mysql-connector
* Visualization: Matplotlib, Seaborn, Plotly
* JupyterLab / Notebook

---

## Author

Created by **Abhishekh** — Data analysis and reporting for e‑commerce sales using Jupyter Notebook and MySQL.

---

## License

Specify your license here (e.g., MIT). If none, write: `All rights reserved.`

---

If you'd like the README tailored with your repository URL, exact table/column names, or want a version formatted for GitHub with badges, I can update it.
