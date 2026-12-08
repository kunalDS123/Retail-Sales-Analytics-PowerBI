# Retail Sales Analytics | Power BI

**Author:** Kunal Labana

## Project Overview

I built this interactive Power BI report to analyse online retail transactions, understand sales performance and investigate the impact of cancellations on product rankings.

The dataset covers 1 December 2010 to 9 December 2011.

## Tools and Skills

- Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Data cleaning and transformation
- Star schema modelling
- Time intelligence
- KPI validation
- Interactive dashboard development
- Business analysis

## Dataset

| Attribute | Details |
|---|---|
| Dataset | Online Retail |
| Creator | Daqing Chen |
| Source | UCI Machine Learning Repository |
| Original records | 541,909 |
| Cleaned records | 536,641 |
| Original columns | 8 |
| Reporting period | 1 December 2010 – 9 December 2011 |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

[Download the original dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

### Dataset Citation

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

## Data Preparation and Modelling

I cleaned and transformed the original dataset using Power Query.

The main steps included:

- Removing 5,268 exact duplicate records.
- Handling missing product descriptions.
- Retaining transactions with missing customer IDs.
- Correcting column data types.
- Creating additional analytical columns.
- Classifying transactions into sales, cancellations, adjustments and non-positive-price transactions.

The data model follows a star schema with one fact table and four dimension tables:

- FactSales
- DimDate
- DimProduct
- DimCountry
- DimCustomer

A separate measures table contains 29 DAX measures organised into six display folders.

The transformed dataset is included in the Power BI report. The original Excel dataset is available from the official source linked above.

## Dashboard Pages

### 1. Executive Overview

Provides an overview of sales performance, orders, purchasing customers, average order value, monthly sales trends and cancellations.

![Executive Overview](04_Dashboard_Screenshots/01_Executive_Overview.png)

### 2. Product & Geographic Analysis

Focuses on top products by net sales and net units sold, international markets and UK versus international sales contribution.

![Product and Geographic Analysis](04_Dashboard_Screenshots/02_Product_Geographic.png)

### 3. Customer & Cancellation Analysis

Analyses customer activity, top customers, customer identification status and monthly cancellation amounts.

![Customer and Cancellation Analysis](04_Dashboard_Screenshots/03_Customer_Cancellation.png)

[View all dashboard screenshots](04_Dashboard_Screenshots/)

## Key Results

| KPI | Result |
|---|---:|
| Gross Sales | £10,642,110.80 |
| Net Sales | £9,748,131.07 |
| Cancellation Amount | £893,979.73 |
| Total Sales Orders | 19,960 |
| Identified Purchasing Customers | 4,338 |
| Average Order Value | £533.17 |
| Cancellation Value Rate | 8.40% |
| Unique Products | 3,958 |
| Total Countries | 38 |
| UK Sales Share | 84.01% |
| International Sales Share | 15.99% |

## Business Findings

- The UK contributed 84.01% of net sales, indicating a high dependence on a single market.
- November 2011 was the strongest month, with approximately £1.46 million in net sales.
- Regency Cakestand 3 Tier generated the highest net sales among the displayed merchandise products at £164,459.49.
- Popcorn Holder led the displayed net-unit ranking with approximately 56,000 units.
- Transactions without customer IDs contributed 15.08% of net sales, limiting customer-level analysis.
- December 2011 recorded approximately £205.1K in cancellations despite containing only nine days of data.

## An Analytical Problem I Solved

During product analysis, PAPER CRAFT, LITTLE BIRDIE initially ranked first by gross units sold.

I investigated the original transactions and found that an order of 80,995 units had been fully cancelled on the same day.

| Metric | Result |
|---|---:|
| Gross Units Sold | 80,995 |
| Cancelled Units | 80,995 |
| Net Units Sold | 0 |
| Gross Sales | £168,469.60 |
| Cancellation Amount | £168,469.60 |
| Net Sales | £0.00 |

I created a Net Units Sold measure and used it to correct the product ranking.

This helped me understand why transaction-level validation matters before making business recommendations.

## Business Recommendations

- Explore opportunities in international markets to reduce dependence on the UK.
- Investigate high-value cancellations to understand their causes.
- Improve customer identification to support customer retention and purchasing behaviour analysis.
- Use net sales and net units sold when evaluating actual product performance.

## Validation and Limitations

I checked key measures against manual calculations and tested slicers, chart interactions and page navigation.

The following limitations should be considered:

- December 2011 contains only nine days of data.
- The dataset does not contain costs, inventory or cancellation reasons.
- Missing customer IDs limit customer-level analysis.
- Product classification is preliminary.
- The distinct stock-code discrepancy between Power Query and the Power BI model remains unresolved.
- Sales measures follow project-specific transaction classification rules.

## Repository Structure

    Retail-Sales-Analytics-PowerBI/
    |
    |-- 01_Raw_Data/
    |-- 02_PowerBI/
    |-- 03_Documentation/
    |-- 04_Dashboard_Screenshots/
    |-- README.md

## Project Files

- [Power BI Report](02_PowerBI/)
- [Project Documentation](03_Documentation/)
- [Dashboard Screenshots](04_Dashboard_Screenshots/)
- [Original Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

To explore the interactive report, download the PBIX file and open it using Power BI Desktop.

## What I Learned

This project helped me practise the complete Power BI workflow, from cleaning raw data to building a semantic model, validating DAX calculations and communicating business findings through interactive dashboards.

One of my biggest learnings was that creating a dashboard is not just about presenting numbers. Understanding the data, investigating unusual results and validating calculations are equally important.
