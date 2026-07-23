# 🚖 BI sur Azure – NYC Taxi Analytics

End-to-end Business Intelligence project built on Microsoft Azure to ingest, transform, model and analyze New York City Taxi trip data using Azure Data Factory, Azure Data Lake Storage Gen2, Azure SQL Database and Power BI.

---

## 📌 Project Overview

This project demonstrates a modern cloud data pipeline following the Medallion architecture (Raw → Curated).

The workflow includes:

- Data ingestion
- Data storage in Azure Data Lake Storage Gen2
- Data transformation with Azure Data Factory
- Data modeling
- Loading data into Azure SQL Database
- Interactive dashboards with Power BI

---

## 🏗️ Architecture

```
NYC Taxi Dataset
        │
        ▼
Azure Data Lake Storage Gen2
        │
   Raw Container
        │
        ▼
Azure Data Factory
(Copy Activity + Data Flow)
        │
        ▼
Curated Container
        │
        ▼
Azure SQL Database
        │
        ▼
Power BI Dashboard
```

---

# ☁️ Azure Services

- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure SQL Database
- Azure SQL Server
- Resource Group
- Power BI Desktop

---

# 📂 Repository Structure

```
BI-sur-Azure-NYC-Taxi-Analytics
│
├── ARM/
│   ├── arm_template/
│   ├── linkedTemplates/
│   └── template.json
│
├── assets/
│   ├── creation-table-success.png
│   ├── data-flow-cleaning.png
│   ├── dash.png
│   ├── data-flow.png
│   ├── link-service.png
│   ├── networking-services.png
│   ├── pipeline-dat-interm.png
│   └── service-my-sourceGroup.png
│
├── data/
│
├── docs/
│
├── powerbi/
│
└── README.md
```

---

# 🔄 ETL Pipeline

## 1️⃣ Data Ingestion

- Download NYC Taxi dataset
- Store raw files in Azure Data Lake Storage Gen2

---

## 2️⃣ Data Transformation

Using Azure Data Factory Data Flow:

- Remove duplicates
- Handle null values
- Correct data types
- Filter invalid records
- Create calculated columns

Example:

```
Revenue = Fare Amount + Tip Amount
```

---

## 3️⃣ Curated Zone

The cleaned dataset is stored in the Curated container of Azure Data Lake Storage Gen2.

---

## 4️⃣ Data Modeling

The project follows a Star Schema model.

### Fact Table

- FactTrips

### Dimensions

- DimDate
- DimPickupLocation
- DimDropoffLocation
- DimPaymentType

---

## 5️⃣ Azure SQL Database

The curated data is loaded into Azure SQL Database where the analytical tables are created.

---

## 📊 Power BI Dashboard

The dashboard includes:

- Total Revenue
- Total Trips
- Average Tip
- Peak Hours
- Top Pickup Zones
- Top Drop-off Zones
- Payment Type Distribution

---

# 📷 Project Screenshots

## Azure Resources

![Azure Resources](assets/networking-services.png)

## Azure Data Factory

![ADF](assets/pipeline-dat-interm.png)

## Data Flow

![Data Flow](assets/data-flow.png)

## Data Cleaning

![Cleaning](assets/data-flow-cleaning.png)

## Linked Service

![Linked Service](assets/link-service.png)

## SQL Tables

![SQL](assets/creation-table-succes.png)

## Dashboard

![Dashboard](assets/dash.png)

---

# 🛠 Technologies

- Microsoft Azure
- Azure Data Factory
- Azure SQL Database
- Azure Data Lake Storage Gen2
- SQL
- Power BI
- Git
- GitHub

---

# 🎯 Learning Outcomes

- Cloud Data Engineering
- ETL Pipeline Development
- Data Cleaning
- Data Modeling
- SQL Database Design
- Business Intelligence
- Power BI Reporting
- Azure Services

---

# 👩‍💻 Author

**Manal Bessar**

Junior Data Analyst

GitHub

https://github.com/manalbessar-cpu

LinkedIn

(Add your LinkedIn profile)

---

## ⭐ Project Status

✅ Completed
