# Payments, banking data and testing

I build small, tested projects about how money moves: payment messages, ledgers, reconciliation and data pipelines.

| Project | What it shows | Tools |
|---|---|---|
| **[mt103-to-pacs008](https://github.com/danhthevodanh/mt103-to-pacs008)** · [live demo](https://danhthevodanh.github.io/mt103-to-pacs008/) | Converts SWIFT MT103 to ISO 20022 in the browser. Finds addresses that break the November 2026 rule. | JavaScript |
| **[e-wallet-ledger](https://github.com/danhthevodanh/e-wallet-ledger)** | A double-entry ledger that handles bank timeouts, with end-of-day reconciliation and race-condition tests. | Python, FastAPI, PostgreSQL |
| **[finance-reconciliation-system](https://github.com/danhthevodanh/finance-reconciliation-system)** | Matches 20,000 payments with bank settlements and gives each difference a reason code. | Python, SQL, Excel |
| **[finance-elt-pipeline](https://github.com/danhthevodanh/finance-elt-pipeline)** | A daily pipeline for multi-currency transactions that is safe to run again. | Python, dbt, DuckDB, Airflow |
| **[bank-app-test-automation](https://github.com/danhthevodanh/bank-app-test-automation)** | UI and API tests that find three bugs seeded in a demo bank. | Playwright, pytest |

All data in these projects is synthetic or fictional.
