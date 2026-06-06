# Workforce Planning & HR Analytics Dashboard (Excel)

## Project Overview

This project presents an interactive **Workforce Planning & HR Analytics Dashboard** developed in Microsoft Excel to support data-driven workforce planning and human resource decision-making.

The dashboard analyzes employee demographics, workforce composition, attrition trends, compensation patterns, job satisfaction, tenure distribution, overtime impact, and employee risk profiles. It was built using advanced Excel tools including **Power Query**, **Power Pivot**, **Pivot Tables**, **Pivot Charts**, KPI Cards, and Slicers.

The project demonstrates end-to-end business intelligence workflow from data cleaning and transformation to dashboard development and executive reporting.

---

## Dashboard Preview

![alt text](/images/HR%20Analytics%20Dashboard.png)

---

## Business Problem

Employee retention and workforce planning are critical challenges for organizations. HR leaders require timely insights into workforce composition, employee turnover, compensation structures, and workforce risks to make informed strategic decisions.

This dashboard was developed to answer key business questions such as:

- What is the current workforce size?
- What is the employee attrition rate?
- Which departments and job roles experience the highest turnover?
- How does overtime impact attrition?
- What are the workforce demographics by age and tenure?
- Which employee groups are at the highest attrition risk?
- How is compensation distributed across departments?

---

# Dataset Information

The project uses the IBM HR Analytics Employee Attrition dataset containing:

| Metric | Value |
|----------|----------|
| Total Employees | 1,470 |
| Total Columns | 35+ |
| Dataset Type | Human Resources |
| Target Variable | Attrition |
| Industry | Workforce Analytics |

The dataset contains information related to:

- Employee Demographics
- Job Roles
- Departments
- Compensation
- Performance
- Training
- Promotions
- Job Satisfaction
- Attrition Status

---

# Tools & Technologies Used

### Microsoft Excel

- Power Query
- Power Pivot
- Pivot Tables
- Pivot Charts
- Slicers
- KPI Cards
- Data Modeling
- Dashboard Design

---

# Data Preparation

## Power Query Transformations

Power Query was used to clean, transform, and enrich the dataset before analysis.

### Data Cleaning Activities

- Data type validation
- Column standardization
- Removal of unnecessary fields
- Creation of analytical categories
- Preparation for reporting

### Custom Columns Created

#### Age Group

Categorized employees into:

- Under 30
- 30–39
- 40–49
- 50+

#### Tenure Group

Categorized employees by years at company:

- 0–2 Years
- 3–5 Years
- 6–10 Years
- 10+ Years

#### Salary Band

Created salary categories:

- Low
- Medium
- High

#### Attrition Flag

Converted Attrition values into binary format:

- Yes = 1
- No = 0

#### Career Stage

Grouped employees based on total work experience.

#### Promotion Status

Categorized employees according to years since last promotion.

#### Overtime Category

Classified employees as:

- Overtime Worker
- Regular Hours

#### Travel Category

Grouped employees by business travel frequency.

#### Job Satisfaction Level

Classified satisfaction levels into:

- Low
- Medium
- High

#### Attrition Risk

Created a custom risk segmentation model:

- High Risk
- Medium Risk
- Low Risk

---

# Data Modeling

## Power Pivot

Power Pivot was used to create reusable analytical measures for reporting and dashboard development.

### Measures Created

#### Total Employees

Count of Employee Number

#### Attrition Count

Sum of Attrition Flag

#### Average Salary

Average of Monthly Income

These measures served as the foundation for Pivot Tables, Pivot Charts, and KPI Cards.

---

# KPI Metrics

The dashboard tracks the following key workforce metrics:

| KPI | Description |
|---------|---------|
| Total Employees | Workforce Size |
| Employees Left | Total Attrition Count |
| Attrition Rate | Employee Turnover Percentage |
| Average Salary | Average Monthly Income |
| Average Tenure | Average Years at Company |
| High-Risk Employees | Employees Identified as High Attrition Risk |

---

# Dashboard Components

## Workforce Composition

- Employees by Department
- Gender Distribution
- Employees by Job Role

## Attrition Analysis

- Attrition by Department
- Attrition by Job Role
- Attrition by Age Group
- Attrition by Tenure Group

## Compensation Analysis

- Average Salary by Department
- Salary Band Distribution

## Workforce Risk Analysis

- Overtime vs Attrition
- Job Satisfaction vs Attrition
- Attrition Risk Profile

---

# Interactive Features

The dashboard includes interactive slicers allowing users to dynamically filter analysis by:

- Department
- Age Group
- Tenure Group
- Salary Band
- Gender
- Job Role
- Attrition Risk
- Education Field
- Marital Status

All charts and KPI cards update automatically based on slicer selections.

---

# Repository Structure

```text
Workforce-Planning-HR-Analytics-Dashboard/
│
├── README.md
│
├── Excel File/
│   └── Workforce Planning & HR Analytics Dashboard.xlsx
│
├── Images/
   ├── HR Analytics Dashboard.png
   ├── Raw HR Data.png
   ├── Cleaned HR Data.png
   ├── HR KPI's.png
   └── HR Pivot tables.png
```

---

# Screenshots

## Dashboard Sheet

![alt text](/images/HR%20Analytics%20Dashboard.png)

---

## Raw Data Sheet

![alt text](/images/Raw%20HR%20Data.png)

---

## Cleaned Data Sheet

![alt text](/images/Cleaned%20HR%20Data.png)

---

## KPI Sheet

![alt text](/images/HR%20KPI's.png)

---

## Pivot Tables Sheet

![alt text](/images/HR%20Pivot%20tables.png)

---



# Key Insights

Some notable findings from the analysis include:

- Employee attrition rate is approximately 16%.
- Research & Development represents the largest workforce segment.
- Overtime employees experience significantly higher attrition.
- Employees with lower job satisfaction demonstrate increased turnover risk.
- Employees with shorter tenure account for a large proportion of attrition cases.
- Salary distribution varies across departments and workforce segments.

---

# Skills Demonstrated

- Data Cleaning
- Data Transformation
- Power Query
- Power Pivot
- Data Modeling
- HR Analytics
- Workforce Planning
- KPI Development
- Dashboard Design
- Data Visualization
- Business Intelligence
- Analytical Storytelling

---

# Author

**Ibrahim Mahmud Kambari**

Aspiring Data Analyst | Excel | Power BI | SQL | Python

LinkedIn: *https://www.linkedin.com/in/ibrahimkambari/*