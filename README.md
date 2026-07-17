📊 Financial Sales Performance Dashboard — Power BI

A 4-page executive financial dashboard built in Power BI Desktop using Microsoft's official Financial Sample dataset — covering $118M in revenue across 5 countries, 5 customer segments, and 6 product lines. Designed to mirror the kind of multi-entity financial reporting I deliver professionally at Indochine International.


📌 Dashboard Overview

Total, Revenue - $118.73
MTotal Profit$ - 16.89M
Profit Margin - 14.2%
Units Sold - 1.13M
Countries - 5 (USA, Canada, France, Germany, Mexico)
Segments - 5 (Government, Enterprise, Midmarket, SMB, Channel Partners)
Products - 6 (Amarilla, Carretera, Montana, Paseo, Velo, VTT)
Period - 2013 – 2014


🗂️ Dashboard Pages

Page 1 — Executive Summary

4 KPI cards: Total Revenue · Total Profit · Profit Margin % · Units Sold
Revenue trend line chart (monthly, 2013–2014)
Profit by Country bar chart
Year slicer (2013 / 2014)


Page 2 — P&L & Profitability

P&L by Month — clustered bar (Net Sales · COGS · Profit)
Product × Segment profit margin matrix — conditional formatting
Profit & Margin by Product waterfall chart
Country slicer


Page 3 — Product Analysis

Revenue by Product horizontal bar chart
Units Sold vs Profit Margin % scatter chart
Gross Sales vs Net Sales comparison (discount impact)
Discount Band slicer


Page 4 — Country & Segment Breakdown

Revenue by Country bubble map
Revenue by Country bar chart
Country → Revenue, COGS, Profit, Profit Margin % table



🧮 DAX Measures Built

daxTotal Revenue = SUM('financials'[Net Sales])

Total Profit = SUM('financials'[Profit])

Total COGS = SUM('financials'[COGS])

Profit Margin % = DIVIDE(SUM('financials'[Profit]), SUM('financials'[Net Sales]), 0)

Total Units Sold = SUM('financials'[Units Sold])

MoM Revenue Growth % = VAR CurrentMonth = [Total Revenue]
VAR PrevMonth = CALCULATE([Total Revenue], DATEADD('financials'[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PrevMonth, PrevMonth, 0)

YoY Profit Growth % =
VAR CurrentYear = [Total Profit]
VAR PrevYear = CALCULATE([Total Profit], DATEADD('financials'[Date], -1, YEAR))
RETURN DIVIDE(CurrentYear - PrevYear, PrevYear, 0)


💡 Key Business Insights


🇫🇷 France has the highest profit margin at 15.7% despite being 4th in revenue — most efficient market
🇺🇸 USA leads in revenue ($25M) but has the lowest margin at 12.0% — cost pressure flag
👔 Men's Blazer equivalent (Paseo) is the #1 revenue product
🏢 Enterprise segment shows negative margins (-3.1%) — pricing strategy issue
🤝 Channel Partners deliver the highest margins (73.1%) — most profitable segment
📅 December 2023 was the peak profit month — seasonal demand pattern



🛠️ Technical Skills Demonstrated

SkillImplementation
DAX Measures - Revenue, Profit, Margin %, MoM Growth, YoY Growth
Power Query - Data cleaning, column renaming, type conversion
Data Modelling - Date table, relationships, filter contextVisual Design4-page report, consistent theme, header branding
Financial Analysis - P&L structure, variance analysis, segment profitability
InteractivityCross - filtering, slicers, drill-through ready


▶️ How to Open


Download Sales Demo.pbix
Open in Power BI Desktop (free download at powerbi.microsoft.com)
All data is embedded — no external connections needed
Use the year and country slicers to filter interactively





💼 Industry Relevance

This dashboard directly mirrors the executive reporting I build for my clients:


Multi-country P&L consolidation across entities
KPI tracking vs budget/targets
Segment and product profitability analysis
Currency-aware financial summaries for group leadership



👤 Author

Asif Mahmud Chowdhury
