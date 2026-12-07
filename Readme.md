# Credit Card Fraud Risk Analysis & Transaction Monitoring Dashboard

An interactive **Power BI** project that explores credit card transaction data to understand fraud patterns, assess transaction risk, and monitor fraudulent activity across fraud types, states, merchants, categories, and time.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Domain](https://img.shields.io/badge/Domain-Fraud%20Analytics-blue)
![Dataset](https://img.shields.io/badge/Records-1%2C000-success)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Dataset Overview](#dataset-overview)
- [Dataset Structure and Column Dictionary](#dataset-structure-and-column-dictionary)
- [Project Workflow](#project-workflow)
- [Dashboard Overview](#dashboard-overview)
- [Key Performance Indicators](#key-performance-indicators)
- [Dashboard Visualizations](#dashboard-visualizations)
- [Interactive Filters](#interactive-filters)
- [Key Analytical Questions](#key-analytical-questions)
- [How to Use This Project](#how-to-use-this-project)
- [Repository Structure](#repository-structure)
- [Limitations and Notes](#limitations-and-notes)

---

## Project Overview

Credit card fraud can create financial losses and reduce customer trust. This project uses transaction-level data and an interactive Power BI dashboard to explore fraud-related patterns and risk indicators.

The report brings together summary KPIs, transaction amount analysis, fraud-risk distribution, state-level fraudulent transaction counts, and monthly trends. Users can interact with the report using slicers for fraud type, state, and merchant name.

**Project title:** Credit Card Fraud Risk Analysis & Transaction Monitoring Dashboard  
**Primary tool:** Microsoft Power BI  
**Dataset:** `Credit Card Fraud Risk Analysis.csv`  
**Power BI report:** `credit card fraud analyst report.pbix`

## Business Objectives

- Monitor the fraud-related KPIs presented in the report.
- Compare transaction amounts across fraud types and transaction categories.
- Understand how transaction amounts are distributed across fraud-risk levels.
- Identify states with higher counts of transactions marked as fraudulent.
- Review monthly movement in fraudulent transaction counts.
- Enable focused analysis through fraud type, state, and merchant filters.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and interactive reporting |
| Power Query | Data import and preparation workflow |
| Power BI data model | Organizing fields and measures for reporting |
| DAX | Power BI measures and KPI calculations |
| CSV | Source transaction dataset |
| GitHub | Project versioning and portfolio presentation |

---

## Dataset Overview

The project uses a CSV file named `Credit Card Fraud Risk Analysis.csv`.

| Dataset attribute | Details |
|---|---|
| File format | CSV |
| Number of records | 1,000 transactions |
| Number of columns | 14 |
| Date coverage | 16 December 2023 – 15 December 2024 |
| Transaction amount currency | Indian Rupees (INR) |
| Transaction identifier | `Transaction ID` |
| Fraud indicator | `IsFraud` |

The dataset contains transaction, customer, merchant, date, amount, risk, fraud type, location, card, bank, and transaction category information.

### Dataset Structure and Column Dictionary

The following table describes the 14 fields available in the supplied CSV.

| # | Column name | Data type in CSV | Description |
|---:|---|---|---|
| 1 | `Transaction ID` | Integer | Unique identifier assigned to a transaction. |
| 2 | `Customer Name` | Text | Name associated with the customer record. |
| 3 | `Merchant Name` | Text | Merchant where the transaction was recorded. |
| 4 | `Transaction Date` | Date text (`YYYY-MM-DD`) | Date on which the transaction took place. |
| 5 | `Transaction Amount (INR)` | Integer | Transaction value in Indian Rupees. |
| 6 | `Fraud Risk` | Text / Category | Risk classification recorded for the transaction, such as Low, Medium, High, or Critical. |
| 7 | `Fraud Type` | Text / Category | Fraud category recorded for the transaction, such as Card Not Present, Phishing, Card Skimming, Account Takeover, or Identity Theft. |
| 8 | `State` | Text / Category | State associated with the transaction record. |
| 9 | `Card Type` | Text / Category | Card network/type recorded for the transaction, such as RuPay, Amex, Visa, or Mastercard. |
| 10 | `Bank` | Text / Category | Bank associated with the card or transaction record. |
| 11 | `IsFraud` | Integer / Binary | Fraud indicator: `1` represents a transaction marked as fraud; `0` represents a transaction not marked as fraud. |
| 12 | `Fraud Score` | Integer | Fraud score recorded for the transaction. |
| 13 | `Transaction Category` | Text / Category | Category of the transaction, such as Apparel, E-commerce, Electronics, Food Delivery, Groceries, or Transportation. |
| 14 | `Merchant Location` | Text / Category | City/location associated with the merchant transaction record. |

> **Data note:** The descriptions above explain the supplied column names and observed values. The exact business rules used to assign `Fraud Risk` and `Fraud Score` are not documented in the CSV.

---

## Project Workflow

The project workflow moves from the source CSV to an interactive Power BI report.

### 1. Data collection
- Imported `Credit Card Fraud Risk Analysis.csv`.
- Reviewed the transaction-level structure and available fields.
- Identified the transaction identifier, date, amount, fraud indicator, risk category, and analysis dimensions.

### 2. Data understanding and preparation
- Reviewed column names and data types.
- Checked the dataset for missing values.
- Confirmed that the transaction date is represented in `YYYY-MM-DD` format.
- Identified categorical fields for grouping and filtering.
- Used the transaction amount and fraud indicator fields as numerical analysis inputs.

### 3. Data modelling and measures
- Used the transaction table as the source for the report visuals.
- Created/used Power BI measures for the KPI cards and fraudulent transaction analysis.
- Used transaction date at month level for the monthly trend.
- Used transaction amount aggregation for amount-based visuals.

### 4. Dashboard development
- Created five KPI cards for summary monitoring.
- Built a stacked bar chart for transaction amount by fraud type and transaction category.
- Built a doughnut chart for transaction amount by fraud risk.
- Built a column chart for fraudulent transactions by state.
- Built a line chart for fraudulent transactions by month.
- Added slicers for fraud type, state, and merchant name.

### 5. Analysis and interaction
- Reviewed the distribution of transaction amounts and fraud risk.
- Compared fraudulent transaction counts across states and months.
- Applied slicers to focus the report on selected fraud types, states, or merchants.
- Used the dashboard to explore patterns in the supplied dataset.

---

## Dashboard Overview

The report is designed as a single-page monitoring dashboard with a dark theme.

### Full Dashboard

<!-- SCREENSHOT PLACEMENT 01: Save the complete Power BI report screenshot as Screenshots/01-dashboard-overview.png -->
![Credit Card Fraud Risk Analysis Dashboard](Screenshots/01-dashboard-overview.png)

*Figure 1: Full-page view of the Credit Card Fraud Risk Analysis dashboard.*

---

## Key Performance Indicators

The top section of the report contains five KPI cards. Add a separate, close-up screenshot for each KPI below.

| KPI | What it communicates | Screenshot |
|---|---|---|
| Fraud Rate % | Fraud rate measure displayed in the report. | `Screenshots/02-kpi-fraud-rate.png` |
| Fraudulent Transaction | Fraudulent transaction count measure displayed in the report. | `Screenshots/03-kpi-fraudulent-transactions.png` |
| Critical Risk Transaction | Count measure for transactions classified as Critical risk. | `Screenshots/04-kpi-critical-risk.png` |
| Fraudulent Transaction Amount | Fraudulent transaction amount measure displayed in the report. | `Screenshots/05-kpi-fraudulent-amount.png` |
| Top Fraud Type Final | Displays the top fraud type identified by the report measure. | `Screenshots/06-kpi-top-fraud-type.png` |

<!-- SCREENSHOT PLACEMENT 02 -->
### KPI 1 – Fraud Rate %

![Fraud Rate KPI](Screenshots/02-kpi-fraud-rate.png)

<!-- SCREENSHOT PLACEMENT 03 -->
### KPI 2 – Fraudulent Transaction

![Fraudulent Transaction KPI](Screenshots/03-kpi-fraudulent-transactions.png)

<!-- SCREENSHOT PLACEMENT 04 -->
### KPI 3 – Critical Risk Transaction

![Critical Risk Transaction KPI](Screenshots/04-kpi-critical-risk.png)

<!-- SCREENSHOT PLACEMENT 05 -->
### KPI 4 – Fraudulent Transaction Amount

![Fraudulent Transaction Amount KPI](Screenshots/05-kpi-fraudulent-amount.png)

<!-- SCREENSHOT PLACEMENT 06 -->
### KPI 5 – Top Fraud Type Final

![Top Fraud Type KPI](Screenshots/06-kpi-top-fraud-type.png)

---

## Dashboard Visualizations

The report includes four main analytical visuals.

### 1. Total Transaction Amount by Fraud Type and Transaction Category

**Visual:** Stacked bar chart

**Fields used:**
- Fraud Type
- Transaction Category
- Total Transaction Amount

**Purpose:** Compares transaction amount across fraud types, with transaction categories represented as stacked segments.

<!-- SCREENSHOT PLACEMENT 07 -->
![Transaction Amount by Fraud Type and Category](Screenshots/07-transaction-amount-by-fraud-type.png)

### 2. Sum of Transaction Amount by Fraud Risk

**Visual:** Doughnut chart

**Fields used:**
- Fraud Risk
- Sum of Transaction Amount (INR)

**Purpose:** Shows how the total transaction amount is distributed across the risk categories.

<!-- SCREENSHOT PLACEMENT 08 -->
![Transaction Amount by Fraud Risk](Screenshots/08-transaction-amount-by-risk.png)

### 3. Fraudulent Transactions by State

**Visual:** Clustered column chart

**Fields used:**
- State
- Fraudulent Transaction measure

**Purpose:** Compares the number of transactions marked as fraudulent across states.

<!-- SCREENSHOT PLACEMENT 09 -->
![Fraudulent Transactions by State](Screenshots/09-fraudulent-transactions-by-state.png)

### 4. Fraudulent Transactions by Month

**Visual:** Line chart

**Fields used:**
- Transaction Date – Month level
- Fraudulent Transaction measure

**Purpose:** Displays the monthly trend in fraudulent transaction counts.

<!-- SCREENSHOT PLACEMENT 10 -->
![Monthly Fraudulent Transaction Trend](Screenshots/10-monthly-fraudulent-transaction-trend.png)

---

## Interactive Filters

The left-side filter panel contains three dropdown slicers. Add one screenshot for each slicer and one screenshot showing the complete filter panel.

### Filter panel overview

<!-- SCREENSHOT PLACEMENT 11 -->
![Dashboard Filter Panel](Screenshots/11-filter-panel.png)

### 1. Fraud Type

Filters the report by the selected fraud type.

<!-- SCREENSHOT PLACEMENT 12 -->
![Fraud Type Filter](Screenshots/12-filter-fraud-type.png)

### 2. State

Filters the report by the selected state or multiple states.

<!-- SCREENSHOT PLACEMENT 13 -->
![State Filter](Screenshots/13-filter-state.png)

### 3. Merchant Name

Filters the report by the selected merchant.

<!-- SCREENSHOT PLACEMENT 14 -->
![Merchant Name Filter](Screenshots/14-filter-merchant-name.png)

> **Interaction:** Selecting a slicer value filters the connected dashboard visuals, allowing users to explore the report for a particular fraud type, state, or merchant.

---

## Key Analytical Questions

This dashboard can be used to explore questions such as:

1. What fraud rate is displayed for the selected report filters?
2. Which fraud type has the highest transaction amount?
3. How is transaction amount distributed across Low, Medium, High, and Critical risk categories?
4. Which states have the highest counts of fraudulent transactions?
5. How do fraudulent transaction counts change month by month?
6. How do the dashboard KPIs and charts change when a merchant is selected?
7. Which patterns appear when the report is filtered by a specific fraud type or state?

## How to Use This Project

1. Clone or download this repository.
2. Open `credit card fraud analyst report.pbix` using Microsoft Power BI Desktop.
3. If prompted, locate the CSV source file `Credit Card Fraud Risk Analysis.csv` and update the source path.
4. Refresh the report data.
5. Use the Fraud Type, State, and Merchant Name slicers to interact with the dashboard.
6. Select different values and observe how the KPI cards and charts respond.

---

## Repository Structure

```text
credit-card-fraud-risk-analysis-dashboard/
│
├── README.md
│
├── Credit Card Fraud Risk Analysis.csv
│
├── credit card fraud analyst report.pbix
│
└── Screenshots/
    ├── 01-dashboard-overview.png
    ├── 02-kpi-fraud-rate.png
    ├── 03-kpi-fraudulent-transactions.png
    ├── 04-kpi-critical-risk.png
    ├── 05-kpi-fraudulent-amount.png
    ├── 06-kpi-top-fraud-type.png
    ├── 07-transaction-amount-by-fraud-type.png
    ├── 08-transaction-amount-by-risk.png
    ├── 09-fraudulent-transactions-by-state.png
    ├── 10-monthly-fraudulent-transaction-trend.png
    ├── 11-filter-panel.png
    ├── 12-filter-fraud-type.png
    ├── 13-filter-state.png
    └── 14-filter-merchant-name.png
```

## Limitations and Notes

- This project is an exploratory dashboard built using the supplied transaction dataset.
- The report visualizes recorded fraud indicators and risk categories; it does not, by itself, prove that a transaction is fraudulent.
- The dataset does not include documentation describing how the fraud score or risk category was generated.
- The dashboard should be presented as **fraud risk analysis and transaction monitoring**, not as a machine-learning fraud prediction system.
- KPI values may change when report slicers are applied.
- Customer names are present in the source dataset. Consider masking or removing personally identifiable information before publishing the CSV publicly.

---

## Author

**Ashokkumar Choudhary**  
BBA Graduate | Aspiring Data Analyst | Power BI & Fraud Analytics

This project demonstrates practical skills in data understanding, Power BI dashboard development, KPI reporting, transaction analysis, and interactive data visualization.
