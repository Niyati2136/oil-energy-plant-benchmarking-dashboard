# KPI definitions

Industry-standard metrics for oil & energy. Every dashboard visual should map to one of these.

## Production & yield

| KPI | Formula | Target | Interpretation |
|-----|---------|--------|----------------|
| **Actual Output** | SUM(actual_output) | n/a | Total barrels/mcf/mmbtu produced |
| **Yield %** | actual_output / planned_output × 100 | ≥ 95% | < 90% = serious operational issue |
| **Capacity Utilization** | actual_output / (capacity_bpd × days) | 75–90% | Higher isn't always better (no slack for maintenance) |
| **Production Variance** | actual_output − planned_output | n/a | Negative = miss; trend matters more than absolute |

## Cost & profitability

| KPI | Formula | Target (USD) |
|-----|---------|--------------|
| **Cost per Barrel** | (labor_cost + energy_cost + maint_cost) / actual_output | < $25/bbl upstream |
| **Labor Cost per Barrel** | labor_cost / actual_output | < $8/bbl |
| **Energy Cost per Barrel** | energy_cost / actual_output | < $6/bbl |
| **Maintenance Cost per Barrel** | maint_cost / actual_output | < $4/bbl |
| **Gross Margin per Barrel** | avg_price − cost_per_barrel | > $40/bbl |
| **Plant P&L** | (avg_price × actual_output) − total_cost | n/a |

## Reliability (OEE & downtime)

| KPI | Formula | Industry benchmark |
|-----|---------|--------------------|
| **Availability** | (scheduled_hours − unplanned_downtime) / scheduled_hours | ≥ 95% |
| **Performance** | actual_output / theoretical_max_output | ≥ 90% |
| **Quality** | good_output / total_output | ≥ 99% (assume 99% in synthetic data) |
| **OEE** | Availability × Performance × Quality | World-class ≥ 85% |
| **MTBF** (Mean Time Between Failures) | total_uptime_hours / number_of_failures | Higher = better |
| **MTTR** (Mean Time To Repair) | total_downtime_hours / number_of_failures | Lower = better |

## Labor productivity

| KPI | Formula |
|-----|---------|
| **Output per Labor Hour** | actual_output / labor_hours |
| **Overtime Ratio** | overtime_hours / labor_hours |
| **Headcount per 1000 BPD** | avg_headcount / (actual_output / 1000) |

## Safety (HSE)

| KPI | Formula | Industry benchmark |
|-----|---------|--------------------|
| **TRIR** (Total Recordable Incident Rate) | (recordable_incidents × 200,000) / labor_hours | < 1.0 = excellent |
| **LTIR** (Lost Time Incident Rate) | (lost_time × 200,000) / labor_hours | < 0.5 |
| **Severity Rate** | (lost_days × 200,000) / labor_hours | < 20 |
| **Days Since Last Major Incident** | TODAY() − MAX(major_incident_date) | More = better |

> 200,000 is the OSHA standardization constant: 100 workers × 40 hrs/wk × 50 wks.

## Sustainability (ESG)

| KPI | Formula | Target |
|-----|---------|--------|
| **CO₂ Intensity** | co2_tonnes / actual_output | Falling trend |
| **Methane Intensity** | methane_tonnes / actual_output | Falling trend |
| **Flaring Intensity** | flaring_tonnes / actual_output | Falling trend |
| **Energy Intensity** | (electricity_mwh + natgas_in_mwh_eq) / actual_output | Falling trend |
| **YoY CO₂ Reduction** | (this_year − last_year) / last_year × 100 | Negative is good |

## Maintenance economics

| KPI | Formula | What it tells you |
|-----|---------|-------------------|
| **Preventive : Corrective ratio** | preventive_count / corrective_count | > 2.0 = healthy program |
| **Emergency Maintenance Share** | emergency_cost / total_maint_cost | < 10% is good |
| **Maintenance Cost per Output Unit** | maint_cost / actual_output | Trend over time |

## Composite scorecard (use on Executive page)

For each plant, normalize each KPI to 0–100 (best plant = 100), invert "lower is better" metrics, then average:

```
Plant Score = AVG of normalized( yield_pct, OEE, 1/cost_per_bbl,
                                 1/trir, 1/co2_intensity, 1/energy_intensity )
```

This single number drives the plant ranking on the Executive page.
