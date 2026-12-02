# PROJECT_CONTEXT.md — Sales 360 AWS

## 1. Project Overview

**Project:** Sales 360  
**Type:** Real-Time and Batch Data Engineering Platform  
**Cloud Provider:** Amazon Web Services (AWS)  
**Status:** Initial Setup

Sales 360 is a Data Engineering project designed to build a cloud-based platform that integrates batch and streaming data processing for sales data.

The platform combines data ingestion, processing, operational storage, analytical modeling and business intelligence.

## 2. Business Objective

Build a unified sales data platform capable of:

- Processing historical sales data through batch pipelines.
- Ingesting new sales events in real time.
- Maintaining operational sales records.
- Integrating batch and streaming data.
- Providing analytical datasets for business intelligence.

## 3. Data Source

**Primary Dataset:** Microsoft Sales Sample Dataset.

Source URL:

https://raw.githubusercontent.com/MicrosoftLearning/dp-data/main/sales.csv

The dataset will be used as the historical source for batch processing.

Streaming events will be generated using a Python producer to simulate new sales transactions.

## 4. Target Architecture

### Ingestion Layer
- Amazon API Gateway
- AWS Lambda
- Amazon Kinesis Data Streams

### Streaming Layer
- Amazon Kinesis Data Streams
- Amazon Kinesis Data Firehose
- AWS Lambda

### Operational Storage
- Amazon DynamoDB

### Data Lake
- Amazon S3
- RAW layer
- CURATED layer
- ARCHIVE layer

### Data Processing
- AWS Glue
- PySpark
- AWS Glue Data Catalog
- Amazon Athena

### Data Warehouse
- Amazon Redshift

### Business Intelligence
- Microsoft Power BI

### Monitoring
- Amazon CloudWatch

### Infrastructure
- AWS CloudFormation

## 5. Data Architecture

The platform will implement a Medallion-inspired architecture.

- **RAW:** Original ingested data, preserved for traceability and reprocessing.
- **CURATED:** Cleaned, validated and transformed datasets.
- **ARCHIVE:** Historical files retained for long-term storage when appropriate.

## 6. Data Warehouse Model

The analytical model will follow a Star Schema.

Planned tables:

### Fact Table
- FactSales

### Dimension Tables
- DimCustomer
- DimProduct
- DimDate

## 7. Technology Stack

| Category | Technology |
|---|---|
| Cloud | AWS |
| Programming | Python |
| Data Processing | PySpark |
| Query Language | SQL |
| Streaming | Amazon Kinesis |
| Data Lake | Amazon S3 |
| Data Catalog and ETL | AWS Glue |
| Operational Database | DynamoDB |
| Data Warehouse | Amazon Redshift |
| Query Engine | Amazon Athena |
| Infrastructure as Code | CloudFormation |
| Version Control | Git / GitHub |
| CI/CD | GitHub Actions |
| Business Intelligence | Power BI |
| Development Assistant | OpenAI Codex |

## 8. Development Environments

The project will maintain three independent environments:

- DEV
- TEST
- PROD

## 9. Development Principles

- Prioritize local development and testing.
- Minimize AWS resource consumption.
- Use modular Python scripts.
- Maintain SQL scripts separately from application code.
- Implement automated testing.
- Apply data quality validations.
- Use Infrastructure as Code.
- Maintain Git-based version control.
- Document relevant architectural decisions.

## 10. Project Roadmap

The implementation follows the roadmap defined in `Sales_360_AWS_Roadmap.txt`.

The project must progress sequentially through the defined stages.

No future stage should be implemented without explicit authorization.

## 11. Current Status

**Completed:**
- GitHub repository creation.
- Initial project directory structure.
- README.md.
- AGENTS.md.

**Current Stage:** Stage 0 — Project Setup.

**Next Task:** Create PROJECT_CONTEXT.md.

