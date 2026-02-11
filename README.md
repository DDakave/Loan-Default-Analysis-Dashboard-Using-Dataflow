## Loan Default Analysis – Power BI Dataflow Project
This project demonstrates an end-to-end Power BI solution using **Power BI Dataflows** to analyze loan default–related data.  
The focus is on building a **scalable and reusable data model** using Power BI Service, SQL Server, and DAX.

## Tools & Technologies
- Power BI Desktop & Power BI Service
- Power BI Dataflow (Gen1)
- Microsoft SQL Server
- On-Premises Data Gateway
- DAX
- SQL

## Key Features
- Centralized data preparation using Power BI Dataflow
- Securely connect on-premises SQL Server to Power BI Service
- Interactive dashboards with loan and income insights
- Year-over-Year (YoY) and Year-to-Date (YTD) analysis
- Reusable dataset for reporting

##  Dataflow & ETL Process
1. Created a dedicated **Power BI Workspace**
2. Installed **On-Premises Data Gateway (Standard Mode)**
3. Created a **Power BI Dataflow (Gen1)** in Power BI Service
4. Connected Dataflow to **SQL Server Database**
5. Defined tables and loaded data
6. Performed transformations:
   - Data type validation
   - Null value checks
   - Error handling
7. Saved and refreshed the Dataflow
8. Connected Power BI Desktop to the Dataflow as a data source

##  Data Preparation
- Verified column data types and null values in **Power Query Editor**
- Updated date column data type to **DateTime** in Power BI Service
- Renamed report pages and added titles using shapes
- Prepared clean and reusable dataset for reporting
  
#### • Walkthrough of Key Visuals
#### Page 1: Loan Default Overview

Loan Amount by Purpose

Average Income by Employment Type

Default Rate (%) by Employment Type

Average Loan Amount by Age Group

Default Rate (%) by Year

#### Page 2: Applicant Demographics & Financial Profile

Median Loan Amount by Credit Score Category

Average Loan Amount (High Credit) by Age Group & Marital Status

Total Loan (Adults) by Credit Score Bins

Total Loan (Middle Age Adults) by Mortgage & Dependents

Number of Loans by Education Type

#### Page 3: Financial Risk Metrics

YoY Loan Amount Change by Year

YoY Default Loan Change by Year

YTD Loan Amount by Credit Score Bins & Marital Status

Loan Amount Percentage by Income Bracket & Employment Type

## Business Value
- Improves report scalability and maintenance
- Ensures consistent data across reports
- Demonstrates real-world BI architecture and workflows

### Screenshots 

### Page 1: Loan Default Overview
![Loan Overview](https://github.com/DDakave/Loan-Default-Analysis-Dashboard-Using-Dataflow/blob/main/Loan%20Overview.png)

### Page 2: Applicant Demographics & Financial Profile
![Applicants financial analysis](https://github.com/DDakave/Loan-Default-Analysis-Dashboard-Using-Dataflow/blob/main/Applicant%20Demographics%20%26%20Financial%20Profile.png)

### Page 3: Financial Risk Metrics
![Financial Risk Metrics](https://github.com/DDakave/Loan-Default-Analysis-Dashboard-Using-Dataflow/blob/main/Financial%20Risk%20Metrics.png)
