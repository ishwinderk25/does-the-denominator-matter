# Does the Denominator Matter?

**Revenue-Based and Cost-Based Carbon Intensity of LVMH, Kering and Richemont, 2024–2025**

**Working Paper — Version 1.0 (2026)**

**Author:** Ishwinder Kaur  
**DOI:** [https://doi.org/10.5281/zenodo.25689374](https://doi.org/10.5281/zenodo.25689374)  
**Paper and release record:** [Zenodo](https://doi.org/10.5281/zenodo.25689374)

## Overview

This project examines whether the choice of financial denominator changes measured carbon intensity and the relative ranking of LVMH, Kering and Richemont across 2024 and 2025.

The analysis compares revenue-based carbon intensity with alternative cost-based measures. The baseline cost denominator is a working-capital-adjusted cost-of-sales measure:

**COGS + increase in inventories − increase in payables**

A second specification adds total capital expenditure (CapEx).

The emissions measure combines Scope 1, Scope 2 (location-based) and Scope 3 emissions.

## Main finding

The ranking remains unchanged across all seven measures examined in both comparison periods: Richemont has the lowest intensity, LVMH is in the middle, and Kering has the highest.

However, the size of the differences between companies changes depending on the denominator. The paper also examines how cost-to-revenue ratios help explain these differences.

This is a descriptive three-company case study, not a statistical or causal test.

## Repository contents

| File | Description |
|---|---|
| `Financial_ESG_Performance_Of_European_Luxury_Houses_v9.xlsx` | Excel workbook containing the study data and calculations |
| `carbon_intensity_notebook.ipynb` | Python notebook for independent recalculation and validation |
| `study_results.csv` | CSV output containing study results |
| `DATA_DICTIONARY.md` | Description of the data and calculated fields |
| `requirements.txt` | Python package requirements |
| `CITATION.cff` | Citation metadata for the repository and associated paper |
| `LICENCE` | Repository licence |
| `.gitignore` | Files and folders excluded from version control |

## Reproducibility

The accompanying Python notebook independently recalculates the seven intensity measures and checks the results against the workbook. The paper reports agreement across all 42 intensity values and their corresponding 42 rankings.

Consult `DATA_DICTIONARY.md` for descriptions of the dataset and calculated fields.

## Scope and limitations

The analysis covers three luxury groups and two comparison periods. Reporting periods are not perfectly aligned, and financial and emissions reporting boundaries may differ. Scope 3 emissions dominate the reported footprints and rely substantially on estimates.

The findings should therefore be interpreted as descriptive comparisons rather than evidence of causation or a universal ranking of companies.

## Citation

Kaur, I. (2026). *Does the Denominator Matter? Revenue-Based and Cost-Based Carbon Intensity of LVMH, Kering and Richemont, 2024–2025* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25689374

## Licence

See the `LICENCE` file for the repository's software licence. Data remain subject to the terms and attribution requirements of their original sources.
