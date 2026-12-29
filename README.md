## Folder structure
```
Energy_Report/
├── README.md
└── energy_by_category_report.PNG
└── energy_usage_report.PNG
└── energy.pbix
└── energy_analysis2.pbix
└── energy_analysis3.pbix
└── energy_analysis3.pdf
└── energy_analysis3.PNG

```


# 1. Energy Usage Report (Power BI)
 
## Overview
This report shows how much energy was used, the daily average, the highest reading and the estimated energy cost.
 

<img src="energy_usage_report.PNG" alt="Report">
 
## Data
Sample data typed into Power BI using **Enter data**. The table is named `energy`.
 
| Date | kWh |
|---|---|
| 01 December 2026 | 10 |
| 01 December 2026 | 20 |
| 02 December 2026 | 30 |
| 02 December 2026 | 40 |
 
## Measures
 
| Measure | Formula | Meaning |
|---|---|---|
| Total kWh | `SUM(energy[kWh])` | All energy used |
| Average Daily kWh | `AVERAGEX(VALUES(energy[Date]), [Total kWh])` | Average of the daily totals |
| Peak Demand | `MAX(energy[kWh])` | Largest single reading |
| Tariff | `28` | Example price per kWh in KES |
| Cost | `[Total kWh] * [Tariff]` | Estimated energy cost |
 
## Report layout
 
| Part | Visual | Purpose |
|---|---|---|
| A | Title | Names the report |
| B | Four cards | Total kWh, Average Daily kWh, Peak Demand, Cost |
| C | Date slicer | Filters the report by date |
| D | Column chart | Compares energy used each day |
| E | Table | Lists energy and cost for each date |
 
## Results (all dates)
 
| Measure | Value |
|---|---|
| Total kWh | 100 |
| Average Daily kWh | 50 |
| Peak Demand | 40 kWh |
| Cost | KES 2,500 |
 
**Key finding:** 02 December used 70 kWh, compared with 30 kWh on 01 December.
 
## How to use
1. Open the `.pbix` file in Power BI Desktop.
2. Use the date slicer to choose a period.
3. Read the cards, chart and table, which update to match.
 
## Limitations
- The data is a small sample, not real meter readings.
- The tariff of KES 28 is an example. Replace it with the rate on your bill.
- Cost covers energy only, not other charges or taxes.
- Peak Demand is the largest reading in kWh, not true power demand in kW.
 
<hr>

<i>This was the analysis for two days, with enough data this
 would give a possibility of peak energy consumption </i>

<hr>
<hr>



<hr>
<hr>
<hr>

# 2. Energy Analysis by Category (Power BI)

## Overview
This report shows energy use by equipment, by category and by day, with total energy, peak demand and estimated cost.

<img src="energy_by_category_report.PNG" alt="Report2">




## Data
Sample data typed into Power BI. The table is named `energy`.

| Timestamp | Equipment | Category | kWh |
|---|---|---|---|
| 2026-12-01 08:00 | Lights | Lighting | 4 |
| 2026-12-01 10:00 | Computer | Office | 6 |
| 2026-12-01 14:00 | Air Conditioner | Cooling | 12 |
| 2026-12-01 19:00 | Water Heater | Heating | 8 |
| 2026-12-02 08:00 | Lights | Lighting | 6 |
| 2026-12-02 10:00 | Computer | Office | 14 |
| 2026-12-02 14:00 | Air Conditioner | Cooling | 30 |
| 2026-12-02 19:00 | Water Heater | Heating | 20 |

## Calculated columns

| Column | Formula |
|---|---|
| Date | `DATE(YEAR(energy[Timestamp]), MONTH(energy[Timestamp]), DAY(energy[Timestamp]))` |
| Year | `YEAR(energy[Timestamp])` |
| Month | `FORMAT(energy[Timestamp], "MMMM")` |
| Day | `DAY(energy[Timestamp])` |
| Hour | `HOUR(energy[Timestamp])` |
| Category | `SWITCH(energy[Equipment], "Lights", "Lighting", "Computer", "Office", "Air Conditioner", "Cooling", "Water Heater", "Heating", "Other")` |

## Measures

| Measure | Formula |
|---|---|
| Total kWh | `SUM(energy[kWh])` |
| Peak Demand | `MAX(energy[kWh])` |
| Cost | `[Total kWh] * 28` |

**Tariff:** KES 28 per kWh.

## Visuals

| Visual | Shows |
|---|---|
| Cards | Total kWh, Peak Demand, Cost |
| Bar chart | Energy by equipment |
| Donut chart | Energy by category |
| Line chart | Energy by day |

## Results

| Measure | Value |
|---|---|
| Total kWh | 100 |
| Peak Demand | 30 kWh |
| Cost | KES 2,800 |

| Equipment | Category | kWh | Share | Cost (KES) |
|---|---|---|---|---|
| Air Conditioner | Cooling | 42 | 42% | 1,176 |
| Water Heater | Heating | 28 | 28% | 784 |
| Computer | Office | 20 | 20% | 560 |
| Lights | Lighting | 10 | 10% | 280 |

## Key findings
- Air conditioning is the largest user, at 42% of all energy.
- Cooling and heating together make up 70%.
- Use rose from 30 kWh on 1 December to 70 kWh on 2 December.

## Limitations
- The data is a small sample, not real meter readings.
- Cost covers energy only, not other charges or taxes.
- Peak Demand is the largest reading in kWh, not power demand in kW.

<hr>
<hr>
<hr>
<hr>

# 3. Energy Dashboard (Power BI) <i>energy_analysis3</i>

## Overview
This dashboard shows energy consumption by time, equipment and category, with cost, peak demand and number of appliances.

<img src="energy_analysis3.PNG" alt="energy_analysis3">

## Data
The `energy` table holds 8 sample readings from 1 and 2 December 2026 for 4 appliances.

| Equipment | Category | kWh | Cost (KES) |
|---|---|---|---|
| Air Conditioner | Cooling | 42 | 1,176 |
| Water Heater | Heating | 28 | 784 |
| Computer | Office | 20 | 560 |
| Lights | Lighting | 10 | 280 |

## Measures

| Measure | Formula |
|---|---|
| Total kWh | `SUM(energy[kWh])` |
| Cost | `[Total kWh] * 28` |
| Peak Demand | `MAX(energy[kWh])` |
| Number of Appliances | `DISTINCTCOUNT(energy[Equipment])` |

## Dashboard layout

| Section | Contents |
|---|---|
| Slicers | Date range, Category |
| Top row | KPI cards: Total kWh, Cost, Peak Demand, Appliances |
| Middle row | Line chart: Year → Month → Day with drill-down |
| Bottom row | Bar chart by equipment, pie chart by category |
| Page 2 | Treemap by category |

## Key results

| Indicator | Value |
|---|---|
| Total consumption | 100 kWh |
| Total cost | KES 2,800 |
| Peak demand | 30 kWh |
| Number of appliances | 4 |

## Key findings
- The air conditioner uses the most energy (42%).
- Cooling and heating together account for 70%.
- Consumption rose from 30 kWh on 1 December to 70 kWh on 2 December.

## How to use
1. Choose dates or a category using the slicers.
2. Use the arrows on the line chart to drill down or up.
3. Hover over a chart to see more details.

## Recommendations
- Check air conditioner settings and running hours first.
- Switch off the water heater when it is not needed.
- Collect more days of data before drawing firm conclusions.

## Limitations
- Sample data only, not real meter readings.
- Tariff of KES 28 per kWh; other charges and taxes are excluded.
- Peak demand is the largest reading in kWh, not power in kW.