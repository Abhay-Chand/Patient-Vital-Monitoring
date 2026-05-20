# ⚙️ Patient Vital Monitoring

An end-to-end real-time healthcare **Data Engineering Project** built on **Google Cloud Platform (GCP)** using **Medallion Architecture (Bronze, Silver, Gold layers)**. The system processes patient vital data through scalable ETL pipelines, supports continuous data growth, and delivers insights through a **Power BI dashboard**.

---

# 🚀 Project Overview

This project simulates a real-world healthcare data platform where patient vital records are:

- Ingested in **real-time**
- Processed through a multi-layer Data Lake architecture
- Cleaned and transformed using ETL pipelines
- Stored in analytics-ready formats
- Continuously updated as new data increases
- Visualized using Power BI dashboards

The pipeline is deployed on **GCP** and is designed to be **scalable**, meaning as data volume increases, the system automatically handles and processes it efficiently.

---

# 🏗️ End-to-End Architecture

```text
Real-Time Patient Data Stream
            ↓
┌────────────────────┐
│ Data Ingestion     │
│ Python ETL        │
└────────────────────┘
            ↓
┌────────────────────┐
│ Bronze Layer      │
│ Raw Data Storage  │
└────────────────────┘
            ↓
┌────────────────────┐
│ Silver Layer      │
│ Cleaned Data      │
└────────────────────┘
            ↓
┌────────────────────┐
│ Gold Layer        │
│ Analytics Ready   │
└────────────────────┘
            ↓
┌────────────────────┐
│ BigQuery          │
│ Scalable Storage  │
└────────────────────┘
            ↓
┌────────────────────┐
│ Power BI Dashboard│
│ Live Insights     │
└────────────────────┘
```

---

# ⚡ Key Features

- Real-time healthcare data ingestion
- Fully automated ETL pipeline
- Medallion Architecture (Bronze, Silver, Gold)
- Cloud-native deployment on GCP
- Scalable system that grows with data volume
- BigQuery-based analytics engine
- Interactive Power BI dashboards
- End-to-end production-style data pipeline

---

# ☁️ GCP Services Used

| Service | Purpose |
|----------|---------|
| Google Cloud Platform (GCP) | Cloud infrastructure |
| Cloud Storage | Data Lake storage |
| BigQuery | Scalable data warehouse |
| Python | ETL processing |
| SQL | Data transformation |
| Power BI | Visualization & reporting |

---

# 🛠️ Tech Stack

```text
Python • GCP • BigQuery • SQL • Pandas • Power BI • ETL Pipelines
```

---

# 🔄 Pipeline Workflow

## 🥉 Bronze Layer
- Raw patient data ingestion in real-time
- Stores unprocessed data
- Acts as source of truth

## 🥈 Silver Layer
- Data cleaning and validation
- Handles missing values & inconsistencies
- Standardized structured data

## 🥇 Gold Layer
- Aggregated analytics-ready data
- Business and healthcare insights
- Optimized for reporting

---

# 📊 Power BI Dashboard

An interactive **Power BI dashboard** is connected to the Gold layer for real-time healthcare insights.

### Features:
- Patient health trend analysis
- KPI monitoring (vitals tracking)
- Dynamic filters & slicing
- Real-time updated visuals as data increases

---

# 📈 Scalability & Real-Time Processing

- Built for **real-time data ingestion**
- System automatically handles increasing data volume
- GCP ensures elastic scalability
- BigQuery enables fast querying on large datasets
- Architecture supports continuous data growth without performance issues

---

# 🚀 Deployment

- Fully deployed on **Google Cloud Platform**
- Real-time pipeline execution
- Scalable cloud-based storage & processing
- End-to-end automated workflow from ingestion → dashboard

---

# 📌 Use Cases

- Patient monitoring systems
- Hospital analytics platforms
- Real-time healthcare dashboards
- Scalable healthcare data warehouses
- Clinical decision support systems

---

# 📬 Contact

## Abhay Chand

- LinkedIn: https://linkedin.com/in/abhay-chand
- Portfolio: https://chndabhy.netlify.app/
- Email: chndabhy0164@gmail.com
