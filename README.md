# Vamsi Krishna Samavedam

### Data Engineer | Python · SQL · PySpark | AWS · Azure · Databricks · Snowflake

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vamsi-krishna-samavedam-9a3164205/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:samavedamvamsikrishna1@gmail.com)

## About Me

Data Engineer with 2+ years of combined professional and research experience in data integration, transformation, and analytics. I build scalable ETL/ELT pipelines, incremental lakehouse architectures, and dimensional data models using Python, SQL, PySpark, AWS, Azure, Databricks, and Snowflake.

My interests include distributed data processing, workflow orchestration, data quality, performance optimization, and recoverable data pipelines. My portfolio focuses on building reliable, analytics-ready data platforms with reproducible workflows and measurable validation results.

- Based in Manor, Texas, United States.
- M.S. in Computer Science, Texas State University — expected December 2026; GPA: 3.91/4.00.
- Seeking full-time Data Engineer and Analytics Engineer opportunities.

## Technical Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-008272?style=flat-square)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

| Category | Technologies & Skills |
| --- | --- |
| Programming & Query Languages | Python, SQL, PySpark, Spark SQL, T-SQL |
| Cloud Platforms | AWS (S3, Glue, Athena, DynamoDB, Lambda, Step Functions, EventBridge, SQS, SNS), Azure (Data Factory, ADLS Gen2, Databricks, Synapse Analytics), Microsoft Fabric |
| Databases & Warehousing | Snowflake, PostgreSQL, Azure SQL Database, DuckDB |
| Data Engineering & Lakehouse | ETL/ELT, Apache Spark, Apache Iceberg, Delta Lake, Unity Catalog, Medallion architecture, incremental loading, watermark-based ingestion, data validation, deduplication, entity resolution, idempotent processing |
| Orchestration & Data Modeling | Apache Airflow, dbt, dimensional modeling, star schema, fact and dimension tables |
| DevOps & Monitoring | Git, GitHub Actions, CI/CD, Docker, CloudFormation, CloudWatch |
| Libraries & Analytics | Pandas, NumPy, Splink, Power BI, REST APIs |

## Featured Projects

### [AWS Commerce Data Platform — Event-Driven & Recoverable Lakehouse](https://github.com/VamsiKrishnaSamavedam/aws-commerce-data-platform)

**Stack:** AWS S3, Glue, PySpark, Apache Iceberg, DynamoDB, Lambda, Step Functions, EventBridge, Athena, dbt

Production-style portfolio lakehouse for synthetic commerce data, designed for incremental processing, data quality, reliable orchestration, and controlled failure recovery.

```mermaid
flowchart LR
    A[Commerce datasets] --> B[S3 Bronze]
    B --> C[Glue / PySpark]
    C --> D[Iceberg tables]
    D --> E[dbt / Athena]
    F[EventBridge] --> G[Step Functions]
    G --> H[Lambda / DynamoDB ledger]
    H --> C
```

- Processed 18,000+ records across seven commerce datasets, with automated validation, deduplication, and rejected-record quarantine.
- Implemented incremental Iceberg MERGE workflows with SHA-256 batch verification and DynamoDB transactional watermarks; validated replay without duplicate records in controlled failure tests.
- Automated event-driven orchestration with Lambda, Step Functions, and EventBridge, integrating CloudWatch, dead-letter queues, and SNS alerts.
- Developed 14 dbt models, including seven dimensional marts, and four analytical SQL queries; reported 65 successful model and data-quality checks.

### [RetailPulse — Cloud Data Warehouse & Airflow Orchestration](https://github.com/VamsiKrishnaSamavedam/retailpulse-data-platform)

**Stack:** PostgreSQL, Python, AWS S3, Glue, PySpark, Snowflake, Apache Airflow, dbt, Power BI, Docker

End-to-end retail analytics platform integrating incremental ingestion, distributed processing, cloud warehousing, dimensional modeling, and business intelligence.

```mermaid
flowchart LR
    A[PostgreSQL] --> B[S3 Bronze]
    B --> C[Glue / PySpark]
    C --> D[S3 Silver]
    D --> E[Snowflake]
    E --> F[dbt Gold]
    F --> G[Power BI]
    H[Airflow] -. orchestrates .-> B
    H -. orchestrates .-> C
    H -. orchestrates .-> F
```

- Built PostgreSQL-to-S3 ingestion for a synthetic workload of 100K+ retail orders and related records across six tables, using composite timestamp and primary-key watermarks.
- Orchestrated a 10-task Apache Airflow DAG with six parallel AWS Glue jobs, automating extraction, warehouse refreshes, dbt transformations, and downstream validation.
- Developed 13 dbt models in Snowflake, including six dimensional marts, passing 43 automated data-quality tests and supporting a three-page Power BI report for sales, product, and customer analytics.

## Professional Experience

### Texas State University — Graduate Research Assistant
**Jun 2026 – Sep 2026 | San Marcos, TX**

Historical data integration, data quality, probabilistic entity resolution, and relational modeling. The research workflow covered 47,072 persona records across three historical datasets, with documented outputs of 44,995 identity-level people, 29,013 family clusters, and 16,281 validated family relationships.

### Accenture — Advance Associate Software Engineer
**Jan 2023 – Sep 2024 | Hyderabad, India**

Enterprise software engineering, data integration, production troubleshooting, and operational reliability.

## Education

| University | Degree | Dates |
| --- | --- | --- |
| Texas State University | M.S., Computer Science — GPA: 3.91/4.00 | Jan 2025 – Dec 2026 |
| GITAM University | B.Tech., Computer Science | Jun 2018 – Jul 2022 |

## Certifications

- Microsoft Certified: Fabric Data Engineer Associate
- Microsoft Certified: SQL AI Developer Associate

## Let's Connect

I'm interested in building scalable, reliable data platforms and collaborating on practical data engineering solutions.

[LinkedIn](https://www.linkedin.com/in/vamsi-krishna-samavedam-9a3164205/) · [Email](mailto:samavedamvamsikrishna1@gmail.com)
