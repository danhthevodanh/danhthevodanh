# Payments, banking data and testing

I build small, tested projects about how money moves: payment messages, ledgers, reconciliation, treasury and data pipelines.

| Project | What it shows | Tools |
|---|---|---|
| **[mt103-to-pacs008](https://github.com/danhthevodanh/mt103-to-pacs008)** · [live demo](https://danhthevodanh.github.io/mt103-to-pacs008/) | Converts SWIFT MT103 to ISO 20022 in the browser. Finds addresses that break the November 2026 rule. | JavaScript |
| **[e-wallet-ledger](https://github.com/danhthevodanh/e-wallet-ledger)** | A double-entry ledger that handles bank timeouts, with end-of-day reconciliation and race-condition tests. | Python, FastAPI, PostgreSQL |
| **[finance-reconciliation-system](https://github.com/danhthevodanh/finance-reconciliation-system)** | Matches 20,000 payments with bank settlements and gives each difference a reason code. | Python, SQL, Excel |
| **[finance-elt-pipeline](https://github.com/danhthevodanh/finance-elt-pipeline)** | A daily pipeline for multi-currency transactions that is safe to run again. | Python, dbt, DuckDB, Airflow |
| **[treasury-cash-desk](https://github.com/danhthevodanh/treasury-cash-desk)** | An Excel workbook with live formulas: cash position, 13-week forecast, funding, FX hedge, loans and covenant. | Excel, Python |
| **[vehicle-safety-lakehouse](https://github.com/danhthevodanh/vehicle-safety-lakehouse)** | 480,000 US vehicle complaints and recalls, with data quality gates and a signal table tested against later recalls. | PySpark, Delta Lake, FastAPI |
| **[sales-plan-service](https://github.com/danhthevodanh/sales-plan-service)** | File imports that stay correct when the queue repeats, delays or loses a message. | Python, FastAPI, Celery, SQS, PostgreSQL |
| **[bank-app-test-automation](https://github.com/danhthevodanh/bank-app-test-automation)** | UI and API tests that find three bugs seeded in a demo bank. | Playwright, pytest |

The vehicle data is public data from NHTSA, the US road safety agency. All other data is synthetic or fictional.
