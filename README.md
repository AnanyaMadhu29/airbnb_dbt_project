# Airbnb Analytics Engineering Pipeline
 
An end-to-end Analytics Engineering project built using **dbt (Data Build Tool)** and **Snowflake** to transform raw Airbnb datasets into clean, analytics-ready models following modern ELT best practices.
 
> **Note:** This project was developed as part of the Nordquant Complete dbt Bootcamp(Udemy). The implementation, customization, testing, debugging, and deployment were completed as hands-on coursework to build production-style analytics engineering skills.
 
---
 
## Project Overview
 
This project demonstrates how raw Airbnb data can be transformed into reliable analytical datasets using dbt's modular architecture.
 
The pipeline includes:
 
- Source configuration
- Staging transformations
- Dimension models
- Fact tables
- Analytics marts
- Data quality testing
- Snapshots
- Reusable macros
- Documentation generation
 
---
 
## Tech Stack
 
- dbt Core
- Snowflake
- SQL
- YAML
- Jinja
- Git
- GitHub
 
---
 
## Project Architecture
 
```
Raw Airbnb Data
        │
        ▼
Source Models
        │
        ▼
Staging Models
        │
        ▼
Dimension Models
        │
        ▼
Fact Tables
        │
        ▼
Analytics Mart
```
 
---

## Input Schema
 
The project uses four primary datasets:
 
- **Listings** – Airbnb property details
- **Hosts** – Host information
- **Reviews** – Customer reviews
- **Full Moon Dates** – Seed data used for analytical transformations
 
![Input Schema](assets/input_schema.png)
 
--- 

## Example dbt Model
 
The project uses modular dbt models with Jinja templating (`ref()`) to build reusable transformations and dimensional models.
 
![Example dbt Model](assets/dim_listings_w_hosts.png)
 
 ---
 
## Project Structure
 
```
.
├── analyses
├── assets
├── macros
├── models
│   ├── dim
│   ├── fct
│   ├── mart
│   └── src
├── seeds
├── snapshots
├── tests
├── dbt_project.yml
├── packages.yml
└── README.md
```
 
---
 
## Features
 
✔ Source configuration using `source.yml`
 
✔ Modular SQL transformations
 
✔ Dimension and Fact model development
 
✔ Incremental model implementation
 
✔ Snapshot implementation for historical tracking
 
✔ Seed data management
 
✔ Data quality validation
 
✔ Generic and Singular Tests
 
✔ Custom SQL macros
 
✔ Reusable Jinja templates
 
✔ Version control using Git & GitHub
 
---
 
## Data Quality Checks
 
The project includes multiple dbt tests to ensure data reliability:
 
- Unique
- Not Null
- Relationships
- Accepted Values
- Generic Tests
- Singular Tests
 
---
 
## Snapshots
 
Implemented dbt snapshots to capture historical changes in source data using Slowly Changing Dimension (SCD Type 2) concepts.
 
---
 
## Assets
 
The repository includes the source schema diagram used during development.
 
---
 
## Skills Demonstrated
 
- Analytics Engineering
- Data Modeling
- ELT Development
- SQL Development
- dbt Core
- Snowflake
- Jinja Templating
- YAML Configuration
- Git Version Control
- Data Quality Testing
- Snapshot Management
 
---
 
## Repository
 
GitHub Repository:
 
https://github.com/AnanyaMadhu29/airbnb-analytics-engineering-pipline
 
---
 
## Author
 
**Ananya Madhu**
 
Senior Software Engineer | Aspiring Data Engineer
 
LinkedIn: https://www.linkedin.com/in/ananya-madhu-626474231/
