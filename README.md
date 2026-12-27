# Does the Denominator Matter? Carbon Intensity of LVMH, Kering and Richemont

A reproducible research dataset and Python notebook comparing revenue-based and alternative cost-based carbon intensity for LVMH, Kering and Richemont across two comparison periods, 2024 and 2025. It accompanies the working paper *Does the Denominator Matter? Carbon Intensity of LVMH, Kering and Richemont* (in preparation).

**Status:** preparing first public release (v1.0). This is a three-company case study, not a statistical test.

## Question

Does the ranking of the three groups, or the size of the gaps between them, change when total emissions (Scope 1 + 2 + 3) are divided by revenue versus by the working-capital-adjusted cost-of-sales measures?

## Method in brief

- **Footprint** = Scope 1 + Scope 2 (location-based) + Scope 3, measured in tonnes CO2e.
- **Revenue-based intensity** = total footprint / revenue, measured in tCO2e per EUR million.
- **Baseline cost-based intensity (Spec 3)** = total footprint / (cost of sales + increase in inventories - increase in payables). This is an accounting-based, working-capital-adjusted cost-of-sales proxy, not a direct observation of supplier cash payments or physical production expenditure.
- **Sensitivity (Spec 2)** adds total capital expenditure to the Spec 3 denominator. Total CapEx may include investments unrelated to production, so this specification is not interpreted as a pure production-cost measure.
- The study applies an existing cost-based scaling approach to three luxury groups. It does not claim to invent the metric.

## Files

| File | What it is |
|---|---|
| `Does_the_denominator_matter_Data_and_Calculations.xlsx` | Research inputs, source references and calculations in the `Study_2024_25` sheet |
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

The notebook should execute from the first cell without errors. The notebook verifies agreement between the independently calculated results and the spreadsheet for all 42 intensity values (seven measures across six company-period observations), and checks all 42 corresponding rankings.




## Data sources

All financial and emissions inputs were transcribed from publicly available company reports. The page references below are PDF page numbers. The original reports are not redistributed in this repository; readers should consult the publishers' official investor-relations websites.

| Company | Financial sources | Emissions source |
|---|---|---|
| LVMH | Financial Documents, December 2024 (p. 9) and December 2025 (pp. 9, 48) | Universal Registration Document 2025, p. 83 (2024 figure as restated) |
| Kering | Financial Document 2024 (pp. 38, 42, 74, 75); Financial Document 2025 (pp. 40, 46, 83, 84) | Universal Registration Document 2025, p. 207 |
| Richemont | Annual Report and Accounts FY25 (pp. 85, 88, 127); Annual Report and Accounts FY26 (pp. 13, 16, 54, including FY25 comparatives) | Non-Financial Report 2026, p. 25 (restated, excluding YOOX NET-A-PORTER) |

Monetary values are in EUR millions and emissions are in tonnes of CO2-equivalent. The workbook records the source and page reference alongside each input.

The validation checks compare calculated emissions totals with figures printed in the source reports. These checks confirm transcription against reported totals; they are not an independent audit or verification of the companies' emissions data.

The financial and emissions reporting periods are not perfectly aligned across all companies.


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
