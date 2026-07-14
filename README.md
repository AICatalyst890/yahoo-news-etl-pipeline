# 📰 Live Yahoo News ETL Pipeline for ML Datasets

A production-grade, end-to-end Data Engineering ETL (Extract, Transform, Load) pipeline engineered to harvest live text streams from Yahoo, apply automated data sanitization workflows, and systematically structure unstructured web elements into an ML-ready MySQL relational dataset. This system serves as an automated data engine for downstream Natural Language Processing (NLP), sequence classification, and text analytics pipelines.

---

## 📊 Component Architecture & Data Flow

```text
 [ Unstructured Web (Yahoo) ]
              │
              ▼ (Requests with Custom User-Agent & 10s Timeout)
     [ Extraction Layer ]
              │
              ▼ (BeautifulSoup Parse via 'lxml' Engine)
    [ Transformation Layer ] ───► Applies Text-Length Filter (35 < len < 160)
              │                   └───► Filters Non-/news/ Hyperlink Arrays
              ▼
    [ Pandas Preprocessing ] ───► Drops Nulls & De-duplicates Text Contexts
              │                   └───► Appends Execution Tracking Timestamps
              ▼
   [ Secure Ingestion Gate ] ───► Environment Variables & Masked Memory Prompts
              │
              ▼ (mysql-connector-python Initialization)
   [ Idempotent MySQL Load ] ───► Enforces Strict Unique Key Constraints
              │                   └───► INSERT IGNORE Streaming Loop Execution
              ▼
  [ Persistent ML-Ready DB ]

```

---

## ⚙️ Data Engineering Deep Dive & Best Practices

### 1. Robust Web Harvesting (`extract`)

* **Anti-Throttling Strategy:** Targets the primary endpoint utilizing custom application headers (`User-Agent: Mozilla/5.0`) to emulate organic browser interactions and bypass fundamental scraping deterrents.
* **Network Defense:** Instantiates an explicit `timeout=10` execution ceiling on HTTP requests to neutralize dangling connection sockets and ensure resource availability.
* **Fail-Fast Mechanics:** The data acquisition block relies on structured `try-except` wrappers isolating `requests.RequestException` alongside immediate `.raise_for_status()` evaluations to catch and log remote site runtime anomalies before passing empty strings down the stream.

### 2. Feature-Focused Token Wrangling & Cleansing (`transform`)

* **Syntactic Structural Filtering:** Utilizes `BeautifulSoup` driven by the high-performance `lxml` parsing engine. The system iterates through raw Document Object Model (DOM) anchor (`<a>`) trees, maintaining a strict text-length bounding box (`35 < len(title) < 160`) optimized for processing linguistic entities rather than system navigation metadata.
* **Dynamic Absolute Resolution:** Evaluates relative routing fragments dynamically. If a link uses a localized relative address, it prepends the base site path to standardize data entries into uniform global tracking arrays.
* **Vectorized Data Sanitization:** Leveraging **Pandas** optimization patterns, the raw dictionary maps directly to a high-performance DataFrame. It uses `.dropna(subset=["title", "link"])` to prune null records and evaluates `.drop_duplicates("title")` to filter text duplication natively before appending high-resolution localized execution timestamps (`extracted_at`).

### 3. Enterprise Security & Idempotent Storage (`load`)

* **Zero Coded-Credential Footprint:** The configuration abstracts authorization targets. Host markers and administrative users are dynamically parsed via `os.getenv()`, while the system password employs a fallback sequence leveraging hidden memory streams via `getpass.getpass()`. This fully eliminates the risk of public text exposures on GitHub commits.
* **Idempotent Storage Design:** Protects database pipelines from execution overlap errors through automated `CREATE DATABASE IF NOT EXISTS` and table-matching constraints.
* **Collision Ingestion Logic:** Iterates across data boundaries using indexless `df.itertuples(index=False)` loaders. Rows are inserted via an atomic `INSERT IGNORE` operational schema, which discards records that conflict with structural unique boundaries (duplicate news text or links) rather than raising exceptions that would break the pipeline.
* **Active Connection Protection:** Incorporates a rigorous `finally` execution path ensuring database cursors and active communication pools are released immediately after runtime completion to avoid connection leaks.

---

## 🗄️ Target Database Schema Overview

The relational structure initialized within the MySQL database (`web_scraper_db`) enforces transactional consistency via the following table boundaries:

### Table Name: `scraped_data`

| Column Name | Data Type | Relational & Index Constraints | Functional Objective |
| --- | --- | --- | --- |
| **id** | `INT` | `PRIMARY KEY AUTO_INCREMENT` | Generates a sequential primary numerical token for model batch indexing. |
| **title** | `VARCHAR(750)` | `UNIQUE NOT NULL` | Holds the parsed news text asset. Blocks redundant textual feature profiles. |
| **source_url** | `VARCHAR(500)` | `UNIQUE NOT NULL` | Target source location tracking path. |
| **extracted_at** | `DATETIME` | None | System timestamp sequence tracking the pipeline execution. |

---

## 🔮 Machine Learning Future Outlook

The data extracted and structured by this ETL pipeline provides a foundation for multiple supervised and unsupervised text-processing workflows:

* **NLP Sequence Modeling:** The title boundaries (`35 < len(title) < 160`) provide pre-tokenized target sequences optimized for transformer-based tokenizers (like BERT or RoBERTa) without requiring heavy sequence truncation.
* **Feature Engineering Vectors:** Using **Pandas** and **NumPy**, these text structures can be converted into lexical arrays. This enables the calculation of engineering tracking metrics like text length, token frequencies, and word densities (`np.where()`) to bucket items into distinct programmatic categories.
* **Sentiment & Categorical Target Modeling:** Once stored in MySQL, these text blocks can be ingested into a labeling loop to construct text analytics models for sentiment categorization or multi-class topic taxonomy distribution arrays.

---

## 🚀 Local Quick Start & Environment Configuration

### 1. Clone the Source Structure

```bash
git clone https://github.com/AICatalyst890/yahoo-news-etl-pipeline.git
cd yahoo-news-etl-pipeline

```

### 2. Formulate Local Environment Specifications

Construct a localized `.env` variables ledger in the project root directory:

```text
DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=your_database_password_here

```

### 3. Deploy Project Manifest & Initialize Core Pipelines

```bash
# Ingest necessary packages
pip install -r requirements.txt

# Boot the development runtime
jupyter lab etl.ipynb
```