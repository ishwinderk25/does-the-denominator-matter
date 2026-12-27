# Data dictionary: sheet `Study_2024_25` and `study_results.csv`

All money values are EUR millions. All emissions are tonnes CO2e.

## Inputs (typed from the cited report page)

| Column | Meaning |
|---|---|
| company | LVMH, KERING or RICHEMONT |
| slot | Comparison slot, 2024 or 2025. LVMH and Kering are calendar years; Richemont slot 2024 is FY25 (Apr 2024 - Mar 2025) and slot 2025 is FY26 |
| fin_period | Financial period actually used |
| em_period | Emissions period actually used |
| revenue | Revenue of the financial period |
| cogs | Cost of sales |
| d_inv | Increase in inventories (positive = inventories grew); converted from the cash-flow sign |
| d_pay | Increase in payables (positive = payables grew). Kering: trade payables plus accrued expenses. Richemont: change in current liabilities |
| capex | Total capital expenditure (property, plant, equipment and intangibles; LVMH: operating investments) |
| s1 | Scope 1 emissions |
| s2_lb | Scope 2 emissions, location-based |
| s3 | Scope 3 emissions |

## Derived in the notebook

| Column | Formula |
|---|---|
| footprint | s1 + s2_lb + s3 |
| s12 | s1 + s2_lb |
| out_spec3 | cogs + d_inv - d_pay |
| out_spec2 | out_spec3 + capex |
| int_rev | footprint / revenue |
| int_cogs | footprint / cogs |
| int_cogs_inv | footprint / (cogs + d_inv) |
| int_spec3 | footprint / out_spec3 |
| int_spec2 | footprint / out_spec2 |
| s12_rev | s12 / revenue |
| s12_spec3 | s12 / out_spec3 |
| cost_share | out_spec3 / revenue |
| s3_share | s3 / footprint |

## Ranking columns

All rankings are calculated within each comparison slot. Rank 1 represents the lowest intensity.

| Column | Measure |
|---|---|
| rank_rev | Scope 1+2+3 / revenue |
| rank_cogs | COGS-only intensity |
| rank_cogs_inv | COGS + inventory intensity |
| rank_spec3 | Baseline cost intensity (Spec 3) |
| rank_spec2 | Capex-augmented intensity (Spec 2) |
| rank_s12_rev | Scope 1+2 / revenue |
| rank_s12_spec3 | Scope 1+2 / baseline cost |

## Checks

The notebook compares its derived intensity values against the corresponding formulas in the `Study_2024_25` workbook.

The workbook's emissions checks are not identical across companies:

- LVMH: reported Scope 1 + Scope 2 location-based emissions are compared with the corresponding reported figure.
- Kering: total reported emissions are compared with the sum of Scope 1, Scope 2 location-based and Scope 3.
- Richemont: total reported emissions are compared with the calculated footprint. Small differences may arise because the company reports some emissions figures rounded to one decimal place in ktCO2e.

These checks establish arithmetic consistency with the reported figures, not independent assurance of the underlying emissions data.
