# Customer-Segmentation-RFM-Analysis
Customer segmentation and RFM analysis using SQL, Python and Power BI to identify high-value and at-risk customers

## Project Overview

This end-to-end data analytics project studies the sales data of an online gift retailer (2009-2011). The data is cleaned with **SQL**, customers are segmented with **Python** using RFM analysis, and the results are presented in a **Power BI** dashboard.

## The Problem

An online gift retailer has over a million rows of sales data but no clear view of its customers. It does not know:

- which customers are the most valuable
- which customers have stopped buying
- where to focus its marketing and retention effort

Without this, every customer gets treated the same, and valuable customers can leave unnoticed. The raw data also had inconsistent date formats, duplicate rows, missing customer IDs and negative quantities.

## The Solution

**1. Data cleaning (SQL Server)**
- Combined two years of data (2009-2011) into one table
- Converted dates and prices to the correct data types
- Checked for missing values and invalid quantities
- Removed exact duplicate rows, leaving **1,033,036 rows**

**2. Analysis (Python, pandas)**
- Kept only rows with a customer ID and a positive quantity
- Calculated **RFM** for each customer:
  - **Recency:** how recently they bought
  - **Frequency:** how often they bought
  - **Monetary:** how much they spent
- Scored customers from 1 to 5 and grouped them into segments
- Flagged customers inactive for 90 days as churned

**3. Dashboard (Power BI)**
- Shows key metrics, customer segments, churn and trends in an interactive report
- [View the dashboard (PDF)](Dashboard.pdf)

## Benefits

- Marketing budget can be targeted instead of spread evenly
- Customers at risk of leaving can be identified early
- Revenue dependence on top customers becomes visible
- Decisions are based on data rather than guesswork

## Recommended Actions

| Segment | Suggested action |
|---|---|
| Champions | Reward them with early access and loyalty offers |
| Loyal | Recommend related products |
| New | Send a welcome offer to encourage a second purchase |
| Needs Attention | Send reminders with relevant offers |
| At Risk | Run win-back campaigns before they are lost |
| Lost | Use low-cost campaigns only |

## Tools Used

| Tool | Purpose |
|---|---|
| SQL Server (SSMS) | Data cleaning and duplicate removal |
| Python (pandas) | RFM calculation and customer segmentation |
| Jupyter Notebook | Running the Python analysis |
| Power BI | Interactive dashboard |

## Skills Demonstrated

Data cleaning, data validation, RFM analysis, customer segmentation, churn flagging and data visualization.

## Project Files

| File / Folder | Contents |
|---|---|
| `SQL Files` | Data cleaning scripts |
| `Python Files` | RFM segmentation notebook |
| `Dashboard.pdf` | Power BI dashboard export |
| `Dataset.rar` | Project data |
## Credits

Built by following a tutorial by [Mansi G.](https://www.youtube.com/@Mansi.goel.offical)
