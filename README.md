# 🎯 Revenue Reality Check

SQL: 3-Way Architecture for Financial Tracking

## I. Introduction

This project delivers a financial tracking solution designed to compare cumulative daily revenue against set business targets. Using Google BigQuery for data processing, the main goal is to calculate the precise prediction fulfillment percentage day by day. It provides stakeholders with a clear, continuous view of whether the business is currently on track to hit its monthly revenue goals.

## II. Project Details

The project focuses on aligning actual sales data with projected goals across continuous timelines. To solve this, the SQL code groups the data into monthly buckets using date extraction functions, allowing window functions to calculate running totals independently for each month. It successfully merges actual revenue streams with predicted targets. The final output dynamically calculates the exact fulfillment metric by dividing the cumulative daily revenue by the cumulative daily target, turning raw financial data into a precise tracking KPI.

## III. Challenges and Highlights

The biggest challenge was that revenue drops and predicted targets do not always happen on the exact same days. Using a standard **JOIN** would have caused missing dates or duplicated data, distorting the financial reality. The standout feature of this project is avoiding this trap by uniting the tables using a **UNION ALL** approach with `0` placeholders, creating a flawless daily calendar. 

Additionally, the absolute highlight is that the identical business problem was solved using three completely different SQL architectures: traditional **Subqueries**, modular **Common Table Expressions (CTEs)**, and production-ready **Database Views**. This demonstrates the adaptability to write efficient code for different database environments while using advanced `SUM() OVER()` window functions to calculate cumulative metrics without losing daily row granularity.

## IV. Technologies Used

* **BigQuery** – data processing & SQL transformations
* **SQL** – core logic, window functions & multi-architecture solutions (CTE, Subquery, View)
