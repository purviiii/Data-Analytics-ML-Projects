# YouTube Channel Engagement & Content Performance Analysis

## Business Objective
Analyzed YouTube creator and engagement metrics to identify patterns across upload frequency, channel types, view rankings, and subscriber conversion to help content creators and marketers optimize their content strategies.

## Dashboard Preview
![YouTube Engagement Dashboard](Dashboard_Preview.png)

## Key Insights & Findings
* **Volume Leaders:** Analyzed **9M total uploads** with **176M average views in the last 30 days**; news networks (*ABP NEWS* at **301K**, *GMA Integrated News*, and *TV9 Bharatvarsh*) dominate high-volume upload activity (>200K uploads).
* **Subscriber Dominance:** **Music (5.26B)** and **Entertainment (5.16B)** lead all categories in total subscriber count.
* **Engagement Efficiency:** **Animals (814.38)** and **Music (573.35)** achieve the highest average views-per-subscriber ratios, showing stronger per-subscriber engagement than higher-volume categories.

## Technical Implementation
* **ETL & Data Cleansing (Power Query):** Cleaned raw YouTube dataset fields, handled missing values, and standardized 30-day average views and upload counts.
* **DAX & Data Modeling:** Created custom DAX measures and calculated columns to evaluate Total Uploads, Minimum View Rank, 30-Day Average Views, and Average Views per Subscriber.
* **Visualizations:** Built KPI cards, a filtered line chart (>200K uploads), Radar Chart, Packed Bubble chart, Decomposition Tree, and summary tables.

## Tools Used
* **Power BI Desktop** (Data Modeling, DAX, Custom Visuals)
* **Power Query** (ETL & Data Cleansing)
