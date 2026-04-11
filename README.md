[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Jupyter Notebook](https://img.shields.io/badge/Made%20with-Jupyter-orange?logo=jupyter)](https://jupyter.org/)


# 📊 E-commerce Revenue & Customer Analysis (RFM)

## 🔹 Overview

This project presents an end-to-end data analysis workflow focused on understanding revenue performance and customer behavior in an e-commerce dataset.

The analysis integrates **Python (data processing), SQL (data querying), and Power BI (visualization)** to deliver business insights through an interactive dashboard.

---

## 🎯 Objectives

- Analyze revenue trends over time
- Identify key geographic markets
- Understand customer purchasing behavior
- Segment customers using RFM (Recency, Frequency, Monetary)
- Build an executive-level dashboard for decision-making

---

## 🛠️ Tech Stack

- **Python**: Pandas, NumPy, Matplotlib
- **SQL**: SQLite
- **Visualization**: Power BI


## 📂 Project Structure

```plaintext
project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_sql_analysis.ipynb
│   ├── 04_exports.ipynb
│
├── models/
│   └── transactions.db
│
├── outputs/
│   ├── kpi_monthly.csv
│   ├── revenue_by_country.csv
│   ├── top_customers.csv
│   └── rfm_table.csv
│
└── dashboard/
    └── powerbi_dashboard.pbix
