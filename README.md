# Yahoo News ETL Pipeline

A robust, lightweight Python ETL (Extract, Transform, Load) pipeline that automates web scraping financial news from Yahoo News, processes and cleans the data using pandas, and stores it in a MySQL database.

---

## 🚀 Features

* **Extraction:** Scrapes live headlines and URLs from Yahoo News using `requests` and `BeautifulSoup`.
* **Transformation:** * Converts unstructured HTML data into a structured pandas DataFrame.
    * Cleans data by dropping missing values (null titles/links).
    * Removes duplicate articles based on titles to ensure data integrity.
    * Generates custom, localized timestamps for each extraction.
* **Loading:** Automatically checks for/creates the target schema and seamlessly syncs records into a MySQL database utilizing efficient row-by-row tuple insertion (`INSERT IGNORE`).

---

## 🏗️ Architecture / Pipeline Flow

1.  **`extract()`** ➡️ Fetches raw HTML source from the Yahoo News network.
2.  **`transform()`** ➡️ Parses elements, builds dictionary payloads, cleans duplicates/nulls with pandas, and appends current tracking timestamps.
3.  **`load()`** ➡️ Connects to the database server, initializes the schema if missing, and safe-commits the cleaned records.

---

## 🛠️ Tech Stack & Prerequisites

Make sure you have **Python 3.x** and a **MySQL Server** installed and running on your machine.

### Installation
Instead of installing packages individually, you can install all the exact required dependencies directly from the included `requirements.txt` file:

```bash
pip install -r requirements.txt