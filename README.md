# Retail Sales Analytics \| Power BI

**Author:** Kunal Labana

## Project overview

I built this interactive Power BI report to analyse online retail transactions, understand sales performance and investigate the impact of cancellations on product rankings.

The dataset covers 1 December 2010 to 9 December 2011.

## Tools and skills

-   Power BI Desktop, Power Query and DAX
-   Data cleaning and transformation
-   Star schema modelling and time intelligence
-   KPI validation, interactive reporting and business analysis

## Dataset

Source: [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

  Metric                       Value
  ------------------------ ---------
  Original records           541,909
  Cleaned records            536,641
  Duplicate rows removed       5,268
  Countries                       38

**## Data preparation and modelling**

I cleaned missing descriptions, retained transactions with missing customer IDs, removed exact duplicate rows and classified transactions into sales, cancellations, adjustments and non-positive-price transactions.

The model uses FactSales and four dimension tables: DimDate, DimProduct, DimCountry and DimCustomer. A separate measures table contains 29 DAX measures organised into six display folders.

**## Dashboard pages**

### 1. Executive Overview

Revenue, orders, purchasing customers, average order value, monthly sales trends and cancellation analysis.

![Executive Overview](04_Dashboard_Screenshots/01_Executive_Overview.png)

### 2. Product & Geographic Analysis

Top products by net sales and net units sold, international markets and UK versus international sales contribution.

![Product and Geographic Analysis](04_Dashboard_Screenshots/02_Product_Geographic.png)

### 3. Customer & Cancellation Analysis

Customer activity, top customers, customer identification status and monthly cancellation amounts.

![Customer and Cancellation Analysis](04_Dashboard_Screenshots/03_Customer_Cancellation.png)

[View all dashboard screenshots](04_Dashboard_Screenshots/)

## Key results

  KPI                                         Result
  --------------------------------- ----------------
  Gross sales                         £10,642,110.80
  Net sales                            £9,748,131.07
  Cancellation amount                    £893,979.73
  Sales orders                                19,960
  Identified purchasing customers              4,338
  Average order value                        £533.17
  Cancellation value rate                      8.40%

## Business findings

-   The UK contributed 84.01% of net sales, indicating geographic concentration.
-   November 2011 was the strongest month, with approximately £1.46 million in net sales.
-   Regency Cakestand 3 Tier led product net sales at £164,459.49.
-   Popcorn Holder led the displayed net-unit ranking at approximately 56,000 units.
-   Transactions without customer IDs contributed 15.08% of net sales, limiting customer-level analysis.
-   December 2011 recorded approximately £205.1K in cancellations despite containing only nine days of data.

## An analytical problem I solved

During product analysis, PAPER CRAFT, LITTLE BIRDIE initially ranked first by gross units sold. I investigated the original transactions and found that an order of 80,995 units had been fully cancelled on the same day. Both net sales and net units were zero.

I created a Net Units Sold measure and used it to correct the product ranking. This helped me understand why transaction-level validation matters before making business recommendations.

## Validation and limitations

I checked key measures against manual calculations and tested slicers, chart interactions and page navigation.

December 2011 is incomplete. The dataset does not contain costs, inventory or cancellation reasons. Product classification is preliminary, and the distinct stock-code discrepancy between Power Query and the model remains unresolved. Sales measures use project-specific transaction classification rules.

## Repository structure

-   `01_Raw_Data/` --- source data or dataset reference
-   `02_PowerBI/` --- Power BI project file
-   `03_Documentation/` --- project report
-   `04_Dashboard_Screenshots/` --- dashboard and model screenshots
-   `README.md` --- project overview

## What I learned

This project helped me practise the complete Power BI workflow, from cleaning raw data to building a semantic model, validating DAX calculations and communicating business findings through interactive dashboards.
