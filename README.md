# E-Commerce Order Management, Fulfilment & Delivery Performance Analytics

## Project Overview
This project focuses on analysing e-commerce operations, including customer information, products, orders, payments, shipments, returns, and customer support tickets.

The objective is to understand operational performance and identify areas that may affect customer experience, such as order cancellations, delivery delays, payment failures, product returns, and customer complaints.

**Domain:** Retail | E-Commerce | Logistics | Supply Chain | Customer Experience

## Project Objectives
- Analyse customer and product information.
- Understand order volume and order status.
- Evaluate payment performance and payment failures.
- Analyse shipment and delivery performance.
- Understand product returns and refund information.
- Analyse customer complaints and ticket resolution.
- Validate dataset quality and relationships between tables.
- Create Excel and Power BI dashboards.
- Identify operational issues and provide business recommendations.

## Tools & Technologies

**Microsoft Excel**
- Dataset exploration and data checking
- KPI calculations
- Business analysis
- Dashboard preparation

**MySQL**
- Database management
- Data validation
- Relational and reference checks
- SQL queries and business analysis

**Microsoft Power BI**
- Data modelling
- DAX measures
- Interactive dashboards
- KPI reporting and business insights

## Stakeholders
1. E-Commerce Operations Team
2. Warehouse Managers
3. Logistics Team
4. Customer Experience Team
5. Finance Team
6. Senior Management

## Project Scope

**In Scope**
- Customer and product data analysis
- Order volume, status, and cancellation analysis
- Payment performance and refund analysis
- Warehouse and courier delivery performance
- Data validation and KPI calculation
- Excel and Power BI dashboard development
- Business findings and recommendations

**Out of Scope**
- Real-time order tracking
- Live integration with e-commerce platforms
- Actual changes to warehouse or courier operations
- Predictive modelling and deployment

## Dataset Overview

The project contains eight datasets representing different areas of e-commerce operations.

| Dataset | Description |
|---|---|
| customers | Customer details and registration information |
| products | Product names, categories, costs, and selling prices |
| orders | Customer orders, order dates, values, and statuses |
| order_items | Products and quantities included in orders |
| payments | Payment details, status, and amounts |
| shipments | Shipment, courier, and delivery information |
| returns | Product return and refund information |
| support_tickets | Customer complaints and ticket resolution information |

## Dataset Record Count Summary

| Table | Expected Records | Actual Records |
|---|---:|---:|
| customers | 50,000 | 50,000 |
| products | 2,000 | 2,000 |
| orders | 150,000 | 150,000 |
| order_items | 225,000 | 225,000 |
| payments | 150,000 | 150,000 |
| shipments | 150,000 | 150,000 |
| returns | 18,000 | 18,000 |
| support_tickets | 30,000 | 30,000 |
| **Total** | **775,000** | **775,000** |

All eight tables matched their expected record counts.

## Data Cleaning & Validation

Data quality checks included:
- Record count validation
- Duplicate identifier checks
- Full-row duplicate checks
- Missing value validation
- Foreign key and reference validation
- Numeric value validation
- Date validation
- Text consistency validation

**Key Validation Results**

| Validation Area | Result |
|---|---|
| Total Records | 775,000 |
| Duplicate Identifiers | 0 |
| Full-Row Duplicates | 0 |
| Unmatched References | 0 in the listed checks |
| Invalid Numeric Values | 0 in the listed checks |
| Invalid Dates | 0 in the latest listed validation |
| Text Consistency Issues | 0 in the listed checks |
| Missing Actual Delivery Dates | 21,028 |

**Important Data Quality Observation**

The `shipments.actual_delivery_date` column contains 21,028 missing values. These blanks were retained without assigning estimated dates.

The latest SQL validation returned zero missing values for `support_tickets.resolution_date`.

## Entity Relationship Overview

The project uses eight logically related tables:

- customers → orders
- orders → order_items
- products → order_items
- orders → payments
- orders → shipments
- orders → returns
- products → returns
- customers → support_tickets
- orders → support_tickets

These relationships were logically validated. They were not declared as database primary key and foreign key constraints in the supplied MySQL schema.

## KPI Dictionary

| KPI | Business Definition |
|---|---|
| Total Orders | Total number of unique orders |
| Delivered Orders | Number of delivered orders |
| Cancelled Orders | Number of cancelled orders |
| Cancellation Rate | Cancelled Orders / Total Orders × 100 |
| Total Order Value | Sum of order values |
| Average Order Value | Total Order Value / Total Orders |
| On-Time Delivery % | On-Time Shipments / Eligible Delivered Shipments × 100 |
| Average Delivery Delay | Average delay days for late shipments |
| Total Returns | Total unique return records |
| Return Rate | Returned Orders / Total Orders × 100 |
| Payment Failure Rate | Failed Payments / Total Payments × 100 |
| Total Refund Amount | Sum of returns refund amount |
| Customer Complaints | Total support tickets |
| Resolved Tickets % | Resolved Tickets / Total Support Tickets × 100 |

**KPI Calculation Notes**
- Total Order Value is calculated from the orders table; refunds are not subtracted.
- Average Order Value is calculated at the order level.
- On-Time Delivery excludes shipments that are still in transit or have not been shipped.
- Return Rate counts each returned order only once.
- Payment Failure Rate uses payment records as its denominator.
- Total Refund Amount uses `returns.refund_amount`; the same refund must not be added again from payment records.
- Related tables must be aggregated at their appropriate level before joining to avoid double-counting.

## KPI Reconciliation & Validation

The following KPI values were recorded and validated across Excel, MySQL, and Power BI.

| KPI | Excel | MySQL | Power BI |
|---|---:|---:|---:|
| Total Orders | 150,000 | 150,000 | 150K |
| Delivered Orders | 99,046 | 99,046 | 99K |
| Cancelled Orders | 12,070 | 12,070 | 12K |
| Late Shipments | 71,584 | 71,584 | 71,584 |
| Payment Failures | 7,546 | 7,546 | 8K |
| Total Returns | 18,000 | 18,000 | 18K |

Power BI KPI cards use thousands (K) formatting for some values. The underlying values were validated against MySQL results.

## SQL Analysis & Database Validation

MySQL was used for:
- Table record count validation
- Unique identifier and duplicate checks
- Missing value checks
- Reference validation between related tables
- Numeric value validation
- Date validation
- Text consistency checks
- Business KPI calculations

The SQL scripts and corresponding query outputs are maintained separately in the project folder.

## Microsoft Excel Analysis

Excel was used for:
- Dataset exploration
- Record count review
- Missing value checks
- Duplicate checks
- Reference matching checks
- KPI calculations
- Business reporting
- Dashboard preparation

## Microsoft Power BI Dashboard

Power BI was used to present operational KPIs and business performance through interactive visualizations.

The dashboard supports analysis of:
- Order performance
- Order status distribution
- Delivery performance
- Payment performance
- Product returns
- Customer complaints
- Ticket resolution

The Power BI dashboard file is maintained separately in the project folder.

## Business Findings

The following findings are supported by the available dataset validation results.

| Business Finding | Value |
|---|---:|
| Total Orders | 150,000 |
| Delivered Orders | 99,046 |
| Cancelled Orders | 12,070 |
| Late Shipments | 71,584 |
| Payment Failures | 7,546 |

These findings highlight operational areas that may require further investigation. They do not independently establish the reasons behind these issues or measured improvements.

## Business Issues Identified

1. **Missing Actual Delivery Dates:** 21,028 shipment records have missing `actual_delivery_date` values.
2. **Date Storage Format:** Date fields are stored as TEXT in the supplied MySQL schema.
3. **Logical Relationships:** The supplied schema does not show declared primary key and foreign key constraints.

## Business Recommendations
1. Improve delivery date tracking and regularly review missing delivery dates.
2. Standardise date formats and date validation during data ingestion.
3. Consider implementing appropriate primary key and foreign key constraints after validating the database design.
4. Monitor cancellation rate, payment failure rate, on-time delivery percentage, and return rate.
5. Track ticket resolution and customer ratings to identify customer support improvement opportunities.

## Assumptions & Limitations
- The analysis uses a synthetic dataset supplied for training.
- The dataset represents a fictional Indian e-commerce company.
- Analysis is based on the available records and columns.
- Missing actual delivery dates were retained without assigning estimated dates.
- Date-related columns are stored as TEXT in the supplied MySQL schema.
- Relationships were logically validated but not declared as database constraints.
- Dashboards are not connected to a live business system.
- Findings and recommendations are based on the available data and do not represent measured improvements after implementation.

## Project Deliverables
- Eight datasets
- Data quality validation
- Data dictionary
- Entity relationship overview
- KPI dictionary
- SQL scripts and query outputs
- Excel analysis and dashboard
- Power BI dashboards
- Business findings and recommendations
- Project documentation

## Skills Demonstrated
- Microsoft Excel
- MySQL and SQL
- Microsoft Power BI
- Data Cleaning and Validation
- Relational Data Analysis
- KPI Development
- DAX
- Data Modelling
- Dashboard Development
- Business Intelligence
- Operational Performance Analysis
- Business Reporting

## Conclusion
This project provides a structured approach to analysing e-commerce operations across customers, products, orders, payments, shipments, returns, and customer support.

The eight datasets contain 775,000 records matching the expected record count. Data validation was performed to examine missing values, duplicate records, reference relationships, numeric values, dates, and text consistency.

MySQL supported database validation and SQL analysis, Excel supported dataset exploration and dashboard preparation, and Power BI supported interactive business reporting.

The project demonstrates how data analytics tools can help monitor operational performance, identify data quality gaps, and support informed business decisions.
