# WGU-udacity-data-pipelines-project

This repository contains the final project for the **Udacity Data Engineering Nanodegree**, demonstrating the design and implementation of a data pipeline using **Apache Airflow** and **Amazon Redshift**.

---

## 🗂 Project Overview

This project models a data pipeline that:
- **Stages** JSON logs from Amazon S3 to Amazon Redshift
- **Transforms** and loads them into a star schema with one fact table and four dimension tables
- **Validates** data using custom quality checks

The pipeline is built and orchestrated using **Apache Airflow**, running inside Docker containers.

---

## 📁 Repository Structure

airflow-docker/
├── dags/
│ └── final_project.py # Main DAG definition
│ └── udacity/common/*.py # SQL statements
├── plugins/
│ ├── helpers/sql_queries.py # SQL helper class
│ └── final_project_operators/ # Custom operators
│ ├── stage_redshift.py
│ ├── load_fact.py
│ ├── load_dimension.py
│ └── data_quality.py
├── create_tables.sql # DDL for Redshift tables
├── docker-compose.yaml # Docker environment


---

## 🚀 How to Run the Project

1. **Start the Airflow environment**:
   ```bash
   docker-compose up
2. Access the Airflow UI:
  http://localhost:8080
3. Trigger the DAG named final_project from the UI or CLI.
4. Monitor task status in the Graph View.

✅ DAG Flow

The DAG is designed with clear task dependencies and follows this structure:
start_execution
   ├── stage_events
   ├── stage_songs
        └── load_songplays_fact
              ├── load_user_dim
              ├── load_song_dim
              ├── load_artist_dim
              └── load_time_dim
                     └── run_data_quality_checks
                             └── end_execution

🧪 Data Quality Checks

The DAG includes a custom DataQualityOperator, which:

Confirms non-zero row counts in fact and dimension tables

Raises exceptions if any table fails validation

📦 Requirements

Docker & Docker Compose

Python 3.7+

Apache Airflow (pre-installed via Docker)

Udacity Redshift cluster & S3 credentials

📚 Credit

Starter code and project instructions provided by Udacity
.

Project completed by Anne‑Bernadette Maness.
