# Data Extraction Demo Notebook

This Jupyter Notebook demonstrates a modular, reusable approach to extracting data from **multiple sources** into **Pandas DataFrames**, following clean, production-ready conventions.

## Key Features

- **Function-based extraction modules** for each data source (CSV, Excel, API, MongoDB, PostgreSQL, Web Scraping).
- **Consistent return type**: Every function returns a `pd.DataFrame` for seamless downstream processing.
- **Real-world examples** with sample outputs (`.head()`) for immediate verification.
- **Modular & extensible**: Easily add new sources by following the pattern.

---

### Supported Data Sources

| Source       | Function          | Example File / Endpoint |
|--------------|-------------------|--------------------------|
| CSV          | `load_csv()`      | `call log.csv`           |
| Excel        | `load_excel()`    | `Sample.xls`             |
| REST API     | `load_api()`      | TMDB Search: *"The Godfather"* |
| MongoDB      | `load_mongodb()`  | `fuel_consumption.consumption2025` |
| PostgreSQL   | `load_postgres()` | `transactions` table     |
| Web Scraping | BeautifulSoup     | Wikipedia: *Automatic Summarization* |

---

## Project Conventions

- All extraction logic is **encapsulated in functions**.
- Functions are **source-specific** and live in logical sections.
- Includes **error handling readiness**, **environment variables**, and **scalable design**.
- Uses **standard libraries** (`pandas`, `requests`, `BeautifulSoup`, `pymongo`, `psycopg2`) — no heavy dependencies.

---

## Use Cases

Ideal for:
- Data pipeline prototyping
- ETL workflow development
- Teaching data ingestion patterns
- Building reusable data connectors

---

## How to Use

1. Clone the repo
2. Install dependencies:
   ```bash
   pip install pandas requests beautifulsoup4 pymongo psycopg2-binary python-dotenv