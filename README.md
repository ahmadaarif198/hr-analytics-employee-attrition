# HR Analytics & Employee Attrition

An interactive Power BI dashboard exploring which employee groups had the highest share of departures in a fictional workforce of 1,470 people. Of those employees, 237 left (16.12%). The clearest contrast was overtime: attrition was 30.53% among employees who worked overtime and 10.44% among those who did not.

![HR analytics dashboard showing workforce KPIs, six attrition comparisons and a summary of the groups with the highest rates](Screenshots/Dashboard-Overview.png)

## Questions explored

- Which departments and job roles had the highest attrition rates?
- How did attrition vary across age groups, monthly income bands and years at the company?
- How large was the difference between employees who worked overtime and those who did not?

## Dataset and tools

I used the fictional [IBM HR Analytics Employee Attrition & Performance dataset on Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset). Each row represents an employee. The report uses `EmployeeNumber` to count distinct employees and `Attrition` to identify who left.

I imported the cleaned data into Power BI Desktop, created DAX measures for workforce KPIs and grouped employees by age, monthly income and tenure. Tenure uses `YearsAtCompany`, which measures time with the company. Numeric sort columns keep the income and tenure bands in order when filters change.

## Workforce overview

| Metric | All employees |
|---|---:|
| Total employees | 1,470 |
| Employees who left | 237 |
| Active employees | 1,233 |
| Attrition rate | 16.12% |
| Average age | 36.92 years |
| Average monthly income | 6,502.93 (dataset units) |
| Average tenure | 7.01 years |

## How attrition is calculated

For each group, the denominator is the number of distinct employees in that same group. For example, the Sales rate answers “What percentage of Sales employees left?” This makes comparisons meaningful across departments of different sizes.

```dax
Total Employees =
DISTINCTCOUNT(HR_Data[EmployeeNumber])
```

```dax
Total Attrition =
CALCULATE(
    [Total Employees],
    KEEPFILTERS(HR_Data[Attrition] = "Yes")
)
```

```dax
Attrition Rate =
DIVIDE([Total Attrition], [Total Employees], 0)
```

The report displays the last measure as a percentage. With all filters cleared, 237 ÷ 1,470 gives 16.12%.

## Key findings

| Comparison | Finding with all filters cleared |
|---|---|
| Overtime | The overtime group had an attrition rate of 30.53%, compared with 10.44% for the group without overtime, a gap of 20.09 percentage points. |
| Department | Sales had the highest rate (20.63%), followed by Human Resources (19.05%) and Research & Development (13.84%). |
| Job role | Sales Representative had the highest attrition rate among the roles shown. |
| Age | Employees aged 18–25 had the highest rate among the five age groups. |
| Monthly income | The band below 3,000 had the highest rate among the five income bands. |
| Tenure | Employees in their first two years with the company had the highest rate among the tenure groups. |

## Explore the dashboard

1. Open the project’s `.pbix` file in Power BI Desktop. Start with all four slicers set to **All** to reproduce the overview above.
2. Choose **Sales** in the **Department** slicer. The overall attrition card should show **20.63%**. Use the job role chart to compare roles within Sales.
3. Use the **Gender**, **Job Role** and **Overtime** slicers to explore other groups. The bottom strip identifies the department, age group and job role with the highest attrition rate for the current selection.
4. Clear the slicers to return to the full workforce.

## Interpretation

The overtime gap raises a follow-up question: does it persist within the same role and tenure band? Comparing those groups and checking their headcounts would help distinguish a broad pattern from one concentrated in a few roles. The data describes associations in a fictional sample. The reported percentages describe this dataset as a whole, with no annual reporting period assumed.

**Author:** Md Aarif · [GitHub profile](https://github.com/ahmadaarif198)
