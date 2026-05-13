# Data model — star schema

## Relationships (all 1 → many, single direction)

```
                     ┌──────────────┐
                     │  dim_date    │
                     │  date_id PK  │
                     └──────┬───────┘
                            │
        ┌───────────────────┼─────────────────────────┐
        │                   │                         │
┌───────▼────────┐  ┌───────▼────────┐    ┌───────────▼─────────┐
│ fact_production│  │  fact_energy   │ …  │  fact_emissions     │
└───────┬────────┘  └───────┬────────┘    └───────────┬─────────┘
        │                   │                         │
        └───────────┬───────┴─────────────┬───────────┘
                    │                     │
            ┌───────▼──────┐    ┌─────────▼──────┐
            │  dim_plant   │    │  dim_product   │
            │ plant_id PK  │    │ product_id PK  │
            └──────────────┘    └────────────────┘

dim_equipment ─→ fact_downtime, fact_maintenance  (via equipment_id)
dim_shift     ─→ fact_labor                       (via shift_id)
```

## Tables

### Dimensions

| Table | Grain | Key columns |
|-------|-------|-------------|
| `dim_date` | one row per calendar day | `date_id` (YYYYMMDD int), date, year, quarter, month, week, day_of_week, is_weekend |
| `dim_plant` | one row per plant | `plant_id`, plant_name, country, region, segment (Upstream/Midstream/Downstream), commissioned_year, capacity_bpd, plant_age |
| `dim_product` | one row per product | `product_id`, product_name, segment, uom, avg_price_usd |
| `dim_equipment` | one row per asset | `equipment_id`, plant_id, equipment_type, install_year, reliability_score |
| `dim_shift` | one row per shift | `shift_id` (S1/S2/S3), shift_name, start_time, end_time |

### Facts

| Table | Grain | Measures |
|-------|-------|----------|
| `fact_production` | plant × product × day | planned_output, actual_output, yield_pct |
| `fact_downtime` | event | downtime_hours, reason, equipment_id |
| `fact_energy` | plant × day | electricity_mwh, natgas_mmbtu, energy_cost_usd |
| `fact_labor` | plant × shift × day | headcount, labor_hours, overtime_hours, labor_cost_usd |
| `fact_safety` | incident | severity, lost_days |
| `fact_emissions` | plant × day | co2_tonnes, methane_tonnes, nox_tonnes, flaring_tonnes |
| `fact_maintenance` | event | maintenance_type, maintenance_cost_usd |

## Power BI setup notes

1. **Mark `dim_date` as date table** (Model view → Table tools → Mark as date table → pick the `date` column).
2. Set the join from each fact's `date_id` (int) → `dim_date.date_id`.
3. Hide all `*_id` foreign-key columns in fact tables from report view (right-click → Hide in report view).
4. Sort `dim_date[month_name]` by `dim_date[month]` to keep month order correct in visuals.
5. Disable auto-detect relationships — wire them manually so nothing weird gets created.
6. Set `efficiency_factor` is **not** in the CSV (it's only used during generation as the hidden bias). Don't expose it on dashboards — let the KPIs reveal who's efficient.
