# ⚙️ Patient Vital Monitoring

A scalable healthcare **Data Engineering Pipeline** built using **Medallion Architecture (Bronze, Silver, Gold layers)** for processing and analyzing patient vital data. The project demonstrates modern ETL workflows, cloud-based analytics, and structured healthcare data processing on Google Cloud Platform (GCP).

---

# 🚀 Project Overview

This project focuses on building a healthcare analytics pipeline capable of:

- Ingesting patient vital records
- Processing and cleaning healthcare datasets
- Transforming raw data into analytics-ready insights
- Implementing layered Data Lake architecture
- Enabling scalable cloud-based analytics

The pipeline follows the **Bronze → Silver → Gold** data engineering pattern for efficient data management and transformation.

---

# 🏗️ Architecture

```text
Raw Patient Data
        ↓
┌─────────────────┐
│ Bronze Layer    │
│ Raw Ingestion   │
└─────────────────┘
        ↓
┌─────────────────┐
│ Silver Layer    │
│ Cleaned Data    │
│ Validation      │
└─────────────────┘
        ↓
┌─────────────────┐
│ Gold Layer      │
│ Analytics       │
│ Reporting       │
└─────────────────┘
```

---

# ⚡ Features

- Real-time patient vital ingestion
- Automated ETL workflows
- Bronze, Silver, Gold layered architecture
- Healthcare data cleaning & transformation
- Cloud-based analytics pipeline
- Scalable data processing workflows
- Analytics-ready datasets

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Data Processing |
| GCP | Cloud Platform |
| BigQuery | Data Warehouse |
| SQL | Querying & Transformation |
| Pandas | Data Manipulation |
| ETL Pipelines | Workflow Automation |

---

# 📂 Project Structure

```bash
Patient-Vital-Monitoring/
│
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── notebooks/
│
├── scripts/
│   ├── ingestion.py
│   ├── transformation.py
│   └── analytics.py
│
├── sql/
│
├── requirements.txt
│
└── README.md
```

---

# 🔄 Data Pipeline Workflow

## 🥉 Bronze Layer
- Stores raw patient vital records
- Maintains original source data
- Initial ingestion from healthcare datasets

## 🥈 Silver Layer
- Cleans and validates datasets
- Handles missing values and inconsistencies
- Standardizes healthcare records

## 🥇 Gold Layer
- Creates analytics-ready datasets
- Aggregated reporting tables
- Business intelligence & dashboard support

---

# 📊 Sample Use Cases

- Patient health monitoring
- Healthcare analytics dashboards
- Vital trend analysis
- Hospital reporting systems
- Cloud-based healthcare data warehousing

---

# ☁️ Cloud Integration

This project leverages **Google Cloud Platform (GCP)** services for scalable data storage and analytics:

- BigQuery for analytics
- Cloud-based ETL workflows
- Structured healthcare data processing

---

# 📈 Future Improvements

- Real-time streaming with Pub/Sub
- Apache Airflow orchestration
- Data quality monitoring
- ML-based anomaly detection
- Interactive healthcare dashboards

---

# 🤝 Contributing

Contributions are welcome!

Feel free to fork the repository and submit pull requests.

---

# 📬 Contact

### Abhay Chand

- LinkedIn: https://linkedin.com/in/abhay-chand
- Portfolio: https://chndabhy.netlify.app/
- Email: chndabhy0164@gmail.com
