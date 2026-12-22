# Salary Intelligence Dashboard

How do advertised salaries for data roles vary by job title, country, and remote work arrangement, and how did hiring activity change during 2023? This Excel dashboard answers that question using **22,002** data-related job postings.

**Headline findings**

- Senior Data Scientists recorded the highest average annual salary at **$154,206** across **1,690** postings (median **$155,500**).
- Remote positions averaged **$131,615**, compared with **$121,830** for non-remote positions — an approximately **8%** observational premium.
- Across all postings, the average salary was **$123,288** and the median was **$115,000**, a gap consistent with a right-skewed distribution.
- Job posting volume declined toward the end of 2023, while average salaries fluctuated.

![Salary Intelligence Dashboard showing KPI cards, monthly hiring trends, salary by job role, remote vs non-remote pay, and Country and Job Role slicers](dashboard.png)

The screenshot above is a static view of the unfiltered dashboard. Open the workbook in Microsoft Excel to use the Country and Job Role slicers.

## Snapshot

| Metric | Value |
| --- | --- |
| Job postings | 22,002 |
| Average annual salary | $123,288 |
| Median annual salary | $115,000 |
| Highest-paying role (average) | Senior Data Scientist — $154,206 |
| Remote vs non-remote average | $131,615 vs $121,830 |

All figures above are the unfiltered dashboard and workbook results.

## Tools and Excel techniques

This project was built entirely in Microsoft Excel.

- Excel Tables for the cleaned job-posting dataset
- Data cleaning and validation, including blank-field checks
- PivotTables and PivotCharts
- Interactive Country and Job Role slicers
- Dynamic KPI cards driven by `GETPIVOTDATA`
- Lookup, filter, and aggregation formulas: `XLOOKUP`, `FILTER`, `UNIQUE`, `MEDIAN`, `AVERAGE`, `AVERAGEIF`, `COUNT`, `COUNTIF`, `COUNTIFS`, `COUNTBLANK`
- A slicer-aware median using `LET`, `SCAN`, `LAMBDA`, `FILTER`, and `XLOOKUP`
- Descriptive statistics and salary-distribution bins
- Combo, bar, and line charts for dashboard and trend views

## Dashboard features

- **Total Jobs:** Dynamic count of job postings for the current slicer selection
- **Average Salary:** Average compensation based on the selected filters
- **Median Salary:** Custom interactive median calculation
- **Salary by Job Role:** Comparison of average salaries across data professions
- **Remote vs Non-Remote:** Comparison of average compensation by work arrangement
- **Monthly Hiring Trends:** Job posting volume and average salary throughout 2023
- **Interactive Filters:** Country and Job Role slicers

## Key insights

### 1. Senior Data Scientists earn the highest average salaries

Senior Data Scientists recorded an average annual salary of $154,206 across 1,690 job postings, with a median salary of $155,500.

The relatively small difference between the mean and median suggests limited overall salary skewness for this role.

### 2. Remote jobs show higher average salaries

Remote positions averaged $131,615 annually, compared with $121,830 for non-remote positions.

This represents an approximately 8% salary premium. The relationship is observational and does not establish causation.

### 3. Higher salaries pull the overall average upward

Across 22,002 postings:

- Average salary: $123,288
- Median salary: $115,000

The higher mean is consistent with a right-skewed salary distribution, where high-paying positions increase the overall average. The median is therefore a useful companion measure of typical advertised compensation.

### 4. Hiring activity declined toward the end of 2023

Job posting volumes decreased toward the end of 2023, while average salaries remained relatively stable or fluctuated.

One possible explanation is a changing mix of entry-level and experienced positions. Further analysis would be required to confirm this hypothesis.

## Methodology

1. Cleaned and validated the original dataset, including checks for blank fields.
2. Standardized salary values and posting dates in an Excel Table.
3. Calculated descriptive statistics, including average, median, minimum, and maximum salary.
4. Analyzed compensation across job roles, countries, and remote work arrangements.
5. Flagged country-level results with small sample sizes during the country analysis.
6. Built salary-distribution bins and monthly hiring summaries for 2023.
7. Created PivotTables and PivotCharts to summarize the data.
8. Built an interactive dashboard with slicers, dynamic KPIs, and a custom median calculation.
9. Validated calculations and documented key findings.

## Data limitations

- Job postings do not necessarily represent actual salaries paid.
- Some countries and job roles have small sample sizes.
- Salary differences may reflect seniority, experience, location, or employer characteristics.
- Observed relationships should not be interpreted as causal effects.

## Repository contents

| File | Description |
| --- | --- |
| [`README.md`](README.md) | Project overview, findings, methodology, and usage notes |
| [`dashboard.png`](dashboard.png) | Static screenshot of the Excel dashboard |
| [`data_jobs_salary_project.xlsx`](data_jobs_salary_project.xlsx) | Interactive Excel workbook |

### Workbook worksheets

| Worksheet | Purpose |
| --- | --- |
| Dashboard | KPI cards, charts, and Country / Job Role slicers |
| Key Findings | Written summary of the four headline insights |
| Salary Analysis | Overall, role, remote-work, and country salary statistics |
| Time Analysis | Monthly posting counts and salary trends for 2023 |
| Salary Distribution | Salary-range counts and role-level salary lists |
| Data Quality | Blank-field checks on the source table |
| Salary Data | Cleaned job-posting records used in the analysis |

Supporting PivotTable and median-calculation sheets are included in the workbook for the dashboard calculations.

## How to use

1. Download [`data_jobs_salary_project.xlsx`](data_jobs_salary_project.xlsx) from this repository.
2. Open the workbook in Microsoft Excel. Slicers, PivotTables, and the dynamic median calculation are designed for Excel.
3. Go to the **Dashboard** worksheet.
4. Use the Country and Job Role slicers to explore the data.
5. Review **Key Findings** and the supporting analysis worksheets for the calculations behind the dashboard.
