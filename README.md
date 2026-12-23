
# UPI Payment Failure & Banking Reliability Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange?logo=mysql)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

An end-to-end data analytics project focused on analyzing UPI payment failures, transaction patterns, and banking reliability using Python, MySQL, and Power BI.

The project analyzes 270,000 transaction records to identify failure patterns across banks, transaction amounts, time periods, geographical regions, payment modes, and merchant categories.

It demonstrates practical applications of data preprocessing, ETL, SQL analysis, exploratory data analysis (EDA), data visualization, and business intelligence.

## Project Objectives

- Analyze UPI transaction success and failure rates.
- Identify banks with elevated transaction failure rates.
- Discover high-risk transaction time windows.
- Analyze geographical and merchant-level transaction patterns.
- Evaluate transaction values and failed payment amounts.
- Compare dataset trends with official NPCI statistics.
- Present analytical findings through an interactive Power BI dashboard.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Database | MySQL 8.0 |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Business Intelligence | Power BI, DAX |
| Data Processing | ETL, Data Cleaning, Data Transformation |
| Development Tools | VS Code, Jupyter Notebook |
| Version Control | Git, GitHub |
| Data Sources | Kaggle, NPCI, Data.gov.in |

## Project Highlights

| Metric | Details |
|---|---|
| Transaction Records | 270,000 |
| Dataset Columns | 17 |
| SQL Scripts | 12 |
| Python EDA Visualizations | 10 |
| Power BI Dashboard Pages | 6 |
| Reusable SQL Views | 6 |
| Total Transaction Value | ₹34.78 Crore |
| Overall Failure Rate | 6.07% |
| Overall Success Rate | 93.93% |
| Failed Transaction Value | ₹2.08 Crore |

## Project Workflow

```mermaid
flowchart TD
    A[Kaggle Transaction Datasets] --> B[Python Data Preprocessing]
    B --> C[Data Cleaning and Transformation]
    C --> D[Merged Transaction Dataset]
    D --> E[MySQL Database]
    E --> F[SQL Analysis and Views]
    D --> G[Python Exploratory Data Analysis]
    F --> H[Power BI Dashboard]
    I[Official NPCI Statistics] --> H
    G --> J[Business Insights]
    H --> J
```

## Dataset Overview

| Dataset | Source | Records |
|---|---|---:|
| UPI Transactions 2024 | Kaggle | 250,000 |
| UPI Transactions Excel | Kaggle | 20,000 |
| Merged Transaction Dataset | Python ETL | 270,000 |
| NPCI Product Statistics | NPCI | Aggregated |
| NPCI Ecosystem Statistics | NPCI | Aggregated |

### Dataset Attributes

- Transaction ID
- Timestamp
- Transaction Type
- Transaction Amount
- Transaction Status
- Merchant Category
- Sender Bank
- Receiver Bank
- Sender State
- Sender Age Group
- Receiver Age Group
- Device Type
- Payment Mode
- City
- Gender
- Purpose
- Source File

## Data Cleaning and Preprocessing

The data preprocessing workflow includes:

- Importing CSV and Excel datasets using Pandas.
- Standardizing column names and data formats.
- Handling missing values and inconsistent records.
- Converting timestamps into appropriate datetime formats.
- Combining multiple transaction datasets.
- Validating essential transaction attributes.
- Preparing the final dataset for MySQL and Power BI.

## SQL Analysis

The project includes 12 SQL scripts covering database creation, data validation, analytical queries, and reusable reporting views.

| SQL Script | Purpose |
|---|---|
| 1_Data_Loading.sql | Database creation and data loading |
| 2_Data_Validation.sql | Data quality and validation |
| 3_Overview_analysis.sql | Executive KPIs and transaction overview |
| 4_Failure_analysis.sql | Payment failure analysis |
| 5_Bank_analysis.sql | Sender and receiver bank performance |
| 6_State_analysis.sql | Geographical transaction analysis |
| 7_Transaction_type_analysis.sql | Transaction type analysis |
| 8_Time_analysis.sql | Hourly, daily, and monthly patterns |
| 9_merchant_analysis.sql | Merchant category analysis |
| 10_Demographic_analysis.sql | Demographic data quality assessment |
| 11_Views.sql | Reusable SQL views |
| 12_Final_business_insights.sql | Final business insights |

### SQL Concepts Covered

- Database and table creation
- Data validation
- Aggregate functions
- GROUP BY and HAVING
- Conditional aggregation
- CASE statements
- Date and time functions
- SQL views
- KPI calculations
- Business-oriented analytical queries

## Exploratory Data Analysis

Python was used to explore transaction patterns and visualize relationships between different analytical dimensions.

| Visualization | Analysis |
|---|---|
| Status Distribution | Successful vs failed transactions |
| Bank Failure Rate | Bank-level reliability patterns |
| Hourly Failure Rate | High-risk transaction hours |
| Daily Failure Rate | Day-of-week failure patterns |
| State Failure Rate | Geographical performance |
| Amount Distribution | Transaction value distribution |
| Merchant Failure Rate | Merchant category comparison |
| Transaction Type Failure | Transaction type comparison |
| Age Group Failure | Demographic pattern assessment |
| Day-Hour Heatmap | Combined temporal failure patterns |

## Power BI Dashboard

The interactive Power BI dashboard consists of six analytical pages designed to communicate transaction performance and business insights.

### Page 1 — Executive Summary

Provides an overview of transaction volume, success rate, failure rate, transaction value, and overall payment performance.

![Executive Summary](Screenshots/Page%201%20Executive%20Summary.png)

### Page 2 — Bank Analysis

Analyzes sender and receiver bank performance, bank-pair failure rates, transaction volumes, and reliability patterns.

![Bank Analysis](Screenshots/Page%202%20Bank%20Analysis.png)

### Page 3 — Time Analysis

Identifies hourly, daily, and monthly transaction patterns through interactive charts and heatmaps.

![Time Analysis](Screenshots/Page%203%20Time%20Analysis.png)

### Page 4 — State Analysis

Visualizes geographical transaction distribution, state-level failure rates, transaction volumes, and risk patterns.

![State Analysis](Screenshots/Page%204%20State%20Analysis.png)

### Page 5 — Transaction & Merchant Analysis

Evaluates payment performance across transaction types, merchant categories, and payment modes.

![Transaction and Merchant Analysis](Screenshots/Page%205%20Transaction%20%26%20Merchant%20Analysis.png)

### Page 6 — NPCI Benchmark

Presents official NPCI statistics alongside transaction-level analytical findings for broader industry context.

![NPCI Benchmark](Screenshots/Page%206%20NPCI%20Benchmark.png)

## Key Findings

### Overall Transaction Performance

- Analyzed 270,000 transaction records.
- Total transaction value was approximately ₹34.78 crore.
- Overall transaction success rate was 93.93%.
- Overall transaction failure rate was 6.07%.
- Failed transactions accounted for approximately ₹2.08 crore in attempted transaction value.

### Banking Reliability

- Axis Bank recorded the highest sender and receiver failure rates within the analyzed dataset.
- Axis-to-Axis transactions recorded a failure rate of 15.13%.
- Punjab National Bank recorded a success rate of 95.11%.
- Bank-level failure rates showed greater variation than merchant and transaction-type failure rates.

### Time-Based Analysis

- Monday at 4 AM recorded the highest observed failure rate of 24.85%.
- Early morning hours showed elevated transaction failure rates.
- Monday recorded an 8.73% failure rate compared with 4.75% on Sunday.
- Monthly failure rates remained relatively consistent.

### Geographical Analysis

- Uttar Pradesh showed a relatively high failure rate among the analyzed states.
- Maharashtra recorded the highest transaction volume.
- State-level differences were comparatively smaller than certain bank-level differences.

### Merchant and Transaction Analysis

- Transaction-type failure rates ranged between 4.88% and 5.09%.
- Merchant category failure rates ranged between 4.76% and 5.25%.
- Recharge transactions recorded the highest failure rate among the analyzed transaction types.
- Shopping transactions accounted for a substantial portion of failed transaction value.

## Business Recommendations

Based on the observed dataset patterns:

- Monitor bank-level transaction failure rates.
- Investigate high-risk bank combinations.
- Increase monitoring during elevated failure windows.
- Develop automated reporting for transaction reliability.
- Track failed transaction values alongside failure percentages.
- Validate observed patterns using operational banking data before making infrastructure decisions.

## Repository Structure

```text
UPI-Payment-Failure-Analytics/
│
├── README.md
│
├── Dashboard/
│   └── UPI_Payment_Failure_Analysis.pbix
│
├── Datasets/
│   ├── Kaggle/
│   │   └── Cleaned/
│   │       └── Datasets.zip
│   └── NPCI/
│       ├── NPCI-Ecosystem-Stats-Master_workbook.xlsx
│       └── NPCI-Product-Stats-Master_workbook.xlsx
│
├── MySQL/
│   ├── 1_Data_Loading.sql
│   ├── 2_Data_Validation.sql
│   ├── 3_Overview_analysis.sql
│   ├── 4_Failure_analysis.sql
│   ├── 5_Bank_analysis.sql
│   ├── 6_State_analysis.sql
│   ├── 7_Transaction_type_analysis.sql
│   ├── 8_Time_analysis.sql
│   ├── 9_merchant_analysis.sql
│   ├── 10_Demographic_analysis.sql
│   ├── 11_Views.sql
│   └── 12_Final_business_insights.sql
│
├── Python/
│   ├── Data Preprocessing.ipynb
│   ├── EDA.ipynb
│   └── Plots/
│
└── Screenshots/
    ├── Page 1 Executive Summary.png
    ├── Page 2 Bank Analysis.png
    ├── Page 3 Time Analysis.png
    ├── Page 4 State Analysis.png
    ├── Page 5 Transaction & Merchant Analysis.png
    └── Page 6 NPCI Benchmark.png
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Mayank-Maurya975/UPI-Payment-Failure-Analytics.git

cd UPI-Payment-Failure-Analytics
```

### 2. Install Python Dependencies

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### 3. Run Python Notebooks

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the following notebooks in sequence:

1. `Python/Data Preprocessing.ipynb`
2. `Python/EDA.ipynb`

### 4. Configure MySQL

- Install MySQL Server and MySQL Workbench.
- Extract the dataset ZIP file.
- Update the dataset path in the data loading script.
- Execute the SQL scripts in numerical order.

```sql
SOURCE MySQL/1_Data_Loading.sql;
SOURCE MySQL/2_Data_Validation.sql;
SOURCE MySQL/3_Overview_analysis.sql;
```

Continue executing the remaining SQL scripts through `12_Final_business_insights.sql`.

### 5. Open Power BI Dashboard

- Install Microsoft Power BI Desktop.
- Open `Dashboard/UPI_Payment_Failure_Analysis.pbix`.
- Update MySQL and Excel data source connections.
- Refresh the dataset.
- Explore the interactive dashboard.

## Skills Demonstrated

- Python Programming
- SQL and MySQL
- Data Cleaning and Transformation
- ETL Pipeline
- Exploratory Data Analysis
- Data Modeling
- Statistical Analysis
- Power BI Dashboard Development
- DAX Calculations
- KPI Development
- Business Intelligence
- Data Storytelling
- Financial Data Analytics
- Git and GitHub

## Data Limitations

- The Kaggle datasets contain synthetic characteristics and should not be treated as verified real-world banking transaction records.
- Demographic attributes from the secondary dataset contain uniform distributions and generation artifacts.
- Demographic findings are excluded from major business conclusions.
- NPCI aggregated statistics are maintained separately from transaction-level datasets.
- Observed bank-level and time-based patterns represent dataset findings rather than verified operational banking performance.
- Failed transaction value represents attempted payment amounts, not confirmed financial losses.
- Further validation with authentic operational data is necessary to establish root causes.

## Future Enhancements

- Automated ETL pipeline using Python.
- Real-time transaction monitoring dashboard.
- Machine learning-based transaction failure prediction.
- Automated anomaly detection.
- Scheduled data refresh and reporting.
- Integration with cloud databases.
- Banking reliability alert system.

## Data Sources

- [Kaggle](https://www.kaggle.com/)
- [National Payments Corporation of India](https://www.npci.org.in/)
- [Open Government Data Platform India](https://www.data.gov.in/)

## Project Reference & Acknowledgement

This portfolio project is based on the original UPI Payment Failure Analysis project by Abhijeet Lahade.

Original repository:
[UPI Payment Failure Analysis](https://github.com/Abhijeet-109/UPI-Payment-Failure-Analysis)

Credit to the original author for the foundational project structure and analytical approach.

## About Me

### Mayank Maurya

Computer Science Engineering Student | Chandigarh University

Aspiring Data Analyst with an interest in Python, SQL, Power BI, Excel, Data Analytics, Business Intelligence, and Machine Learning.

I am focused on developing practical analytical skills and exploring data-driven solutions to real-world business problems.

[![GitHub](https://img.shields.io/badge/GitHub-Mayank--Maurya975-181717?logo=github)](https://github.com/Mayank-Maurya975)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-00C7B7?logo=netlify)](https://mayank-maurya-portfolio.netlify.app/)

[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?logo=gmail)](mailto:mayankmaurya359@gmail.com)

---

If you find this project useful, consider giving the repository a star.

**Python | SQL | MySQL | Power BI | Data Analytics | Business Intelligence**
