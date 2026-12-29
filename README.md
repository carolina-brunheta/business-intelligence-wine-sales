# Business Intelligence – Wine Sales

### An End-to-End Business Intelligence Solution with Microsoft Fabric, Power BI and Sales Forecasting

<p align="center">
  <img src="https://img.shields.io/badge/SQL-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power%20BI-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
</p>

## Project Overview

This project presents an end-to-end Business Intelligence solution developed for Casa do Vinho, an anonymized Portuguese wine cooperative, as part of the Master's in Information Management at NOVA IMS.

Developed across two academic courses (Business Intelligence I and II), the project aimed to transform fragmented operational sales data into an integrated analytical environment to support business performance monitoring and data-driven decision-making.

The solution combines data integration, data warehousing, dimensional modelling, interactive reporting and predictive analytics.

## Project Objectives

The main objectives were to:

- Design and implement an integrated Data Warehouse.
- Consolidate operational data from different business areas.
- Ensure data quality and consistency throughout the ETL process.
- Develop analytical models and interactive Power BI dashboards.
- Analyse sales performance, profitability and business trends.
- Forecast future sales using historical data.

## Methodology & Development

The project was developed in two consecutive phases.

**Phase 1 – Data Warehousing and Architecture**

- Analysed business requirements and source data.
- Designed a dimensional model based on a star schema.
- Implemented data ingestion and transformation using Microsoft Fabric Lakehouse and Dataflows.
- Developed the staging area and Data Warehouse.
- Implemented data quality and referential integrity checks.
- Applied a Type 2 Slowly Changing Dimension.
- Created pipelines to orchestrate the ETL process.

**Phase 2 – Analytics and Reporting**

- Configured the semantic model and relationships.
- Developed DAX measures and business KPIs.
- Built interactive Power BI dashboards and paginated reports.
- Implemented drill-through navigation and interactive filtering.
- Conducted sales, customer, product and geographical analysis.
- Developed sales forecasting models using Python and SARIMAX.

## Key Results

The project delivered an integrated Business Intelligence solution covering the complete analytical process, from data ingestion and transformation to reporting and forecasting.

The reporting environment includes analysis of:

- Overall sales performance and historical trends.
- Domestic and international markets.
- Product and customer performance.
- Profitability, margins and costs.
- Monthly sales forecasts for 2025.

The forecasting models used historical data from 2020–2024 to estimate Net Sales Value, Litres Sold and Units Sold for 2025.

## Technologies & Tools

- **Data Platform:** Microsoft Fabric, Lakehouse, Data Warehouse, Dataflows, Data Pipelines
- **Business Intelligence:** Power BI, DAX, Semantic Models
- **Data & Programming:** SQL, Python
- **Predictive Analytics:** SARIMAX
- **Methods:** ETL, Data Quality, Dimensional Modelling, Star Schema, Slowly Changing Dimensions

## Data Confidentiality

The project uses data provided by a real Portuguese wine organization. Casa do Vinho is a fictional name adopted to protect the organization's identity.

Original operational datasets are not publicly distributed due to confidentiality requirements. Some supplementary dimensional attributes were synthetically generated for academic purposes.

## Academic Context

Developed in 2026 as a collaborative academic project for Business Intelligence I and II, within the Master's in Information Management at NOVA IMS.

**Team Members:** Carolina Brunheta, Carolina Santos, Catarina Lameira and Madalena Sebastião.
