# DAX measures — copy/paste into Power BI

Create a blank table named `_Measures` (Modeling → New table → `_Measures = {BLANK()}`), then drop each measure below into it. Group them by domain using Power BI's "Display folder" feature.

> Assumes the model has tables as named in `data_model.md`. Adjust column references if you rename anything.

---

## 📊 Production

```DAX
Total Output =
SUM ( fact_production[actual_output] )
```

```DAX
Planned Output =
SUM ( fact_production[planned_output] )
```

```DAX
Yield % =
DIVIDE ( [Total Output], [Planned Output] )
```

```DAX
Production Variance =
[Total Output] - [Planned Output]
```

```DAX
Capacity Utilization % =
VAR DaysInPeriod = DISTINCTCOUNT ( dim_date[date_id] )
VAR TotalCapacity =
    SUMX (
        VALUES ( dim_plant[plant_id] ),
        RELATED ( dim_plant[capacity_bpd] ) * DaysInPeriod
    )
RETURN DIVIDE ( [Total Output], TotalCapacity )
```

---

## 💲 Cost & profitability

```DAX
Labor Cost = SUM ( fact_labor[labor_cost_usd] )
Energy Cost = SUM ( fact_energy[energy_cost_usd] )
Maintenance Cost = SUM ( fact_maintenance[maintenance_cost_usd] )

Total Operating Cost = [Labor Cost] + [Energy Cost] + [Maintenance Cost]
```

```DAX
Cost per Barrel =
DIVIDE ( [Total Operating Cost], [Total Output] )
```

```DAX
Labor Cost per Barrel    = DIVIDE ( [Labor Cost],       [Total Output] )
Energy Cost per Barrel   = DIVIDE ( [Energy Cost],      [Total Output] )
Maint Cost per Barrel    = DIVIDE ( [Maintenance Cost], [Total Output] )
```

```DAX
Revenue =
SUMX (
    fact_production,
    fact_production[actual_output]
      * RELATED ( dim_product[avg_price_usd] )
)
```

```DAX
Gross Profit = [Revenue] - [Total Operating Cost]

Gross Margin % = DIVIDE ( [Gross Profit], [Revenue] )

Gross Margin per Barrel = DIVIDE ( [Gross Profit], [Total Output] )
```

---

## ⚙ Reliability

```DAX
Total Downtime Hours = SUM ( fact_downtime[downtime_hours] )

Unplanned Downtime Hours =
CALCULATE (
    SUM ( fact_downtime[downtime_hours] ),
    fact_downtime[reason] <> "Scheduled Maintenance"
)

Scheduled Hours =
24 * DISTINCTCOUNT ( dim_date[date_id] ) * DISTINCTCOUNT ( dim_plant[plant_id] )
```

```DAX
Availability % =
DIVIDE (
    [Scheduled Hours] - [Unplanned Downtime Hours],
    [Scheduled Hours]
)
```

```DAX
Performance % =
DIVIDE ( [Total Output], [Planned Output] )   -- same as Yield in our model

Quality % = 0.99       -- assumed flat; replace if you add a quality fact

OEE = [Availability %] * [Performance %] * [Quality %]
```

```DAX
Failure Events = COUNTROWS ( fact_downtime )

MTBF (hrs) =
DIVIDE (
    [Scheduled Hours] - [Unplanned Downtime Hours],
    [Failure Events]
)

MTTR (hrs) =
DIVIDE ( [Unplanned Downtime Hours], [Failure Events] )
```

---

## 👷 Labor

```DAX
Labor Hours = SUM ( fact_labor[labor_hours] )
Overtime Hours = SUM ( fact_labor[overtime_hours] )
Avg Headcount = AVERAGE ( fact_labor[headcount] )

Output per Labor Hour = DIVIDE ( [Total Output], [Labor Hours] )

Overtime Ratio = DIVIDE ( [Overtime Hours], [Labor Hours] )
```

---

## 🛡 Safety (HSE)

```DAX
Total Incidents = COUNTROWS ( fact_safety )

Recordable Incidents =
CALCULATE (
    COUNTROWS ( fact_safety ),
    fact_safety[severity] IN { "Recordable", "Lost Time", "Major" }
)

Lost Time Incidents =
CALCULATE (
    COUNTROWS ( fact_safety ),
    fact_safety[severity] IN { "Lost Time", "Major" }
)

Total Lost Days = SUM ( fact_safety[lost_days] )
```

```DAX
TRIR = DIVIDE ( [Recordable Incidents] * 200000, [Labor Hours] )

LTIR = DIVIDE ( [Lost Time Incidents] * 200000, [Labor Hours] )

Severity Rate = DIVIDE ( [Total Lost Days] * 200000, [Labor Hours] )
```

---

## 🌱 Sustainability (ESG)

```DAX
CO2 Tonnes      = SUM ( fact_emissions[co2_tonnes] )
Methane Tonnes  = SUM ( fact_emissions[methane_tonnes] )
NOx Tonnes      = SUM ( fact_emissions[nox_tonnes] )
Flaring Tonnes  = SUM ( fact_emissions[flaring_tonnes] )

CO2 per Barrel     = DIVIDE ( [CO2 Tonnes],     [Total Output] )
Methane per Barrel = DIVIDE ( [Methane Tonnes], [Total Output] )
```

```DAX
Energy Intensity (MWh per kbbl) =
DIVIDE (
    SUM ( fact_energy[electricity_mwh] ) + SUM ( fact_energy[natgas_mmbtu] ) * 0.293,
    [Total Output] / 1000
)
```

```DAX
CO2 YoY % =
VAR Curr = [CO2 Tonnes]
VAR Prev =
    CALCULATE ( [CO2 Tonnes], SAMEPERIODLASTYEAR ( dim_date[date] ) )
RETURN DIVIDE ( Curr - Prev, Prev )
```

---

## 🔧 Maintenance mix

```DAX
Preventive Cost =
CALCULATE ( [Maintenance Cost], fact_maintenance[maintenance_type] = "Preventive" )

Corrective Cost =
CALCULATE ( [Maintenance Cost], fact_maintenance[maintenance_type] = "Corrective" )

Emergency Cost =
CALCULATE ( [Maintenance Cost], fact_maintenance[maintenance_type] = "Emergency" )

Preventive : Corrective Ratio = DIVIDE ( [Preventive Cost], [Corrective Cost] )

Emergency Maint Share = DIVIDE ( [Emergency Cost], [Maintenance Cost] )
```

---

## 🏆 Composite plant score (for Executive page ranking)

This is the headline measure that ranks plants. It normalizes 4 key KPIs to 0–1 against best-in-class across all visible plants, then averages.

```DAX
Plant Score =
VAR ThisYield   = [Yield %]
VAR ThisCost    = [Cost per Barrel]
VAR ThisTRIR    = [TRIR]
VAR ThisCO2     = [CO2 per Barrel]

VAR BestYield   = MAXX ( ALL ( dim_plant[plant_id] ),    [Yield %] )
VAR BestCost    = MINX ( ALL ( dim_plant[plant_id] ),    [Cost per Barrel] )
VAR BestTRIR    = MINX ( ALL ( dim_plant[plant_id] ),    [TRIR] )
VAR BestCO2     = MINX ( ALL ( dim_plant[plant_id] ),    [CO2 per Barrel] )

VAR nYield = DIVIDE ( ThisYield, BestYield )
VAR nCost  = DIVIDE ( BestCost,  ThisCost )
VAR nTRIR  = DIVIDE ( BestTRIR,  ThisTRIR )
VAR nCO2   = DIVIDE ( BestCO2,   ThisCO2 )

RETURN ( nYield + nCost + nTRIR + nCO2 ) / 4
```

---

## 🎛 What-if uplift (after creating a numeric parameter `Improvement %`)

```DAX
Profit Uplift @ Improvement =
VAR Pct = SELECTEDVALUE ( 'Improvement %'[Improvement %], 0 )
VAR BestYield = MAXX ( ALL ( dim_plant[plant_id] ), [Yield %] )
RETURN
    SUMX (
        VALUES ( dim_plant[plant_id] ),
        VAR Gap = BestYield - [Yield %]
        RETURN Gap * Pct * [Revenue]
    )
```

---

## Where to put which measure (page → measures used)

| Page | Headline measures |
|------|-------------------|
| Executive Summary | Plant Score, Yield %, Cost per Barrel, OEE, TRIR, CO2 per Barrel |
| Production | Total Output, Yield %, Production Variance, Capacity Utilization % |
| Cost & Profit | Cost per Barrel, Labor / Energy / Maint per Barrel, Gross Margin, Revenue |
| Reliability | OEE, Availability %, MTBF, MTTR, Total Downtime Hours |
| Safety | TRIR, LTIR, Severity Rate, Recordable Incidents, Total Lost Days |
| Sustainability | CO2 per Barrel, CO2 YoY %, Methane per Barrel, Flaring, Energy Intensity |
