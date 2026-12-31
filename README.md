# Credit-Card-Financial-Analytics
# 💳 Credit Card Financial Analytics & Weekly Performance Dashboard

**An End-to-End Financial Analytics Solution using MySQL and Power BI**


![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-1E3A8A?style=for-the-badge)

An interactive Business Intelligence solution designed to monitor credit card financial performance, analyse customer behaviour, and track weekly revenue trends through SQL-driven data integration and Power BI dashboards.

The solution incorporates **SQL-based incremental data loading**, enabling new transaction and customer records to be integrated into existing database tables and reflected in the dashboard through data refresh.

---

## 🎯 Project Objective

To develop a comprehensive Credit Card Weekly Performance Dashboard that provides stakeholders with actionable insights into key financial metrics, customer demographics, transaction trends, and operational performance.

The solution aims to streamline financial reporting, facilitate Week-over-Week (WoW) performance comparison, and support data-driven business decisions through interactive visualizations and refresh-driven reporting.

## 🛠️ Technology Stack

| Technology | Implementation |
|---|---|
| MySQL | Relational database management and data storage |
| SQL | Data extraction, querying, data integration and incremental loading |
| Power BI | Interactive dashboards, KPI monitoring and financial visualization |
| Power Query | Data connectivity and transformation within Power BI |
| DAX | Calculated measures, financial KPIs and analytical calculations |

## 🏗️ Project Architecture

```text
             CSV DATA SOURCES
                    |
          +---------+---------------+
          |                         |
     Initial Data            Additional Data
          |                         |
    credit_card.csv             cc_add.csv
    customer.csv               cust_add.csv
          |                         |
          |                Incremental Loading
          |                         |
          +---------+               |
                    |               |
              MYSQL DATABASE        |
                    |               |
              SQL QUERIES           |
                    |               |
            POWER BI CONNECTIVITY   |
                    |               |
             DATA TRANSFORMATION    |
                    |               |
             DAX CALCULATIONS       |
                    |               |
           INTERACTIVE DASHBOARD    |
                    |               |
              DATA REFRESH ---------+
                    |
          UPDATED FINANCIAL REPORTS
```

## 📂 Dataset Description

The project utilizes four CSV datasets, categorized into initial data sources and incremental data sources.

| Dataset | Description |
|---|---|
| `credit_card.csv` | Initial credit card transaction dataset |
| `customer.csv` | Initial customer information dataset |
| `cc_add.csv` | Additional transaction records for incremental data loading |
| `cust_add.csv` | Additional customer records for incremental data loading |

### Database Configuration

**Database Name:** `ccdb`

**Database Tables:**

- `cc_detail` – Credit card transaction and financial data.
- `cust_detail` – Customer demographic and profile information.

The initial datasets establish the database records, while additional datasets support the integration of newly received records into the existing tables.

## 📊 Dashboard Modules

### 1. Credit Card Transaction Analysis

Provides insights into credit card financial performance and transaction-level metrics.

**Key Performance Indicators:**
- Total Revenue
- Total Interest
- Total Transaction Amount
- Total Transaction Count
- Customer Acquisition Cost
- Weekly Revenue Performance

**Analytical Dimensions:**
- Revenue by Expenditure Type
- Revenue by Education Level
- Revenue by Customer Job
- Revenue by Card Category
- Revenue by Transaction Method
- Quarterly Revenue and Transaction Analysis

### 2. Credit Card Customer Analysis

Provides customer-level financial insights through demographic segmentation and behavioural analysis.

**Key Performance Indicators:**
- Total Customer Count
- Customer Revenue Contribution
- Average Customer Income
- Total Interest Generated
- Customer Activation Rate
- Customer Delinquency Rate

**Analytical Dimensions:**
- Revenue by Age Group
- Revenue by Gender
- Revenue by Income Group
- Revenue by Education Level
- Revenue by Marital Status
- Revenue by Customer Dependents
- Revenue by State

## 📈 Project Insights – Week 53 (31st December)

### Week-over-Week (WoW) Analysis

- Revenue increased by **28.8%** compared to the previous week.
- Transaction amount and transaction count were monitored to evaluate weekly transaction growth.
- Customer count was analysed to track changes in the active customer base.

### Year-to-Date (YTD) Overview

| Key Metric | Performance |
|---|---:|
| Total Revenue | $57M |
| Total Interest | $8M |
| Total Transaction Amount | $46M |
| Male Customer Revenue | $31M |
| Female Customer Revenue | $26M |
| Blue & Silver Card Transaction Contribution | 93% |
| TX, NY & CA Revenue Contribution | 68% |
| Customer Activation Rate | 57.5% |
| Customer Delinquency Rate | 6.06% |

### Key Business Findings

- **Revenue Performance:** Overall revenue reached $57M, with $8M generated through interest.
- **Customer Segmentation:** Male customers contributed approximately $31M in revenue, compared to $26M from female customers.
- **Card Category Analysis:** Blue and Silver credit cards accounted for 93% of overall transactions.
- **Geographical Analysis:** Texas (TX), New York (NY), and California (CA) collectively contributed 68% of overall revenue.
- **Customer Activation:** The overall activation rate stood at 57.5%.
- **Delinquency Monitoring:** The overall delinquency rate was 6.06%.

## 🔄 SQL-Based Incremental Data Loading

A key technical feature of this project is the implementation of an incremental data loading workflow using SQL.

Unlike a conventional static reporting solution, this approach supports the integration of newly received transaction and customer records into the existing database without replacing the historical dataset.

### Implementation Workflow

1. **Initial Data Ingestion:** Import the original transaction and customer CSV datasets into MySQL.
2. **Database Integration:** Establish the database tables and connect Power BI to the SQL database.
3. **Additional Data Ingestion:** Introduce new records through `cc_add.csv` and `cust_add.csv`.
4. **Incremental Loading:** Execute SQL INSERT operations to append additional records to the existing database tables.
5. **Dashboard Refresh:** Trigger a Power BI refresh to retrieve the latest committed database records.
6. **Updated Reporting:** Reflect the newly integrated records in the dashboard metrics, KPIs, and visualizations.

### Key Technical Benefits

- Supports incremental data ingestion without replacing historical records.
- Maintains continuity of existing transaction and customer data.
- Reduces repetitive manual data preparation.
- Enables repeatable weekly reporting.
- Supports dynamic financial performance monitoring through dashboard refresh.

**Note:** Dashboard updates are refresh-driven. New SQL records become visible after a successful Power BI dataset/report refresh, subject to the configured data connection and refresh settings.

## 📌 Overall Summary

Developed an interactive Credit Card Financial Analytics Dashboard using **MySQL and Power BI**, integrating transaction and customer data from relational database tables.

The solution enables stakeholders to:

- Monitor weekly financial performance through WoW analysis.
- Evaluate YTD revenue, interest, and transaction metrics.
- Analyse customer demographics and revenue contribution.
- Track activation and delinquency performance.
- Integrate additional transaction and customer records through SQL-based incremental loading.
- Retrieve updated financial insights through Power BI data refresh.

The project demonstrates practical implementation of **SQL database integration, incremental data ingestion, financial KPI development, DAX calculations, and interactive Business Intelligence reporting.**

## 📁 Repository Structure

```text
Credit-Card-Financial-Analytics/
│
├── Dataset/
│   ├── credit_card.csv
│   ├── customer.csv
│   ├── cc_add.csv
│   └── cust_add.csv
│
├── Queries/
│   └── incremental_data_load.sql
│
├── Dashboard/
│   └── Credit_Card_Financial_Analytics.pbix
│
├── Preview/
│   ├── cc_Customer_Report.pdf
│   ├── cc_Transection_Report.pdf
│   ├── Updated_cc_Customer_Report.pdf
│   └── Updated_cc_Transection_Report.pdf
│
├── README.md
└── .gitignore
```

## 👨‍💻 Author

**Yogesh Yadav**

B.Tech – Data Science | Data Analyst & BI Developer

- GitHub: [Yogesh0806](https://github.com/Yogesh0806)
- LinkedIn: [Yogesh Yadav](https://www.linkedin.com/in/yogesh-yadav-b0b457330/)

---

**Technologies:** MySQL | SQL | Power BI | Power Query | DAX

*Transforming financial data into actionable business intelligence.*
