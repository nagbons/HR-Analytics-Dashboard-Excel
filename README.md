# HR Analytics Dashboard in Excel | End-to-End Data Analysis Project

## Project Overview

This project demonstrates an end-to-end Human Resources (HR) analytics solution developed entirely in **Microsoft Excel** using **Power Query**, **PivotTables**, **PivotCharts**, and an **interactive dashboard**.

The objective was to transform a raw HR dataset with multiple data quality issues into a clean, automated reporting solution that enables HR leaders to make informed, data-driven workforce decisions.

The solution is fully automated—users can replace the raw dataset and click **Refresh All**, and all data transformations, calculations, PivotTables, charts, KPIs, and dashboard visuals update automatically.

---

## Business Problem

The HR Director required an automated reporting solution capable of answering critical workforce questions using employee data from **2006–2019**.

The dataset contained multiple data quality issues, including:

- Incorrect Age calculations
- Incorrect Tenure calculations
- Missing Manager IDs
- Duplicate records
- Inconsistent text capitalization
- Employment status mismatches
- Active employees with termination reasons
- One corrupted employee record

These issues had to be resolved before meaningful business analysis could be performed.

---

# Project Objectives

- Clean and transform HR data using Power Query.
- Correct all identified data quality issues.
- Automate the entire ETL process.
- Build a professional interactive Excel dashboard.
- Develop executive KPIs.
- Answer key HR business questions.
- Generate actionable business insights and recommendations.

---

# Dataset Information

| Attribute | Value |
|-----------|-------|
| Industry | Human Resources |
| Total Employees | 311 |
| Final Clean Dataset | 310 Employees |
| Total Columns | 39 |
| Period Covered | 2006–2019 |
| Tool | Microsoft Excel |

---

# Tools & Technologies

- Microsoft Excel
- Power Query
- PivotTables
- PivotCharts
- Excel Formulas
- Data Cleaning
- Dashboard Design
- HR Analytics

---

# Data Cleaning Process

The dataset was transformed using **Power Query** through the following steps:

- Imported HR dataset into Power Query.
- Removed duplicate records.
- Deleted the corrupted employee record.
- Recalculated employee **Age** using the termination date or **31-Dec-2019** for active employees.
- Recalculated employee **Tenure** using the same business rule.
- Filled missing **Manager IDs** using Manager Name lookups.
- Standardized text formatting.
- Corrected Employment Status inconsistencies.
- Cleared Term Reason for active employees.
- Created **Age Group** categories:
  - Under 30
  - 30–44
  - 45–59
  - 60+
- Created **Term_Year**.
- Created **Exceeds** indicator column.
- Corrected all data types.
- Loaded the cleaned dataset into Excel for reporting.

---

# Dashboard KPIs

The dashboard includes the following executive KPIs:

- 👥 Total Employees
- ✅ Active Employees
- ❌ Terminated Employees
- 📉 Turnover Rate
- 🎂 Average Age
- 📅 Average Tenure
- 💰 Average Salary
- ⭐ Average Engagement Score

---

# Dashboard Features

The interactive dashboard includes:

- 8 KPI Cards
- 6 PivotTables
- 6 PivotCharts
- 3 Interactive Slicers
- Automatic Refresh using Power Query
- Dynamic Executive Dashboard

---

# Business Questions Answered

The dashboard answers the following HR business questions:

1. What is the overall turnover rate?
2. Which department has the highest and lowest turnover?
3. Which year had the highest employee terminations?
4. What is the average tenure of employees who leave?
5. Which recruitment source produces the most hires and highest-performing employees?
6. Is there a gender pay gap?
7. Which age group has the highest turnover?
8. Do high-performing employees remain with the organization longer?

---

# Key Insights

- Overall employee turnover rate is **33.23%**.
- The **Production** department experienced the highest turnover.
- Employee terminations peaked during **2015–2016**.
- Employees rated **Exceeds Expectations** had the longest average tenure.
- **Indeed** and **LinkedIn** generated the highest number of hires.
- Employees **under 30** recorded the highest turnover rate.
- **Software Engineering** achieved the highest employee engagement.
- **Executive Office** recorded the highest employee satisfaction.

---

# Business Recommendations

- Implement targeted retention strategies for the Production department.
- Strengthen onboarding and mentoring programs for younger employees.
- Conduct periodic gender pay equity reviews.
- Increase investment in high-performing recruitment channels.
- Recognize and retain top-performing employees.
- Expand employee engagement initiatives across departments.
- Continue monitoring workforce KPIs through automated HR reporting.

---

# Dashboard Preview

## Executive HR Analytics Dashboard

![HR Dashboard](Dashboard.png)

---


# Project Outcome

This project demonstrates how **Microsoft Excel** and **Power Query** can be used to build a fully automated HR analytics reporting solution that supports strategic workforce planning.

The dashboard enables HR leaders to monitor:

- Employee turnover
- Workforce demographics
- Recruitment effectiveness
- Salary trends
- Employee engagement
- Employee satisfaction
- Performance outcomes
- Workforce tenure

By automating the reporting process, HR teams can quickly refresh data, monitor trends, and make informed decisions with minimal manual effort.

---

# Author

**Egbeobauwaye Nagbons**

**Data Analyst | Data Scientist | Machine Learning Engineer**

- **GitHub:** https://github.com/Nagbons
- **LinkedIn:** https://www.linkedin.com/in/nagbonsegbeobauwaye

---

## License

This project is licensed under the **MIT License**.