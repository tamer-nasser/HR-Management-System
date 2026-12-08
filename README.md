# HR Salary Analysis Dashboard | Power BI

An interactive Power BI dashboard that analyzes employee salaries, proposed salary changes, and potential savings across departments.

![Dashboard](HR_Dashboard.png)

## Dataset
- Excel file with 100 employees across 9 departments and 26 columns
- Columns cover department, position, employment type, current and proposed salary, savings, performance, attendance, and risk level
- Employment types: 63 full-time, 22 part-time, 15 contract

## Tools
- Microsoft Excel (data preparation)
- Power BI Desktop (power query, visuals, slicers)

## What I Built
- Cleaned the data in Power Query: removed 15 summary rows that were stored inside the data table, and fixed column data types
- KPI cards: Employees (100), Current Payroll (6.32M), Proposed Payroll (3.62M), Total Savings (2.70M)
- Total Savings by Department (bar chart)
- Employees by Recommendation (donut chart: Keep, Reduce, Review)
- Employees by Risk Level (bar chart)
- Department slicer, and a donut chart that also works as a filter, so the whole dashboard updates interactively

## Key Observations
- Proposed payroll is 3.62M compared to a current payroll of 6.32M, a difference of 2.70M (about 42.7% of the current payroll).
- Support has the highest savings (500K), followed by IT (395K) and Sales (288K).
- Recommendations: 38 employees are marked Review, 33 Reduce, and 29 Keep.
- Risk levels: 56 employees are Low risk, 30 are High, and 14 are Medium.

## Files
- `HR_Dashboard.pbix` - Power BI report
- `HR_Salary_Analysis.xlsx` - data (Employees sheet) and a Summary sheet with formulas
- `HR_Dashboard.png` - dashboard screenshot

## Note
This is a personal practice project built for learning, not work done for a real company. The salary figures and recommendations are part of a sample dataset.
