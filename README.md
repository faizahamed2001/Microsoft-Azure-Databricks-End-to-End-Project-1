# Microsoft-Azure-Databricks-End-to-End-Project-1

**📌 Project Overview**
This project demonstrates an end‑to‑end ETL pipeline implemented using the Medallion Architecture (Bronze, Silver, Gold layers). It covers key data engineering concepts such as data ingestion, transformation, star schema modeling, and Slowly Changing Dimensions (SCD Type 1 and Type 2).


**🏗️ Architecture**
The pipeline is designed using the Medallion Architecture, consisting of three layers:

**🥉 Bronze Layer**
Raw data is ingested from source systems (CSV files)
Data sources include Orders and Products
Data is stored in its original format with minimal transformation
Serves as the foundation for downstream processing

**🥈 Silver Layer**
Data from the Bronze layer is cleaned, validated, and transformed
Business rules and data quality checks are applied
Data is standardized and structured for further processing
Ensures consistency and reliability

**🥇 Gold Layer**
Data is further transformed into a Star Schema
Fact tables (e.g., Orders)
Dimension tables (e.g., Customers, Products)

**Implements:**
✅ SCD Type 1 (overwrite changes)
✅ SCD Type 2 (historical tracking)


Designed for analytics, reporting, and business intelligence


**⚙️ Key Features**
✅ End-to-end ETL pipeline
✅ Medallion Architecture (Bronze → Silver → Gold)
✅ Star Schema implementation
✅ SCD Type 1 & Type 2 handling
✅ Scalable data processing using Delta tables


**📊 Final Output**
Structured and curated data stored in Delta tables
Ready for:
📈 Business analytics
🤖 Machine learning
📊 Reporting (e.g., Power BI)


**🔁 Data Flow Summary**
CSV Source (Orders, Products)
        ↓
Bronze Layer (Raw Data)
        ↓
Silver Layer (Cleaned & Transformed)
        ↓
Gold Layer (Star Schema + SCD)
        ↓
Analytics / BI / ML


**🧠 Conclusion**
This project showcases how raw, unstructured data from source systems can be transformed into high-quality, analytics-ready datasets using modern data engineering practices and architecture.

<img width="532" height="247" alt="image" src="https://github.com/user-attachments/assets/e9894398-75ac-478f-92e5-1a39d9ff5c6b" />


