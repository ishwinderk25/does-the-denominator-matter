# Carbon intensity of LVMH, Kering and Richemont: does the denominator change the story?

A reproducible research dataset and Python notebook comparing revenue-based and alternative cost-based carbon intensity for LVMH, Kering and Richemont across two comparison periods, 2024 and 2025. It accompanies the working paper *Does the Denominator Matter? Carbon Intensity of LVMH, Kering and Richemont* (in preparation).

**Status:** work in progress. This is a three-company case study, not a statistical test.

## Question

Does the ranking of the three groups, or the size of the gaps between them, change when total emissions (Scope 1 + 2 + 3) are divided by revenue versus by the cash cost of production?

## Method in brief

- **Footprint** = Scope 1 + Scope 2 (location-based) + Scope 3, measured in tonnes CO2e.
- **Revenue-based intensity** = total footprint / revenue, measured in tCO2e per EUR million.
- **Baseline cost-based intensity (Spec 3)** = total footprint / (cost of sales + increase in inventories - increase in payables). This is an accounting-based, working-capital-adjusted cost-of-sales proxy, not a direct observation of supplier cash payments or physical production expenditure.
- **Sensitivity (Spec 2)** adds total capital expenditure to the Spec 3 denominator. Total CapEx may include investments unrelated to production, so this specification is not interpreted as a pure production-cost measure.
- The study applies an existing cost-based scaling approach to three luxury groups. It does not claim to invent the metric.

## Files

| File | What it is |
|---|---|
| `Financial_ESG_Performance_Of_European_Luxury_Houses_v9.xlsx` | Verified inputs (sheet `Study_2024_25`), source page for every figure, and a validation log (`Notes_Checks`) |
| `carbon_intensity_notebook.ipynb` | Recomputes everything from the raw inputs, checks it against the spreadsheet, adds ranks, gap analysis and a linear algebra section |
| `study_results.csv` | Notebook output table |
| `intensity_comparison.png` | Chart produced by the notebook |
| `DATA_DICTIONARY.md` | Meaning of every column |

## How to run
```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install ipykernel
```

Open `carbon_intensity_notebook.ipynb` in VS Code, select the `.venv` Python environment as the notebook kernel, then choose **Restart and Run All**.

The notebook should execute from the first cell without errors. One consistency check should report that the notebook and spreadsheet agree on all 18 intensity values.




## Data sources

All figures are taken from the companies' published reports. Page numbers are PDF page numbers and are recorded in the workbook next to every input.

| Company | Financial figures | Emissions |
|---|---|---|
| LVMH | Financial Documents, December 2024 and 2025 | Universal Registration Document 2025, p. 83 |
| Kering | Financial Documents 2024 and 2025 | Universal Registration Document 2025, p. 207 |
| Richemont | Annual Reports FY25 and FY26 | Non-Financial Report 2026, p. 25 (restated, excluding YNAP) |

The source documents are not redistributed here. Download them from each company's investor pages.

## Known limitations

- Three companies and two years: descriptive only.
- Kering's 2025 financials exclude Kering Beauté, while its 2024 financials include it; the emissions boundary for 2025 is not yet confirmed.
- Richemont (year ending 31 March) is paired with the other two groups' calendar years, giving about nine months of overlap.
- Richemont's payables input is the change in current liabilities, not trade payables alone.
- Depreciation inside cost of sales is not adjusted for, because none of the three groups discloses it.
- Scope 3 is almost all of every footprint and is the least precisely measured scope.

## Author

Ishwinder Kaur, linkedin.com/in/ishwinderkaur25 .

## Licence

Code and notebook are intended to be released under the MIT License, subject to inclusion of the LICENSE file. The underlying company data remain attributable to their original published reports.