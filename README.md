# Spotify Data Engineering Pipeline :)
An end-to-end data engineering project that processes Spotify track data and explores a cloud-based data pipeline using Python, Prefect, Google Cloud Platform, Terraform, BigQuery, and Looker Studio.

## Project Overview

This project focuses on building a reproducible data pipeline for a large Spotify tracks dataset containing audio features and track metadata.

The workflow covers data ingestion, preprocessing, cloud storage, data warehousing, infrastructure provisioning, and analytics.

**Dataset:** [Spotify 1.2M+ Songs Dataset on Kaggle](https://www.kaggle.com/datasets/rodolfofigueroa/spotify-12m-songs)

The original dataset was curated by Rodolfo Figueroa.

## Architecture

The intended end-to-end workflow is:

1. **Data Source:** Spotify tracks dataset in CSV format.
2. **Data Processing:** Python and Pandas for data inspection, cleaning, and transformation.
3. **Workflow Orchestration:** Prefect for organizing and executing pipeline tasks.
4. **Cloud Storage:** Google Cloud Storage (GCS) for storing processed data in Parquet format.
5. **Data Warehouse:** Google BigQuery for analytical querying.
6. **Infrastructure as Code:** Terraform for provisioning cloud resources.
7. **Visualization:** Looker Studio for exploring analytical insights.

> The architecture and individual components should be verified against the current implementation before marking every stage as complete.

## Dataset

The dataset contains approximately 1.2 million Spotify tracks and 24 columns, including:

- Track and album metadata
- Artist information
- Danceability and energy
- Acousticness and instrumentalness
- Tempo, loudness, and duration
- Release year and release date

The dataset is inspected for data types, missing values, inconsistent values, and potential anomalies before downstream processing.

## Data Processing

The preprocessing workflow focuses on:

- Inspecting dataset structure and column data types.
- Identifying missing, invalid, or anomalous values.
- Cleaning track metadata where necessary.
- Standardizing selected numerical features.
- Converting processed data into Parquet format for efficient storage and downstream analytics.

Data corrections should be validated against the source rather than applied using assumptions.

## Infrastructure

Terraform configuration files are used to define Google Cloud resources, including:

- Google Cloud Storage bucket
- BigQuery dataset

Cloud project identifiers and other environment-specific configuration should be supplied through local configuration or environment variables rather than hardcoded credentials.

## Technology Stack

- **Language:** Python
- **Data Processing:** Pandas, PyArrow/Parquet
- **Orchestration:** Prefect
- **Cloud Platform:** Google Cloud Platform
- **Storage:** Google Cloud Storage
- **Data Warehouse:** BigQuery
- **Infrastructure as Code:** Terraform
- **Visualization:** Looker Studio
- **Version Control:** Git and GitHub

## Repository Structure

```text
spotify-data-pipeline/
├── Prefect/
│   ├── data/
│   ├── etl_gcs_to_bq.py
│   ├── etl_web_to_gcs.py
│   └── test.py
├── models/
│   └── staging/
├── macros/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── test.txt
├── tests/
├── requirements.txt
├── images/
└── README.md
```

*Adjust this structure to match the final files and folders in the repository.*

## Prerequisites

- Python 3.x
- Git
- Google Cloud account and a configured project
- Google Cloud CLI
- Terraform
- Appropriate Google Cloud IAM permissions

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Authenticate locally with Google Cloud:

```bash
gcloud auth application-default login
```

Initialize Terraform from the Terraform directory:

```bash
terraform init
```

Review the infrastructure plan before applying any changes:

```bash
terraform plan -var="project=YOUR_GCP_PROJECT_ID"
```

Apply infrastructure changes only after reviewing the plan and confirming the configuration:

```bash
terraform apply -var="project=YOUR_GCP_PROJECT_ID"
```

Pipeline execution commands should be documented here after verifying the actual script entry points and required configuration.

## Security

- Never commit service-account private keys, API tokens, passwords, or `.env` files containing secrets.
- Keep credentials outside the repository.
- Use Google Cloud Application Default Credentials or an appropriate workload identity.
- Review IAM permissions and Terraform configuration before provisioning resources.
- Avoid committing local state files or other sensitive Terraform artifacts.

## Project Status

This repository documents an end-to-end Spotify data engineering workflow. Individual pipeline stages, infrastructure provisioning, data quality checks, and analytics outputs should be validated as implementation progresses.

## Acknowledgements

- Dataset curated by [Rodolfo Figueroa](https://github.com/RodolfoFigueroa).
- Dataset source: [Spotify 1.2M+ Songs — Kaggle](https://www.kaggle.com/datasets/rodolfofigueroa/spotify-12m-songs).

## Author

**Abhishek Pandey**

- GitHub: [@Iammanan07](https://github.com/Iammanan07)
- LinkedIn: [Abhishek Pandey](https://www.linkedin.com/in/abhishek-pandeya025/)
