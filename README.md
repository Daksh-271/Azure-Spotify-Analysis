# Azure Spotify Analytics

An end-to-end **cloud data engineering and business intelligence project** that transforms Spotify-related streaming data stored in an Azure SQL Database into curated analytical datasets and an interactive Power BI dashboard.

The project demonstrates the complete data journey from **cloud database ingestion and data lake storage to distributed transformation, analytical modeling, and business intelligence**.

---

## 1. Project Overview

The objective of this project is to build an end-to-end analytical data pipeline for Spotify-related streaming data and transform source data into a format that can support business analysis and decision-making.

The solution addresses two connected requirements:

1. Build a scalable and maintainable data pipeline for ingesting and transforming source data.
2. Build an analytical dashboard that helps understand streaming activity, user engagement, content performance, subscription behavior, and geographic trends.

The overall solution follows:

**Azure SQL Database → Azure Data Factory → Azure Data Lake Storage Gen2 → Databricks → Databricks SQL Warehouse → Power BI**

The final output is an interactive Power BI dashboard built on curated Gold-layer datasets.

---

## 2. Architecture

The project follows a layered cloud data architecture where source data is ingested into cloud storage, processed through multiple transformation layers, and finally served to Power BI for analytical consumption.

<img width="1672" height="941" alt="Architecture 2" src="https://github.com/user-attachments/assets/a8a0e955-774f-4d86-b08f-cc706c69494e" />


Architecture Components
Component					| Role
------------------------------------------------|-------------------------------------------------------------------------------------------------
Azure SQL Database				| Source database containing Spotify-related streaming data
Azure Data Factory				| Orchestrates and parameterizes data ingestion
Azure Data Lake Storage Gen2			| Stores data within the cloud data platform
Databricks					| Processes and transforms data across Bronze, Silver, and Gold layers
Unity Catalog					| Organizes and manages the Databricks analytical data environment
Databricks SQL Warehouse			| Provides the analytical serving layer for Power BI
Power BI					| Provides the semantic model, analytical calculations, dashboard, and business insights

---

**Architecture Diagram**

Add the final architecture diagram screenshot here.

---

## 3. Technology Stack
Category	        |	Technology		     |	Role
------------------------|------------------------------------|-------------------------------------------------
Cloud Platform	        |	Microsoft Azure		     |	Cloud infrastructure and data platform
Data Source		|	Azure SQL Database	     |	Source database
Orchestration		|	Azure Data Factory	     |	Data ingestion and pipeline orchestration
Cloud Storage		|	Azure Data Lake Storage Gen2 |	Data lake storage
Data Processing		|	Azure Databricks	     |	Data transformation and processing
Data Governance		|	Unity Catalog		     |	Data organization and governance
Analytical Serving	|	Databricks SQL Warehouse     |	Serves curated data to Power BI
Visualization		|	Power BI		     |	Analytical modeling and dashboarding
Query / Analytics	|	SQL			     |	Data querying and analytical transformations
Business Calculations	|	DAX			     |	Dynamic KPIs, comparisons, and insights
Metadata		|	JSON			     |	Drives metadata-based ingestion configuration

---

## 4. Data Source

The source of the project is an Azure SQL Database containing Spotify-related streaming data.

The source data represents different analytical entities required for the dashboard, including:

- **Users**
- **Tracks**
- **Artists**
- **Dates**
- **Streaming**

The Azure SQL Database acts as the starting point of the data pipeline.

The data is extracted through Azure Data Factory and moved into Azure Data Lake Storage Gen2 for downstream processing.

No database credentials, connection strings, access tokens, or other sensitive connection information are included in this repository.

---

## 5. Data Pipeline / Data Flow

The data pipeline is divided into several logical stages, from source ingestion through analytical consumption.

<h4>5.1 Ingestion:</h4>

Azure Data Factory is responsible for moving data from the Azure SQL Database into Azure Data Lake Storage Gen2.

A key engineering requirement of the project was to avoid creating separate hardcoded ingestion logic for every source table.

<h4>Metadata-Driven Ingestion:</h4>

The pipeline uses JSON metadata containing information about the source tables.

A parameterized approach is then used with a loop to process the tables dynamically.

Conceptually:<br>
> JSON Metadata<br>
      &emsp;&emsp;&emsp;&emsp;&darr;<br>
Parameterized ADF Pipeline<br>
      &emsp;&emsp;&emsp;&emsp;&darr;<br>
Loop through source tables<br>
      &emsp;&emsp;&emsp;&emsp;&darr;<br>
Azure SQL Database<br>
      &emsp;&emsp;&emsp;&emsp;&darr;<br>
Azure Data Lake Storage Gen2


This separates source configuration from the pipeline logic.

The approach improves maintainability because the pipeline does not need to be redesigned every time another configured source table needs to be processed.

The metadata-driven design was one of the major engineering challenges addressed in this project.

<h4>5.2 Bronze Layer</h4>

The Bronze layer represents the raw ingestion stage.

Data moved from the source system is initially stored in the data platform before further transformation.

The purpose of this layer is to maintain a raw representation of the ingested data that can be used as the foundation for downstream processing.

<h4>5.3 Silver Layer</h4>

The Silver layer prepares the ingested data for analytical use.

Processing at this stage includes data preparation and cleansing activities required before the data can be consumed by the analytical layer.

The Silver layer separates source-level data from the cleaned and standardized representation used by downstream transformations.

<h4>5.4 Gold Layer</h4>

The Gold layer contains the curated datasets used for analytical reporting.

The project organizes the Gold data into analytical entities including:

- dimuser
- dimdate
- dimtrack
- dimartist
- factstream

The Gold layer therefore provides a structured foundation for the Power BI semantic model.

The Gold datasets are organized within:<br>
spotify_catalog<br>
└── gold<br>
    &emsp;&emsp;&emsp;├── dimuser<br>
    &emsp;&emsp;&emsp;├── dimdate<br>
    &emsp;&emsp;&emsp;├── dimtrack<br>
    &emsp;&emsp;&emsp;├── dimartist<br>
    &emsp;&emsp;&emsp;└── factstream<br>

<h4>5.5 Analytical Consumption</h4>

The curated Gold-layer data is exposed through a Databricks SQL Warehouse.

Power BI connects to the SQL Warehouse and uses the curated data to build the analytical model, measures, visualizations, and dashboard.

This creates a clear separation between:

**Data Engineering Layer → Analytical Serving Layer → Business Intelligence Layer**

## 6. Cloud Services and Their Responsibilities
Service				|		Purpose in the Project
--------------------------------|------------------------------------------------------------------------------------------
Azure SQL Database		|	Provides the source Spotify-related streaming data
Azure Data Factory		|	Extracts and orchestrates movement of source data
Azure Data Lake Storage Gen2	|	Provides cloud storage for the data pipeline
Azure Databricks		|	Performs data processing and transformation
Unity Catalog			|	Organizes and manages the Databricks data environment
Databricks SQL Warehouse	|	Serves curated analytical data to Power BI
Power BI			|	Provides semantic modeling, calculations, visualization, and business insights

The services are used according to their respective responsibilities rather than treating the cloud platform as a collection of independent tools.

## 7. Data Transformation / Processing

Azure Databricks is used to transform the ingested data into curated analytical datasets.

The processing workflow follows the project's Bronze → Silver → Gold architecture.

**Bronze**

Raw ingested data is retained as the starting point for downstream processing.

**Silver**

Data is cleaned and prepared for analytical processing.

Source metadata that is not required for analytical consumption is removed during preparation.

For example, the source data includes SCD-related metadata such as:

- __START_AT
- __END_AT

The analytical dataset retains the relevant current records rather than exposing unnecessary source-system metadata to the BI layer.

**Gold**

The processed data is organized into analytical tables that represent users, dates, tracks, artists, and streaming events.

The Gold layer is designed specifically for downstream analytical consumption.

## 8. Data Model

The Power BI model uses a dimensional structure centered around streaming activity.

Core Tables
Table		|		Purpose
----------------|------------------------------------------------------------------
dimuser		|	User information including country and subscription type
dimdate		|	Date attributes used for time-based analysis
dimtrack	|	Track and album-related information
dimartist	|	Artist and genre information
factstream	|	Streaming activity and listening events

**Key Relationships**

The analytical model establishes relationships between the dimensions and the streaming fact table.


Conceptually:<br>
```text
                     dimdate
                        │
                        │
                      	▼
dimuser ─────────▶factstream◀───────── dimtrack
                                          	│
                                            │
                                          	▼
                                        dimartist
```

The factstream table acts as the central event table for streaming activity.

The model allows Power BI to analyze streaming behavior across:

- Time
- Users
- Tracks
- Artists
- Genres
- Countries
- Subscription types
- Devices

**Date Modeling**

The dedicated dimdate table is used for time-based analysis.

It contains attributes including:

- Date
- Day
- Month
- Year
- Weekday

This enables the dashboard to support analysis at different levels of the date hierarchy.

## 9. Pipeline Execution / Validation

The project was implemented and tested across the individual stages of the data pipeline.

The execution evidence demonstrates the movement of data through the platform and the successful generation of the analytical layer.

**Ingestion Pipeline Execution:**

<img width="1919" height="880" alt="ADF_Pipeline" src="https://github.com/user-attachments/assets/c7013593-eab0-4852-882c-04ac586d78b6" />
<br><br><br>
<img width="1465" height="601" alt="ADF_Pipeline_Internal" src="https://github.com/user-attachments/assets/33e2357b-0be7-4e4d-b293-00d2db4da4e4" />


This screenshot demonstrates the successful execution of the metadata-driven ingestion pipeline.

**Databricks Processing:**

<img width="1664" height="543" alt="Databricks_Jobs-Pipelines_1" src="https://github.com/user-attachments/assets/c9581a17-3e6c-4c9e-a2db-105051b92a1c" />
<br><br><br>
<img width="1662" height="912" alt="Databricks_Jobs-Pipelines_2" src="https://github.com/user-attachments/assets/8ed0fda7-3966-4c37-862e-8eee1d832354" />

This provides evidence that the transformation workflow was successfully executed.

**Silver Layer:**

<img width="438" height="774" alt="Databricks_Silver_Schema" src="https://github.com/user-attachments/assets/513a50d8-19fe-402f-92f5-8fdc2ff55160" />

This demonstrates the storage schema after transformations being applied to the data on Bronze Layer.

**Gold Layer:**

<img width="436" height="885" alt="Databricks_Gold_Schema" src="https://github.com/user-attachments/assets/81c26689-8cf1-4f79-ab35-4319324bc374" />

This demonstrates that the curated analytical datasets were created and organized in the Gold layer.

> These screenshots should be viewed as implementation evidence supporting the documented architecture rather than as decorative visuals.

## 10. Data Quality / Validation

Validation was performed during development to ensure that the analytical model behaved correctly under different filtering and analysis scenarios.

The Power BI model and dashboard were tested across different combinations of:

- Date selections
- Year and month selections
- Specific dates
- Subscription types
- Countries

Particular attention was given to dynamic comparison logic and filter behavior.

For example, KPI comparison logic was designed to distinguish between:

- The latest available day
- A selected analysis day
- The appropriate comparison day

The dashboard was also tested for cases where a selected country or filter combination did not contain streaming activity on the selected date.

This helped ensure that KPI calculations and comparison labels behaved appropriately instead of presenting misleading comparisons.

> Important: This section documents validations that were actually performed during dashboard development. It does not claim that a separate automated data-quality framework was implemented.

## 11. Analytics / Dashboard

The final consumption layer is an interactive Power BI dashboard designed around Spotify-related streaming analysis.

The dashboard combines KPI monitoring, trend analysis, content analysis, audience analysis, geographic analysis, and business insights.

**KPI Overview:**

The dashboard contains four primary KPIs:

- **Total Streams**
- **Unique Active Users**
- **Total Listening Hours**
- **Premium Share**

The KPI cards include dynamic reference comparisons and trend indicators.

<br>

**Trend Analysis**

The dashboard includes:

- KPI sparkline trends
- Streaming activity over time
- A 90-day streaming trend view

The trend analysis provides context around changes in streaming activity rather than displaying isolated KPI values.

<br>

**Content Analysis**

The dashboard analyzes content through:

- **Streams by Genre**
- **Top 10 Tracks**
- **Top Artists**
- **Genre × Track Length**

The Genre × Track Length analysis provides an additional perspective on listener engagement across different track-duration categories and genres.

<br>

**Audience Analysis**

The dashboard provides:

- **Subscription Mix**
- **Average Listening Duration by Device**

These visuals allow the analysis of listening behavior across subscription types and devices.

<br>

**Geographic Analysis**

The **Streams by Country** visual provides a geographic view of streaming activity.

The Country filter allows users to analyze the dashboard for individual markets.


<h3>Key Business Insights:</h3>

The dashboard contains a dedicated Key Insights section focused on business questions rather than simply repeating values already visible in the charts.

<br>

- **Content Engagement**

Business Question:
Which combinations of genre and track length are associated with stronger listener engagement?

The analysis uses the Genre × Track Length data to identify content combinations associated with higher average listening duration.

<br>

- **Content Concentration**

Business Question:
How dependent is streaming activity on a relatively small group of tracks and artists?

The analysis evaluates the contribution of highly consumed tracks and artists relative to overall streaming activity.

<br>

- **Market Opportunity**

Business Question:
Which markets demonstrate stronger engagement relative to their active-user base?

The analysis considers streaming activity relative to active users rather than relying only on total stream volume.

<br>

- **Premium Conversion Opportunity**

Business Question:
Where is there a larger audience of Free listeners that could represent a potential Premium conversion opportunity?

The analysis identifies markets with a high proportion of Free listeners.

This represents a potential addressable audience rather than a predicted conversion rate, since historical conversion data is not part of the dataset.

<br>

**Interactive Filtering**

The dashboard provides interactive filtering through:

- **Date / Period**
- **Subscription Type**
- **Country**

The Date Selector supports:

**Year → Month → Day**

The analytical behavior changes according to the selected period.

For example:
- Selecting a year provides year-level context.
- Selecting a year and month provides month-level context.
- Selecting a specific date provides day-level KPI analysis.
- Content-ranking visuals use an appropriate monthly/yearly context rather than treating a single day's activity as representative of content performance.

<br>

**Dashboard:**

<img width="1430" height="805" alt="Dashboard" src="https://github.com/user-attachments/assets/3eb06bcf-9774-4ffe-9516-b1848d1f0085" />


## 12. Key Learnings / Skills Demonstrated

This project demonstrates practical experience across the data engineering and business intelligence lifecycle.

**Data Engineering:**

- Cloud data ingestion
- Data pipeline orchestration
- Metadata-driven pipeline design
- Parameterized ingestion
- JSON-based metadata configuration
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Databricks data processing
- Medallion Architecture
- Bronze / Silver / Gold data layers

**Data Modeling & Analytics:**

- Dimensional data modeling
- Fact and dimension relationships
- Analytical data preparation
- Databricks SQL Warehouse
- Power BI semantic modeling
- DAX measures
- Dynamic KPI calculations
- Time-based analysis
- Interactive filtering

**Business Intelligence:**

- KPI design
- Trend analysis
- Content performance analysis
- Geographic analysis
- Subscription analysis
- Business-oriented insight generation
- Analytical dashboard design

The project demonstrates how these concepts work together as one end-to-end solution rather than as isolated technologies.

## 13. Project Outcome

The project transforms cloud-hosted source data into a **structured analytical platform and interactive business intelligence solution**.

The overall journey can be summarized as:
<br>
``` text
Azure SQL Database
        ↓
Data Ingestion
        ↓
Azure Data Lake Storage
        ↓
Bronze Layer
        ↓
Silver Layer
        ↓
Gold Layer
        ↓
Databricks SQL Warehouse
        ↓
Power BI Semantic Model
        ↓
Interactive Dashboard
        ↓
Business Insights
```

The final solution provides a centralized analytical view of:

- Streaming activity
- User engagement
- Content performance
- Geographic behavior
- Subscription patterns
- Device behavior
- Potential market opportunities

More importantly, the project demonstrates the connection between **data engineering architecture and business intelligence consumption**.

The engineering pipeline creates the foundation, while the analytical layer converts the processed data into information that can be explored and interpreted by business users.

## 14. Author
<h1>Daksh Patel</h1>

<h3>Data Analytics | Data Engineering | Business Intelligence</h3>

This project was developed as a portfolio project to demonstrate practical experience in building an end-to-end **cloud data engineering and business intelligence solution**, covering data ingestion, cloud storage, distributed processing, analytical data modeling, and interactive visualization.
