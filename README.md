# Airline-Loyalty-Program-Analysis
# Airline Loyalty Program Analysis

## Project Overview

This project focuses on analyzing customer behavior, loyalty program performance, customer retention, and Customer Lifetime Value (CLV) for Northern Lights Air (NLA), a fictional Canadian airline.

A key part of the analysis is evaluating a **2018 promotional campaign designed to increase the number of participants in the airline's loyalty program**.

The project compares customer acquisition patterns between the standard enrollment period (2012–2017) and the promotional group enrolled in 2018 to investigate changes in program participation.

The main objective is to transform raw customer and flight activity data into meaningful business insights using **MySQL and Power BI**.

## Business Objectives

The project aims to answer the following business questions:

- How many customers are enrolled in the loyalty program?
- What is the customer churn rate?
- Which loyalty card categories have the highest customer churn?
- How does Customer Lifetime Value vary across customer segments?
- How does customer acquisition change over time?
- Did the 2018 promotional campaign contribute to an increase in loyalty program participation?
- How does the 2018 promotional group compare with customers enrolled between 2012 and 2017?
- How effectively do customers redeem their accumulated loyalty points?

## Tools & Technologies

- **MySQL** – data exploration, validation, cleaning, transformation, and SQL analysis.
- **Power BI** – interactive dashboards, KPI monitoring, and data visualization.
- **SQL** – aggregate functions, JOINs, Common Table Expressions (CTEs), window functions, and data manipulation.
- **CSV** – source data files.

## Data Source

The datasets used in this project were obtained from Maven Analytics Data Playground.

**Source:** [Airline Loyalty Program Dataset – Maven Analytics](https://mavenanalytics.io/data-playground/airline-loyalty-program)

## Dataset Description

The project uses three datasets:

| Dataset | Description |
|---|---|
| Customer Loyalty History | Customer demographics, enrollment information, loyalty card type, CLV, and cancellation details. |
| Customer Flight Activity | Monthly flight activity, distance travelled, accumulated points, redeemed points, and redemption costs. |
| Calendar | Calendar dates and corresponding year, quarter, and month information. |

The datasets contain:

- 16,737 customer records
- 392,936 flight activity records
- 2,557 calendar records

## SQL – Data Exploration & Cleaning

MySQL was used to explore and prepare the datasets for further analysis.

The SQL script includes:

- Initial data volume checks.
- Validation of negative values in salary, distance, flights, and accumulated points.
- Handling missing and empty values.
- Transformation of cancellation year and month into a date field.
- Use of `ROW_NUMBER()` for identifying and handling repeated customer-month records.
- Final validation of missing values and date ranges.

SQL techniques used:

- `SELECT`, `WHERE`, `GROUP BY`
- Aggregate functions (`COUNT`, `MIN`, `MAX`)
- `UNION ALL`
- `UPDATE`
- `CASE` and NULL handling
- `STR_TO_DATE()` and `LPAD()`
- Common Table Expressions (CTEs)
- Window functions (`ROW_NUMBER()`)

## Power BI Dashboard

The Power BI report consists of four pages, including an introductory navigation page and three analytical dashboards.

### 1. Executive Dashboard

Provides an overview of the loyalty program's performance through key business indicators.

Main KPIs:

- Total Members: 16,737
- Cancelled Members: 2,067
- Churn Rate: 12.35%
- Average CLV: 7.99K
- Redemption Rate: 1.55%
- Total Distance: 754M km

The dashboard also presents customer acquisition trends, customer distribution by gender and loyalty card type, point redemption rates, and average flight distance by customer group.

### 2. Churn Rate & Cancelled Members Analysis

Focuses on customer retention and cancellation patterns.

The dashboard explores:

- Cancelled members over time.
- Churn rate by loyalty card type.
- Churn rate by gender.
- Churn rate by education level.
- Periodic churn trends.

The objective is to identify customer segments with higher cancellation rates and potential opportunities to improve customer retention.

### 3. CLV & Customer Value Analysis

Examines customer value and differences between loyalty program segments.

The dashboard includes:

- Total Customer Lifetime Value.
- Average Customer Lifetime Value.
- Median Customer Lifetime Value.
- Average CLV trends over time.
- CLV by gender.
- CLV by loyalty card type.
- CLV by education level.

The purpose is to understand which customer segments generate the highest lifetime value.

### 4. Dashboard Navigation

An introductory page providing navigation between the three analytical sections.

## 2018 Promotional Campaign Analysis

One of the key analytical areas of this project is the evaluation of the 2018 promotional campaign.

The campaign was designed to increase participation in the airline's loyalty program by attracting new members.

The analysis compares:

- Standard enrollment group: customers enrolled between 2012 and 2017.
- Promotional group: customers enrolled in 2018.

The objective is to investigate:

- Changes in customer acquisition during the promotional period.
- Differences in customer characteristics between the two groups.
- Customer distribution across loyalty card categories.
- Potential differences in customer value and engagement.

This comparison provides insight into the relationship between the promotional period and loyalty program growth.

**Note:** The analysis is observational. Differences between enrollment groups do not, by themselves, establish that the promotion caused an increase in membership.

## Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Total Members | Total number of loyalty program members. |
| Active Members | Number of customers without a recorded cancellation. |
| Cancelled Members | Number of customers with a recorded cancellation. |
| Churn Rate | Percentage of customers who cancelled their membership. |
| Average CLV | Average Customer Lifetime Value. |
| Median CLV | Median Customer Lifetime Value. |
| Redemption Rate | Ratio of redeemed loyalty points to accumulated points. |
| Total Distance | Total distance travelled by customers. |

## Business Analysis Focus

The analysis focuses on four key business areas:

**Customer Retention**

Identifying customer segments with higher churn rates and examining cancellation patterns over time.

**Customer Lifetime Value**

Understanding differences in customer value across loyalty card categories and demographic groups.

**Loyalty Program Engagement**

Evaluating customer flight activity, accumulated points, and point redemption behavior.

**Promotional Campaign Performance**

Comparing customer enrollment patterns before and during the 2018 promotional campaign to investigate changes in loyalty program participation.

## Business Recommendations

Based on the analytical areas explored, the following business opportunities can be investigated:

1. Develop targeted retention campaigns for customer segments with higher churn rates.
2. Investigate the characteristics of high-CLV customers to improve customer value strategies.
3. Review loyalty card benefits to understand differences in customer retention and engagement.
4. Explore opportunities to encourage customers to redeem accumulated loyalty points.
5. Evaluate the 2018 promotional acquisition group against previous customer cohorts to better understand promotional campaign performance.

These recommendations represent areas for further investigation rather than proven causal effects.

## Project Files

- SQL script – data exploration, validation, and transformation.
- Power BI dashboard (`.pbix`) – interactive analytical report.
- `Calendar.csv` – calendar dataset.
- `Customer Flight Activity.csv` – customer flight activity dataset.
- `Customer Loyalty History.csv` – customer loyalty history dataset.
- Dashboard screenshots – visual previews of the report.

## How to Explore the Project

1. Download or clone this repository.
2. Import the three CSV files into a MySQL database.
3. Create a database named `airline_loyalty`.
4. Prepare the required table structure and verify that the columns match the SQL script.
5. Review and execute the SQL script in the appropriate order.
6. Open the `.pbix` file using Power BI Desktop.
7. Explore the interactive dashboards and filters.

**Note:** The SQL script assumes that the imported tables are already available. The cancellation date transformation also requires the `Cancellation_Date` column to exist. Review the deduplication logic before execution, as retaining only one record per customer and month may remove legitimate flight activity records.

## Project Purpose

This project demonstrates practical skills in SQL, data validation, data transformation, business intelligence, KPI analysis, customer segmentation, and interactive dashboard development.

It represents an end-to-end analytical project focused on turning customer and flight activity data into insights that can support business decision-making.

---

**Author:** Maciej K.  
**Tools:** MySQL | Power BI | SQL  
**Data Source:** Maven Analytics Data Playground  
**Project:** Airline Loyalty Program Analysis
