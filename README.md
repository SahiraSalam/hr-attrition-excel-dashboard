# Employee Attrition Analysis | Excel Dashboard

An interactive Excel dashboard built on the IBM HR Analytics dataset (1,470 employees). It answers one question:

> \\\*\\\*Which employee groups are leaving, what is it costing the company, and which of these drivers can HR actually act on?\\\*\\\*

!\[Dashboard preview](images/dashboard-overview.png)

\---

## Key Findings

||Result|
|-|-|
|**Attrition**|237 of 1,470 employees left (**16.1%**)|
|**Cost**|**$10.2M** estimated replacement cost, about **$43K per leaver**|
|**Highest rate**|**Sales Representatives** at 39.8%, roughly 2.5x the company average|
|**Highest total cost**|**Sales Executives** at $3.84M: far more of them, and they earn more than Sales Reps|
|**Overtime**|**30.5%** attrition with overtime vs **10.4%** without, and the gap appears in **8 of 9** job roles|
|**Concentration**|R\&D and Sales account for **96%** of total attrition cost|

**Rate and cost tell different stories.** The role that leaves most often is not the role that costs most.

\---

## What Drives Attrition

|Driver|Highest-risk group|Lowest-risk group|HR can act on it?|
|-|-|-|-|
|Overtime|Yes: 30.5%|No: 10.4%|Yes|
|Stock options|None: 24.4%|Level 1: 9.4%|Yes|
|Business travel|Frequent: 24.9%|None: 8.0%|Yes|
|Job satisfaction|Low: 22.8%|Very High: 11.3%|Yes|
|Job level|Level 1: 26.3%|Level 4: 4.7%|Context|
|Tenure|0-1 yr: 34.9%|10+ yrs: 8.1%|Context|
|Age|Under 25: 39.2%|35-44: 10.1%|Context|
|Marital status|Single: 25.5%|Divorced: 10.1%|Context|

"Context" drivers are useful for deciding *where to look*, but they are not something HR can change.

### Where I would look first

1. **Overtime for junior staff.** Level 1 employees working overtime leave at **52.6%** vs **15.8%** without it.
2. **A risk watchlist.** The High and Critical risk bands are **28% of employees but 68% of all leavers**.
3. **The first year.** One in three employees with 0-1 years of tenure leaves.

\---

## Custom Risk Score

An additive score built in Excel to test whether the drivers combine into something useful.

|Factor|Points||Factor|Points|
|-|-|-|-|-|
|Works overtime|3||Single|1|
|Job level 1|2||Travels frequently|1|
|No stock options|2||Job satisfaction low or medium|1|
|2 years or less at company|2||Commute of 15+ (dataset units)|1|

|Risk Band|Score|Headcount|Attrition Rate|
|-|-|-|-|
|Low|0-2|435|5.5%|
|Medium|3-5|623|8.3%|
|High|6-8|335|31.6%|
|Critical|9+|77|**71.4%**|

Critical-band employees leave at roughly **13x** the rate of Low-band employees.

\---

## Dashboard Contents

* **KPI cards:** employees, leavers, attrition rate, estimated cost, critical-risk employees
* **Who is leaving:** job role, department, tenure, age group
* **Why:** overtime, overtime within each job role, job satisfaction
* **Risk and cost:** attrition by risk band, estimated cost by job role and department
* **Slicers:** Job Role, Department, Gender and OverTime, connected to every pivot table

## Workbook Structure

|Sheet|Purpose|
|-|-|
|`Dashboard`|Final one-page view with charts, slicers and key findings|
|`Drivers`|All pivot tables and chart sources|
|`Main\\\_Data`|Cleaned data as an Excel Table (`tblHR`) with calculated columns|
|`Summary`|Headline KPIs and the job-satisfaction label lookup|

## Method

1. **Cleaned:** dropped constant columns (`EmployeeCount`, `Over18`, `StandardHours`); checked duplicates, blanks and category spellings; converted to a Table.
2. **Engineered columns:** `AttritionFlag`, `TenureBand`, `AgeBand`, `EstReplacementCost` (12 x monthly income x 0.75), `RiskScore`, `RiskBand`, `JobSatisfactionLabel`.
3. **Analysed with pivot tables:** headcount, leavers and attrition rate per segment, compared against the 16.1% company baseline.
4. **Checked a confounder:** a JobRole x OverTime pivot with headcounts, to test whether overtime was just standing in for job type.
5. **Validated the score:** compared real attrition rates across risk bands.

**Excel skills used:** Tables, PivotTables, calculated columns, nested IF, XLOOKUP, slicers with report connections, custom chart formatting, dashboard layout.

## Limitations

* The IBM dataset is **synthetic**, not data from a real company.
* It is a **single snapshot** with no dates, so trends over time cannot be shown.
* Attrition is not split into **voluntary vs involuntary**.
* Replacement cost is a **flat 75% of annual salary**: an assumption, not observed data. Currency units are as given in the dataset.
* Overtime does not raise attrition in **Healthcare Representatives** (7.4% without vs 5.4% with), and some role-level groups are small (under 30 employees), so those comparisons are indicative only.
* The risk score weights were chosen by judgment and tested on the same data. It **describes patterns** and is not a validated prediction model.
* All findings show association, not causation.

## How to Use

Open `HR-Employee-Attrition.xlsx` in desktop Excel 2021 or Microsoft 365 (XLOOKUP is required). Click the slicers on the `Dashboard` sheet to filter every chart at once.

```
├── excel/
│   └── HR-Employee-Attrition.xlsx
├── images/
│   └── dashboard.png
└── README.md
```

## Data Source

[IBM HR Analytics Employee Attrition \& Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset), Kaggle.

\---

**Sahira Salam** · M.Sc. Computer Engineering, DTU · Copenhagen, Denmark
[LinkedIn](https://linkedin.com/in/sahira-salam)

