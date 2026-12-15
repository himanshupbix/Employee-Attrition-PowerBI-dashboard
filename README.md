# Employee Attrition Power BI Dashboard

An interactive Power BI dashboard that shows who leaves a company and why, using the IBM HR Employee Attrition dataset (1,470 employees).

![Dashboard overview](dashboard-overview.png)

## Business question
Which employees are most likely to leave, and where should HR focus retention efforts?

## Key metrics
| Metric | Value |
|---|---|
| Total employees | 1,470 |
| Employees who left | 237 |
| Attrition rate | 16% |
| Average age | 37 |
| Average years at company | 7.0 |

## Key insights
- **Low pay:** about 69% of leavers (163 of 237) earn up to 5K.
- **Early exits:** attrition peaks at year 1 of tenure (50 leavers) and falls steadily after that.
- **Age:** the 26-35 group has the most leavers (116, about 49%).
- **Roles:** Laboratory Technicians (62), Sales Executives (57) and Research Scientists (47) have the highest attrition.
- **Gender:** 124 male and 67 female leavers.
- **Education:** Life Sciences (38%) and Medical (27%) backgrounds make up most leavers.
- **Department filter:** Human Resources shows a higher attrition rate (19%, 12 of 63) than the company average.

![HR department filter](dashboard-hr-filter.png)

## Features
- Department slicers (Human Resources, Research & Development, Sales)
- KPI cards, job-role matrix, and breakdowns by age, education, salary band, tenure, job role and gender
- DAX measures for attrition count and attrition rate

## Tools
Power BI Desktop, DAX, Excel/CSV

## Files
- `Attrition insights Dashboard.pbix`: Power BI file
- `dashboard-overview.png`, `dashboard-hr-filter.png`: screenshots

## Dataset
IBM HR Analytics Employee Attrition & Performance (public dataset).

## Author
Himanshu Singh | Data Analyst | https://www.linkedin.com/in/himanshupbix/
