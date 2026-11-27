# 📈 Global Market Data ETL Pipeline & Telegram Bot

![Python](https://img.shields.io/badge/Python-3.10+-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![AWS S3](https://img.shields.io/badge/AWS%20S3-Data%20Lake-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white)
![AWS Athena](https://img.shields.io/badge/AWS%20Athena-SQL-blue?style=for-the-badge&logo=amazon-aws)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)

A fully automated, end-to-end data pipeline that extracts daily market data across global financial instruments (equities, cryptocurrencies, FX, commodities, and ETFs), validates records through automated Data Quality checks, archives datasets on **AWS S3** following the **Medallion Architecture (Bronze, Silver, Gold)**, and delivers daily market summaries via **Telegram**.

## 🏗️ Architecture & Data Flow

```mermaid
graph TD
    A[Yahoo Finance API] -->|Extract| B(Python ETL Script)
    
    B -->|1. Data Quality Checks| C{Validation}
    C -->|Error / Anomaly| D[Telegram Alert Message]
    
    C -->|Valid Data| E[(S3: Bronze Layer / JSON)]
    C -->|Cleaned Data| F[(S3: Silver Layer / Parquet)]
    
    F -->|2. Transform & Aggregate| G[(S3: Gold Layer / Parquet)]
    
    G -->|7-Day SMA Calculations| H[AWS Athena]
    F --> H
    
    H -->|MSCK REPAIR TABLE| I[Glue Data Catalog Update]
    B -->|Daily Market Summary| J[Telegram Bot]
```

## ✨ Key Features

- **Comprehensive Data Extraction:** Fetches real-time and daily market data for BIST 100, S&P 500, cryptocurrencies (BTC, ETH), commodities (Gold, Oil), and major FX pairs using `yfinance`.
- **Data Quality & Anomaly Detection:**
  - Checks for missing (`Null`) price values.
  - Detects extreme price spikes or drops (values outside the `-90%` to `+500%` threshold are flagged).
  - Intercepts corrupted records before ingestion into the data lake and triggers an instant **"Data Quality Alert"** via Telegram.
- **Medallion Data Lake Architecture (AWS S3):**
  - **Bronze (Raw):** Stores unmodified raw data in `JSON` format to preserve a complete audit trail.
  - **Silver (Cleaned):** Enforces strict data types and writes cleaned datasets in compressed `Snappy Parquet` format partitioned by date.
  - **Gold (Analytics):** Computes analytical metrics—including the 7-day Simple Moving Average (SMA) and percentage deviation from the mean for each asset—and outputs them as `Parquet` tables.
- **AWS Athena Integration:** Automatically executes `MSCK REPAIR TABLE` commands so newly landed S3 partitions are immediately registered in the AWS Glue Data Catalog and queryable via SQL.
- **Automated Telegram Reporting:** Sends a concise market summary bulletin to a configured Telegram chat or channel upon pipeline completion.

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **Libraries:** `boto3`, `yfinance`, `pandas`, `pyarrow`, `requests`
- **Cloud Services (AWS):** Amazon S3, Amazon Athena, AWS Glue
- **Notifications:** Telegram Bot API

## 🚀 Getting Started

### 1. Prerequisites

Ensure the following environment variables are configured in your local or server environment before running the pipeline:

- `AWS_ACCESS_KEY`: AWS IAM user access key ID
- `AWS_SECRET_KEY`: AWS IAM user secret access key
- `TELEGRAM_TOKEN`: Bot token obtained from Telegram's `@BotFather`
- `TELEGRAM_CHAT_ID`: Target user or group chat ID for notifications

*Note: Update the `BUCKET_NAME` variable inside `pipeline.py` with your own AWS S3 bucket name.*

### 2. Install Dependencies

Clone the repository, navigate to the project directory, and install the required Python packages:

```bash
pip install -r requirements.txt
```

### 3. Run the Pipeline

Execute the ETL script manually from your terminal:

```bash
python pipeline.py
```

*Tip: Schedule this script to run automatically after daily market close using **GitHub Actions**, a **Cron Job**, or **AWS EventBridge + Lambda/ECS** for hands-free operation.*

## 📂 Data Storage Format (S3 Partitioning)

Following big data storage best practices, datasets are partitioned in Amazon S3 by year, month, and day:

```text
s3://<bucket-name>/silver/yil=2024/ay=11/gun=15/market_20241115_183000.parquet
```

## 📄 License

This project is open-source and licensed under the MIT License. Feel free to use, modify, and build upon it.
