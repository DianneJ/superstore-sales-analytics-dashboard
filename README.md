# Superstore Sales Analytics Dashboard
## Project Overview
This project analyzes retail sales performance using the Superstore dataset and a multi-page Power BI dashboard.

The objective was to identify the drivers of profitability across products, customer segments, and geographic regions while providing executives with actionable recommendations.

## Business Problem
A retail organization has generated strong sales volume but inconsistent profitability across products, customer segments, and geographic markets.

Leadership wants to understand:

Which products generate the strongest returns?
Which products consistently lose money?
Which customer segments create the most value?
Which regions outperform or underperform?
What factors have the greatest impact on profitability?
The goal of this project was to move beyond revenue reporting and identify the drivers of profitable growth.

## Data Profiling & Assessment
## Key Findings
- No negative sales transactions were identified.
- Product IDs were not unique and required validation before modeling.
- Postal codes were not unique and could not serve as geographic keys.
- Returns were stored at the order level while most analysis occurred at the line-item level.
- Return dates were not available, limiting temporal return analysis.
## Data Optimization
- A star schema was implemented to reduce redundancy and improve analytical performance.
- The optimized model reduced data redundancy by approximately 31%.


<img width="969" height="311" alt="Raw vs Optimized Data" src="https://github.com/user-attachments/assets/48408730-3101-4821-a101-3839c7c6b0e4" />


## Data Modeling
Initial Data Model

<img width="1280" height="720" alt="Initial-Model" src="https://github.com/user-attachments/assets/2bcb1080-c04e-4d5b-9756-4b4cada1928e" />

## Optimized Star Schema

<img width="810" height="673" alt="Star-Schema" src="https://github.com/user-attachments/assets/24a39758-2a98-482f-92e0-d84ec4cbe42a" />


## Dashboard Pages
### Executive Dashboard

<img width="1449" height="803" alt="Executive Summary" src="https://github.com/user-attachments/assets/220da32f-f824-4f75-a60e-101efb916b40" />


### Category Analysis

<img width="1448" height="810" alt="Category Analysis" src="https://github.com/user-attachments/assets/5632719d-e654-4c17-b192-b6c3d541a76f" />


### Segment Analysis
<img width="1456" height="803" alt="Segment Analysis" src="https://github.com/user-attachments/assets/a2ef6d17-24f6-46d1-8f14-85caa0954ec2" />

### Regional Analysis
<img width="1451" height="809" alt="Regional Analysis" src="https://github.com/user-attachments/assets/9a4c3d89-c2a1-4fec-94d9-9bfcd1f7002d" />


### Key Findings & Recommendations
<img width="1449" height="717" alt="Key Findings   Recommendations" src="https://github.com/user-attachments/assets/b83ecef1-554c-483a-978a-bf7dd730e7c7" />

## Key Findings
### Product Performance
- Technology generated the strongest profitability, maintaining margins above 17%.
- Tables and Bookcases consistently produced negative margins.
- Technology consistently outperformed Furniture across customer segments and regions.
## Customer Segments
- Home Office generated a disproportionately large share of profit relative to sales.
- Product mix emerged as a stronger profitability driver than discounting alone.
## Regional Performance
- West generated 37.9% of total profit from 32% of total sales.
- Central generated only 13.6% of total profit despite contributing 22% of sales.
- Negative Furniture margins contributed significantly to Central's underperformance.
## Profitability Drivers
- Product mix explained profitability better than discounting alone.
January 2024 losses were largely attributable to low-margin product concentration.
## Recommendations
- Review Furniture Strategy
## Investigate pricing and discount policies for:

- Tables
- Bookcases
- Expand High-Margin Offerings
## Continue emphasizing:

- Technology
- Office Supplies
- Improve Central Region Profitability
- Investigate the causes of negative Furniture margins and regional pricing differences.

- Monitor Product Mix
- Track category and subcategory mix in addition to revenue volume.

## Technical Skills Demonstrated
- Power BI
- Dashboard Design
- Data Modeling
- Star Schema Development
- DAX
- KPI Design
- Data Analysis
- Data Profiling
- Root Cause Analysis
- Profitability Analysis
- Business Performance Measurement
- Data Transformation
- Power Query
- Data Cleansing
- Relationship Management
- Dimensional Modeling
- Tools Used
- Power BI Desktop
- Power Query
- DAX
- Excel
- GitHub

## Project Files
The Power BI report file is available in the /pbix folder of this repository.
- Superstore Retail Sales Analytics.pbix

