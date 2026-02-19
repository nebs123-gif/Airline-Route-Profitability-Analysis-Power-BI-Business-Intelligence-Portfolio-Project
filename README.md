Airline-Route-Profitability-Analysis-Power-BI-Business-Intelligence-Portfolio-Project
This project delivers a two-page interactive Power BI report analysing the full-year flight-level financial performance of a major Middle Eastern carrier operating out of Dubai International (DXB). The dataset covers 7,974 flights across 30 routes — short, medium, and long haul — with 14 granular cost categories per flight.


 Airline Route Profitability Analysis
 Power BI Business Intelligence Portfolio Project


 Project Summary

This project delivers a two-page interactive Power BI report analysing the full-year flight-level financial performance of a major Middle Eastern carrier operating out of Dubai International (DXB). The dataset covers 7,974 flights across 30 routes — short, medium, and long haul — with 14 granular cost categories per flight.

The report answers two core business intelligence questions that matter directly to network planners and finance teams:

> 1. Route Profitability — Which routes generate the highest margins? Which are consistent loss-makers?
>
> 2. Cost Structure Decomposition — How does the cost mix fundamentally differ between short-haul and long-haul operations?


 Dashboard Pages

 Page 1 — Route Profitability Analysis

![Route Profitability Dashboard]

| Visual | Purpose |
|---|---|
| KPI Cards | Headline metrics: Total Revenue ($2.37bn), Total Profit ($575.48M), Profit Margin (24.3%), Avg Load Factor (0.80), Loss Flight % (33.71%) |
| Ranked Bar Chart | All 30 routes sorted by total annual profit — green bars (profitable) and red bars (loss-making) |
| Scatter Plot | Profit Margin % vs Load Factor, bubble-sized by Revenue, coloured by haul category — reveals structural vs demand-driven losses |
| Donut Chart | Total profit contribution by haul type — visualises Long Haul's dominance |
| Revenue by Category | Side-by-side revenue scale comparison: Long Haul ($1.81bn), Medium Haul ($0.46bn), Short Haul ($0.10bn) |
| Slicers | Route Category and Season filters — fully cross-filter all visuals |


Page 2 — Cost Structure Dashboard

[Cost Structure Dashboard]

| Visual | Purpose |
|---|---|
| 100% Stacked Bar | 14 cost categories as a % of total cost for each haul type — directly compares cost composition |
| Clustered Column | Key cost drivers side-by-side: Fuel, Ground Operations, Sales & Distribution, Overhead |
| Waterfall Chart | Profit decomposition from Long Haul (+$0.52bn) through Medium Haul (+$0.08bn) to Short Haul (-$0.02bn) to total |
| Decomposition Tree | Drill-down from Total Profit → Haul Type → Season → Individual Route — interactive AI visual |


 Dataset

| Attribute | Detail |
|---|---|
| Source | Simulated flight-level financial data (FY 2024) |
| File | `airline_route_profitability.csv` |
| Rows | 7,974 flight records |
| Columns | 33 (demographics, operational metrics, 14 cost line items, revenue, profit) |
| Hub | Dubai International Airport (DXB) |
| Routes | 30 unique routes across 3 haul categories |
| Seasons | Peak, Normal, Shoulder, Low |

Key Columns


Flight_Number, Flight_Date, Route, Aircraft_Type, Route_Category,
Passengers, Load_Factor, Flight_Hours, Season, Demand_Level,
Ticket_Revenue, Ancillary_Revenue, Total_Revenue,
Fuel_Cost, Maintenance_Cost, Crew_Cost, Depreciation_Cost,
Insurance_Cost, Airport_Fees, Catering_Cost, Handling_Cost,
Navigation_Fees, Sales_Distribution_Cost, Passenger_Service_Cost,
Overhead_Cost, Marketing_Cost, IT_Systems_Cost,
Total_Cost, Profit, Profit_Margin
```


 Technical Build

 Tools & Stack

- Microsoft Power BI Desktop — report development
- Power Query (M language) — data loading, type correction, derived columns
- DAX — all KPI measures and dynamic calculations
- Power BI Service — publishing and sharing

 Power Query Transformations

m
// Added Month Name column for time-based filtering
= Table.AddColumn(Source, "Month_Name", each
    Date.MonthName([Flight_Date]), type text)

// Added Month Number for correct chronological sort
= Table.AddColumn(#"Added Month Name", "Month_Num", each
    Date.Month([Flight_Date]), Int64.Type)

Core DAX Measures

dax
-- Profit Margin (correct ratio, handles divide-by-zero)
Profit Margin % =
    DIVIDE([Total Profit], [Total Revenue], 0) * 100

-- Loss-Making Flight Percentage
Loss Flight % =
    DIVIDE(
        COUNTROWS(FILTER(FlightData, FlightData[Profit] < 0)),
        COUNTROWS(FlightData),
        0
    ) * 100

-- Ground Operations % (the Short Haul structural cost problem)
Ground Operations % =
    DIVIDE(
        SUM(FlightData[Airport_Fees])
            + SUM(FlightData[Catering_Cost])
            + SUM(FlightData[Handling_Cost]),
        [Total Cost],
        0
    ) * 100

-- Conditional bar colour measure
Profit Colour =
    IF([Total Profit] >= 0, "#22C55E", "#EF4444")


 Key Findings

 1 — Long Haul Is the Profit Engine

Long Haul routes generate **$517M in profit at a 28.5% margin, representing over 89% of total network profit despite accounting for only 40% of total flights. The top four routes — DXB-FRA ($99M), DXB-SIN ($91M), DXB-CDG ($90M), and DXB-HKG ($90M) — alone contribute 56% of all network profit.


 2 — Short Haul Is a Structural Loss-Maker

Short Haul routes collectively lose $19.3M at a -19.8% overall margin. Critically, short-haul routes average 80%+ load factors — comparable to profitable long-haul routes. The losses are not a demand problem. They are a structural unit economics problem:

| Cost Category | Long Haul | Short Haul | Δ Difference |
|---|---|---|---|
| Ground Operations (Airport + Catering + Handling) | 4.3% | 20.9% | +16.6 ppts |
| Fuel Cost | 21.7% | 13.6% | -8.1 ppts |
| Sales & Distribution | 21.0% | 12.6% | -8.4 ppts |
| Overhead | 15.8% | 16.5% | ~Equal |

Fixed per-flight costs — airport fees, handling charges, catering — cannot be amortised over sufficient revenue on a 2–3 hour sector.

 3 — The Worst Loss-Makers Are GCC Short-Haul Routes

| Route | Margin | Annual Loss |
|---|---|---|
| DXB-CAI | -70.1% | -$8.2M |
| DXB-AMM | -63.6%| -$7.9M |
| DXB-JED | -57.7% | -$3.9M |
| DXB-RUH | -33.1% | -$2.4M |

These routes show consistent losses across all seasons and demand levels, suggesting route-level structural issues rather than cyclical underperformance.


4 — US Long-Haul Routes Are Outliers

DXB-LAX (-$7.9M, -9.0% margin) and DXB-SFO (-$6.0M, -6.4% margin) are loss-making despite being long-haul. Their load factors are stuck at 73–74%, approximately 8–10 percentage points below the long-haul average. At these fill levels, the very high fuel and depreciation costs on 14–15 hour sectors cannot be covered.

 5 — Seasonality Creates Predictable Losses

| Season | Avg Profit Margin |
|---|---|
| Low | 8.5% |
| Normal | +3.3% |
| Shoulder | +10.1% |
| Peak | +17.6%|

The 26 percentage point swing between Low and Peak season is a direct capacity management lever. Reducing frequency or deploying smaller aircraft on loss-making routes in Low season would significantly reduce the 33.7% loss-flight rate.

 6 — Sales & Distribution Costs Are Abnormally High on Long Haul

Sales & Distribution costs are 21.0% of total costs on Long Haul — equal to Fuel costs on the same routes. This signals heavy dependence on GDS/OTA channels for premium long-haul tickets. A shift toward direct channel sales on the most profitable routes represents a clear margin improvement opportunity without any operational changes.



 Design Decisions

Why a scatter plot for Margin vs Load Factor?
The business hypothesis was that loss-making routes suffer from low passenger demand. The scatter plot disproves this — short-haul routes cluster at similar load factors to profitable long-haul routes, confirming the problem is structural cost, not demand.

Why 100% stacked bars for cost mix?
Different haul types have very different absolute cost levels (a long-haul flight costs ~10x more than short-haul). A 100% stacked view normalises the scale and makes the composition directly comparable — which is the analytically relevant question.

Why include a Decomposition Tree?
The Decomposition Tree allows any viewer to interactively drill from Total Profit down through Haul Type → Season → Route without needing to build new filters. It makes the report self-service for non-technical stakeholders.

  About This Project

This project was built as part of a Business Intelligence analyst portfolio, demonstrating end-to-end skills across data preparation, data modelling, DAX measure development, visual design, and business insight generation.

Skills demonstrated:
- Power Query data transformation (type correction, derived date columns, table renaming)
- DAX measure development (DIVIDE, COUNTROWS, FILTER, conditional logic)
- Multi-page report architecture with drill-through navigation
- Conditional formatting driven by DAX measures
- Business insight extraction and written narrativ

 Dataset is simulated for portfolio purposes. All figures represent modelled airline financial data and do not reflect any real carrier's performance.
