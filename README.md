# UK Electricity Grid Analysis — Python EDA

## Overview
Exploratory data analysis of 279,264 half-hourly UK electricity grid 
records from 2009 to 2024, using Python (Pandas, Matplotlib, Seaborn). 
Built to identify long-term demand trends, renewable generation growth, 
and the UK's evolving dependence on European electricity imports.

**Tool:** Python (Pandas, Matplotlib, Seaborn)  
**Dataset:** National Grid ESO Settlement Period Data (Kaggle)  
**Records:** 279,264 half-hourly readings across 15 years (2009–2024)  
**GitHub:** github.com/dhanyahegde0304-scotland/uk-energy-eda

---

## Business Problem
A sustainability consultancy needs to understand three things:
1. Has UK electricity demand risen or fallen since 2009?
2. How has renewable generation (wind and solar) grown — and is 
   capacity being fully utilised?
3. Is the UK becoming more or less dependent on European electricity 
   imports?

---

## Charts & Findings

### Finding 1 — UK electricity demand has fallen significantly since 2009
![Demand Trend](chart1_demand_trend.png)

Despite population growth and electrification of transport, average 
national demand has declined — driven by energy efficiency improvements 
in appliances, insulation, and industrial processes. COVID-19 caused 
a sharp additional drop in 2020 as commercial activity halted.

---

### Finding 2 — Renewable generation has grown dramatically
![Renewables Growth](chart2_renewables.png)

Both wind and solar generation have grown substantially since 2009. 
Solar peaks in summer months while wind is more consistent year-round — 
this seasonal imbalance has implications for grid stability and storage 
investment decisions.

---

### Finding 3 — Seasonal demand peaks sharply in winter months
![Seasonal Patterns](chart3_seasonal.png)

December and January average significantly higher demand than summer 
months — driven by heating, reduced daylight hours, and shorter days. 
This seasonal pattern is consistent across all 15 years of data.

---

### Finding 4 — UK electricity import dependency is evolving
![Import Export](chart4_imports.png)

The UK has historically relied on imports during peak demand periods. 
As domestic renewable capacity grows, this import dependency is 
changing — with some recent years showing net export periods for 
the first time.

---

## Data Quality Notes
- 279,264 records with no missing values in core demand columns
- Missing values in 5 interconnector columns are expected — NSL 
  (Norway), ElecLink (France), Viking (Denmark), and Greenlink 
  (Ireland) cables were built after 2009 and only appear from 
  their operational start dates
- Missing interconnector values treated as zero flow (cable 
  did not exist = zero flow, not missing data)

---

## Recommendations
1. Prioritise wind capacity investment over solar given its higher 
   and more consistent utilisation rate across all seasons
2. Investigate post-2020 demand patterns to separate permanent 
   efficiency gains from temporary COVID effects
3. Expand interconnector capacity to Norway and Denmark — these 
   provide access to hydroelectric and wind surplus during UK 
   low-generation periods

---

## Python Skills Demonstrated

| Skill | Used for |
|---|---|
| Pandas (groupby, agg, dt accessor) | Aggregating 279K rows to daily and annual summaries |
| datetime handling | Extracting year, month, hour from settlement periods |
| Missing value strategy | fillna(0) for interconnectors with domain knowledge justification |
| Matplotlib subplots | Side-by-side chart layout for renewable comparison |
| Conditional colour mapping | List comprehensions for semantic bar colouring |
| axvspan | Highlighting COVID anomaly period on demand chart |
| os.path | Verifying all output files saved correctly |
| Data storytelling | Markdown narrative explaining each finding in plain English |

---

## Files in This Repository
- `README.md` — this file  
- `uk_electricity_consumption_analysis.ipynb` — full Jupyter notebook  
- `uk_electricity_consumption_analysis.html` — viewable without Python  
- `chart1_demand_trend.png` — national demand trend 2009–2024  
- `chart2_renewables.png` — wind and solar generation growth  
- `chart3_seasonal.png` — monthly demand seasonality  
- `chart4_imports.png` — UK net electricity import/export