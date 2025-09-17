# NYC Taxi Data Pipeline

End-to-end project for ingestion, processing, modeling, and exposure of New York City Taxi public datasets (NYC Taxi & Limousine Commission - TLC).

## Objective
Build a reproducible data solution that enables:
1. Ingesting NYC Taxi public datasets.
2. Processing and storing them in a structured analytical model.
3. Orchestrating transformations with workflow tools (Airflow or Mage).
4. Exposing the data through a Streamlit application with a natural language interface.
5. (Optional) Creating dashboards in Power BI for business insights.
6. Deploying the entire infrastructure using Terraform.

---

## Project Structure
```text
nyc-taxi-data-pipeline/
├── data/          # Raw data storage in the cloud
├── notebooks/     # Exploratory notebooks with Spark
├── dags/          # Airflow or Mage pipelines
├── models/        # Data schemas and models
├── api/           # Streamlit application with chat
├── dashboards/    # Power BI reports
├── infra/         # Infrastructure as Code (Terraform)
└── README.md
```

## Technologies
- **Ingestion and Processing:** Apache Spark  
- **Cloud Storage:** AWS S3 / Azure Blob / GCP GCS  
- **Structured Data Storage:** Snowflake / Delta Lake / BigQuery  
- **Orchestration:** Apache Airflow / Mage  
- **Data Exposure:** Streamlit (natural language queries)  
- **Visualization:** Power BI  
- **Infrastructure as Code:** Terraform  

---

## Implementation Steps

### 1. Data Acquisition
- Download public datasets from [NYC TLC](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf).  
- Validate structure, formats, and volume (Yellow Taxi, Green Taxi, FHV, etc.).

### 2. Cloud Infrastructure
- Set up cloud storage on the chosen provider (e.g., S3, Blob Storage, GCS).  
- Organize buckets/folders by dataset and ingestion date.

### 3. Ingestion and Modeling
- Use **Apache Spark** to load raw data into the cloud storage.  
- Design an **analytical data model** (star schema or snowflake schema).  
- Persist the data in Snowflake, Delta Lake, or BigQuery.

### 4. Processing and Transformation
- Build ETL pipelines using **Airflow** or **Mage**.  
- Clean, enrich, and standardize the datasets.  
- Ensure modularity and scalability of transformations.

### 5. Data Exposure with Streamlit
- Develop a Streamlit application to answer natural language questions.  
- Connect queries to the structured database.  
- Example: *"How many trips took place in January 2023?"*

### 6. Visualization with Power BI (Optional)
- Build dashboards with key business metrics:  
  - Trips by zone and date  
  - Revenue per taxi type  
  - Average trip distance and duration  

### 7. Infrastructure as Code
- Implement **Terraform** to provision cloud resources.  
- Provide reusable scripts for redeployment.  
- Document variables, outputs, and dependencies.

---

## Expected Outcomes
- End-to-end data pipeline from raw datasets to insights.  
- Interactive Streamlit application for querying the data.  
- Power BI dashboards with business KPIs.  
- Fully replicable infrastructure with Terraform.

---

## Authors
- Jhonatan Smith García  
- [Add collaborator name here]  

---

## Project Flow (Mermaid Diagram)
```mermaid
flowchart LR
    A["NYC TLC Public Datasets"] --> B["Cloud Storage (S3 / Blob / GCS)"]
    B --> C["Apache Spark Ingestion"]
    C --> D["Structured Storage (Snowflake / Delta Lake / BigQuery)"]
    D --> E["Orchestration (Airflow / Mage)"]
    E --> F["Streamlit App (Natural Language Queries)"]
    E --> G["Power BI Dashboards"]
    H["Terraform Scripts"] --> B
    H --> D
    H --> E
```

