# Google Cloud Associate Data Practitioner
### Study Notes & Certification Preparation

A personal collection of notes, key concepts, Google Cloud services, and exam preparation material for the **Google Cloud Associate Data Practitioner** certification.

---

## 📚 Table of Contents

1. [Data Types](#1-data-types)
2. [Data Quality](#2-data-quality)
3. [Data Processing Approaches](#3-data-processing-approaches)
4. [Data File Formats](#4-data-file-formats)
5. [Data Storage Solutions](#5-data-storage-solutions)
6. [Data Storage Locations](#6-data-storage-locations)
7. [Data Transfer Services](#7-data-transfer-services)
8. [Data Extraction & Ingestion Tools](#8-data-extraction--ingestion-tools)
9. [Data Transformation & Processing Tools](#9-data-transformation--processing-tools)
10. [Machine Learning Tools](#10-machine-learning-tools)
11. [Machine Learning Lifecycle](#11-machine-learning-lifecycle)
12. [Data Visualization](#12-data-visualization)
13. [IAM](#13-iam-identity-and-access-management)
14. [Principle of Least Privilege](#14-principle-of-least-privilege)
15. [IAM Role Types](#15-iam-role-types)
16. [Cloud Storage Access Control](#16-cloud-storage-access-control)
17. [Cloud Storage Visibility](#17-cloud-storage-visibility)
18. [Encryption](#18-encryption)
19. [Monitoring & Logging](#19-monitoring--logging)
20. [Data Lifecycle Management](#20-data-lifecycle-management)
21. [High Availability vs Disaster Recovery](#21-high-availability-vs-disaster-recovery)
22. [Cost Optimization](#22-cost-optimization)
23. [Extra](#23-extra)

---

## 1. Data Types

| Type | Description | Examples |
|---|---|---|
| **Structured** | Data organized in rows and columns with a predefined schema | BigQuery, Cloud SQL, Spanner tables |
| **Semi-Structured** | Data contains structure but does not require a fixed schema | JSON, Avro, XML |
| **Unstructured** | Data without a predefined schema | Images, videos, documents |

---

## 2. Data Quality

| Dimension | Description |
|---|---|
| **Accuracy** | Data correctly represents reality. |
| **Completeness** | Required data is present. |
| **Consistency** | Data is the same across systems. |
| **Validity** | Data follows expected formats and rules. |
| **Timeliness** | Data is available when needed. |

---

## 3. Data Processing Approaches

### ETL — Extract, Transform, Load

Data is transformed before loading into the target system.

> **Best for:** Complex transformations before loading, strict data governance/privacy, legacy systems.

### ELT — Extract, Load, Transform

Data is loaded first and transformed inside the destination.

> **Best for:** Large-scale data analytics, rapid data ingestion, scalable cloud analytics, machine learning pipelines.

### ETLT — Extract, Transform, Load, Transform

Use when both pre-load and post-load transformations are required.

---

## 4. Data File Formats

| Format | Characteristics | Best for |
|---|---|---|
| **CSV** | Simple, human-readable | Simple tabular data |
| **JSON** | Supports nested structures, semi-structured | APIs |
| **Apache Avro** | Row-oriented, schema included | Streaming, data exchange |
| **Apache Parquet** | Columnar, compressed, optimized for analytics | BigQuery, Data Lakes, analytics workloads |

---

## 5. Data Storage Solutions

### 🗄️ Cloud Storage

Object storage for files and objects.

**Best for:** Data Lakes, backups, raw files, images/videos.

**Important Concepts**

- **Storage Classes**

  | Class | Typical Access Pattern |
  |---|---|
  | Standard | Frequent access |
  | Nearline | Infrequent access |
  | Coldline | Rare access |
  | Archive | Very rare access |

- **Autoclass:** Automatically changes storage classes based on access frequency.

### 📊 BigQuery

Serverless Data Warehouse.

**Best for:** Large-scale analytics, aggregations, reporting, and handling petabytes of data.

**Important Concepts**

| Concept | Description |
|---|---|
| **Partitioning** | Organizes a table into partitions to reduce scanned data and query costs. |
| **Partition Expiration** | Automatically deletes old partitions. |
| **Clustering** | Organizes data within partitions based on selected columns to improve query performance. |
| **Materialized Views** | Precomputed query results that refresh automatically and improve performance for frequently used queries. |
| **Scheduled Queries** | Automatically execute queries on a defined schedule. |

**Recovery Options**

- **Time Travel:** Recover recently changed or deleted data.
- **Fail-safe:** Additional recovery period after Time Travel.
- **Table Snapshot:** Point-in-time copy of a table.
- **Table Clone:** Lightweight copy of a table.
- **Scheduled Export:** Export data for backup purposes.

### 🗃️ Cloud SQL

Managed relational database supporting MySQL, PostgreSQL, and SQL Server.

**Best for:**
- Traditional applications.
- SQL support.
- ACID transactions.
- Storage scaling (up to 64 TB).
- Integration with BI tools.

### 🌍 Cloud Spanner

Globally distributed relational database.

**Best for:**
- SQL support.
- ACID transactions.
- Horizontal scaling.
- Strong consistency.
- Multi-region availability.
- Massive scale.

### 📄 Firestore (formerly Datastore)

NoSQL document database.

**Best for:**
- Mobile apps.
- Web apps.
- Real-time apps.
- Autoscaling.
- Rapidly growing workloads.

### 📈 Bigtable

NoSQL wide-column database.

**Best for:**
- IoT.
- Telemetry.
- Time-series data.
- Low-latency access at massive scale.

---

## 6. Data Storage Locations

| Location | Description | Typical Use |
|---|---|---|
| **Zonal** | Stored in one zone | Lower availability |
| **Regional** | Stored across multiple zones in one region | Most common choice |
| **Dual-Region** | Stored across two regions | Disaster recovery |
| **Multi-Region** | Stored across multiple geographic regions | High availability |

> **Turbo Replication:** Improves replication speed between regions.

---

## 7. Data Transfer Services

### Storage Transfer Service

Transfers data between storage systems.

**Best for:** Scheduled transfers and large-scale migrations.

**Important Concepts**
- **Supported Sources:** GCS, AWS, Azure, HTTP, on-premises sources.
- **Dedicated Interconnection:** Provides sustained bandwidth, potentially tens of Gbps.

### BigQuery Data Transfer Service

Loads data into BigQuery from supported sources.

**Important Concepts**
- **Supported Sources:** BigQuery datasets, Cloud Storage, Google Ads, YouTube.

### Transfer Appliance

Physical appliance shipped by Google.

**Best for:** Situations where network bandwidth is insufficient and petabyte-scale migration is required.

### gcloud Storage Command-Line Tool

Command-line tool for managing and transferring objects between local storage and Cloud Storage.

---

## 8. Data Extraction & Ingestion Tools

### Storage Transfer Service

See [Data Transfer Services](#7-data-transfer-services).

### BigQuery Data Transfer Service

See [Data Transfer Services](#7-data-transfer-services).

### Database Migration Service (DMS)

Migrates databases to Google Cloud, usually to Cloud SQL.

**Best for:**
- High-volume database migrations.
- Minimal downtime.
- Continuous replication.

### Pub/Sub

Real-time messaging and event transportation service.

**Best for:** Streaming events, logs, IoT data, and application messages between systems.

**Important Concepts**

| Component | Description |
|---|---|
| **Publisher** | Sends messages to a topic. |
| **Topic** | Channel through which messages are published. |
| **Subscription** | Receives messages from a topic. |
| **Subscriber** | Consumes messages through a subscription. |
| **Filtering** | Filters messages at the subscription level. |
| **Dead-Letter Topic** | Preserves repeatedly failing messages for inspection and diagnosis. |
| **Flow Control** | Controls message delivery based on what the subscriber can handle. |
| **Drain Flag** | Allows a pipeline to process its remaining in-flight data before making changes. |

---

## 9. Data Transformation & Processing Tools

### Cloud Composer (Managed Apache Airflow)

Workflow orchestration service for scheduling and coordinating data pipelines.

**Best for:** Orchestrating multiple services and pipeline tasks.

**Important Concepts**
- If a task fails, we can clear that task's state in the Airflow UI and prompt Composer to continue from there.

### Dataproc (Managed Apache Spark)

Service for running Spark and Hadoop workloads.

**Best for:** Complex transformations and managed cluster operations (scaling, cluster management).

**Important Concepts**
- **Dataproc Serverless:** More Google-managed than traditional Dataproc clusters.

### Dataflow

Serverless data processing service supporting both batch and streaming.

**Best for:**
- Real-time streaming.
- Large-scale batch processing.
- Fully managed processing.
- Autoscaling.

**Implementation Options**
- Templates.
- Dataflow Builder (UI).
- Custom Apache Beam pipelines (Python supported), suitable for processing large datasets.

### Dataform

SQL-based service for processing data in BigQuery.

**Best for:** SQL-centric data transformations and building data models in BigQuery.

**Important Concepts**
- Repository.
- Workspace.
- Git integration.
- SQLX files.

### Data Fusion

Visual, low-code/no-code service for building data integration pipelines.

**Best for:**
- Minimal coding.
- Visual pipeline development.
- Complex transformations.
- Multiple data sources.

**Important Concepts**
- Uses Dataproc (Apache Spark) clusters behind the scenes for execution.

### Cloud Scheduler

Triggers jobs on a defined schedule.

---

## 10. Machine Learning Tools

### BigQuery ML (BQML)

Allows users to create and run machine learning models directly in BigQuery using SQL, without moving data to another ML platform.

**Best for:**
- Classification.
- Regression.
- Forecasting.
- Predictions on data already stored in BigQuery.
- Minimal ML expertise.

### AutoML

Low-code/no-code approach to machine learning where Google automates much of the model-building process.

**Best for:**
- Users with limited ML knowledge.
- Labeled data.
- Quickly building models.

### Reducing Overfitting

- Increase training data.
- Increase regularization.
- Reduce model complexity.

### Reasons to Use Unsupervised Learning

- Unbalanced sample.
- Future anomalies are expected to be similar to anomalies in the sample.

### Dialogflow (ES or CX)

Used to create chatbots and conversational interfaces.

---

## 11. Machine Learning Lifecycle

| Stage | Description |
|---|---|
| **1. Problem Definition** | Define the business problem and what you want the model to predict. |
| **2. Data Collection** | Gather relevant data from databases, files, APIs, applications, etc. |
| **3. Data Preparation** | Clean data, handle missing values, remove duplicates, transform features. |
| **4. Data Exploration** | Analyze patterns, distributions, correlations, and outliers. |
| **5. Model Training** | Train the ML algorithm using the prepared data. |
| **6. Model Evaluation** | Measure how well the model performs using appropriate metrics. |
| **7. Deployment** | Make the trained model available for predictions. |
| **8. Monitoring** | Monitor model performance and data/model drift over time. |

---

## 12. Data Visualization

### Looker

Business Intelligence (BI) and data visualization platform for exploring data, creating dashboards, and generating reports.

**Best for:**
- Interactive dashboards.
- Business reporting.
- Creating metrics.

**Important Concepts**

| Concept | Description |
|---|---|
| **Looker (LookML)** | Data modeling and exploration. Measures are aggregated fields computed at query time. |
| **Looker Studio** | Creates user-friendly dashboards and reports. |
| **Dashboard Filter** | Allows users to narrow displayed results. |
| **User Attribute** | Supplies a value associated with a user or group. |
| **access_filter** | Enforces user-specific row restrictions in an Explore. |
| **Custom Field** | You can create fields even without Developer privileges. |
| **Explore** | Can combine multiple metrics and filters. |

### BigQuery Notebooks

Interactive environment for combining SQL and Python to explore and visualize data stored in BigQuery.

**Best for:**
- Data exploration.
- Running SQL queries.
- Python-based analysis.

---

## 13. IAM (Identity and Access Management)

Controls who can access which resources and what actions they can perform.

**Core Components**

- **Identities:** Users, service accounts, groups.
- **Roles:** Collections of permissions.
- **Policies:** Bind identities to roles on resources.

### Service Accounts

Special Google accounts used by applications and services rather than people.

**Best for:** Allowing workloads to authenticate and access Google Cloud resources.

### Analytics Hub

Allows you to create a private exchange for securely sharing datasets with other teams.

---

## 14. Principle of Least Privilege

Grant only the permissions required to perform a task.

- Grant specific roles rather than broad access.
- Prefer predefined roles over basic roles.
- Apply permissions at the smallest appropriate scope.
- Use IAM Conditions when access needs additional restrictions.

---

## 15. IAM Role Types

| Role Type | Description | Best for |
|---|---|---|
| **Basic** | Broad roles: Owner (full control), Editor (modify resources), Viewer (read-only access). | Simple environments/testing; generally not recommended for production. |
| **Predefined** | Google Cloud-managed roles with specific, logically grouped permissions for particular services/resources. | Least-privilege access and production environments. |
| **Custom** | User-defined roles containing specific sets of permissions. | Situations where predefined roles do not meet requirements. |

---

## 16. Cloud Storage Access Control

### Uniform Bucket-Level Access

Access is controlled through IAM at the bucket level; object ACLs are disabled.

**Best for:** Simplified and consistent access management.

### Fine-Grained Access

Uses IAM and object ACLs to control access to individual objects.

**Best for:** Situations requiring object-level access control.

---

## 17. Cloud Storage Visibility

| Visibility | Description |
|---|---|
| **Public** | Objects can be accessed by anyone on the internet. |
| **Private** | Objects are accessible only to authorized identities. |

---

## 18. Encryption

### Encryption Types

- **Encryption at Rest:** Protects data while stored on storage systems.
- **Encryption in Transit (In Flight):** Protects data while transferred between systems.

### Google Cloud Encryption Key Management

| Key Type | Description | Best for |
|---|---|---|
| **GMEK** (Google-Managed Encryption Key) | Google automatically manages encryption keys. | Simplicity and most common use cases. |
| **CMEK** (Customer-Managed Encryption Key) | Customer controls the keys using Cloud KMS. | Compliance, regulatory requirements, and greater control over keys. |
| **CSEK** (Customer-Supplied Encryption Key) | Customer provides the encryption key to Google Cloud. | Situations requiring the customer to supply the key. |

### Cloud KMS

Managed service for creating, storing, controlling, and managing cryptographic keys. Used with CMEK.

### AEAD (Authenticated Encryption with Associated Data)

Encryption functions that can perform column-level encryption.

---

## 19. Monitoring & Logging

### Cloud Monitoring

Collects metrics and provides dashboards and alerts.

**Best for:** Monitoring system health and performance.

### Cloud Logging

Collects and analyzes logs from applications and services.

**Best for:** Troubleshooting, debugging, and auditing.

---

## 20. Data Lifecycle Management

### Cloud Storage

- **Lifecycle Rules:** Automatically delete objects or change their storage class based on conditions such as age.
- **Retention Policy (Event-Based Holds):** Objects in the bucket cannot be deleted or replaced until they have been stored for at least a specified period.
- **Bucket Lock:** Permanently locks the retention policy so it cannot be removed or shortened.

### BigQuery

- **Table Expiration:** Automatically deletes tables after a specified period.

---

## 21. High Availability vs Disaster Recovery

| Concept | Description | Goal |
|---|---|---|
| **High Availability (HA)** | Keeps services available during failures (keep running). | Minimize downtime. |
| **Disaster Recovery (DR)** | Enables data and services to be restored after a disaster (recover after failure). | Recover from data loss. |

### Recovery Objectives

- **RTO (Recovery Time Objective):** Maximum downtime the application can tolerate.
- **RPO (Recovery Point Objective):** Maximum acceptable data loss window.

---

## 22. Cost Optimization

- Use appropriate Cloud Storage classes.
- Use partitioned and clustered BigQuery tables.
- Query only required columns and partitions.
- Delete unused resources.
- Use lifecycle rules and table expiration.

---

## 23. Extra

| Service / Concept | Description |
|---|---|
| **Cloud Data Loss Prevention (DLP) API** | Provides managed, up-to-date detection and de-identification for sensitive data such as names. |
| **Audit Logs** | Provide detailed records of API calls, including table reads and query jobs, with user identity and timestamps. |
| **Apache Kafka** | Designed for real-time messaging and data integration. |
| **Cloud Dataprep** | Used to identify null values and prepare data. |

---

<p align="center">
  <i>Google Cloud Associate Data Practitioner — Study Notes</i>
</p>
