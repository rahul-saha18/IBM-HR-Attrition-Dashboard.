# IBM-HR-Attrition-Dashboard

An interactive HR analytics dashboard built in Tableau to analyze employee attrition, workforce demographics, job satisfaction, departmental trends, and employee characteristics — helping identify the major patterns associated with employee turnover.

**Stack:** Tableau, IBM HR Analytics Dataset, Data Visualization, HR Analytics

---

## Business Problem

Employee attrition is a major challenge for organizations because high turnover can increase recruitment costs, reduce productivity, and affect workforce stability. HR teams need a clear way to understand where attrition is occurring and which employee characteristics or organizational factors may be associated with it.

This project transforms the IBM HR Analytics dataset into an interactive Tableau dashboard that provides a consolidated view of workforce size, attrition, departmental distribution, job satisfaction, education, age, and gender. Instead of analyzing these metrics individually, the dashboard brings them together to help identify patterns and potential areas of concern.

The goal is to make HR data easier to interpret and provide management with a visual starting point for workforce and retention analysis.

## Dataset

IBM HR Analytics Employee Attrition & Performance dataset — 1,470 employee records with 35 attributes covering employee demographics, job roles, departments, education, job satisfaction, age, gender, income, and attrition status.

The dataset contains both employee-level information and categorical attributes that can be used to analyze workforce composition and identify patterns associated with employee attrition.

## How It Works

1. **Data Preparation.** The IBM HR Analytics dataset was prepared and structured for analysis, ensuring the required employee, department, demographic, satisfaction, and attrition fields were available for visualization.

2. **KPI Analysis.** Key workforce metrics were calculated and displayed at the top of the dashboard, including total employee count, attrition count, attrition rate, active employees, and average employee age.

3. **Department Analysis.** Department headcount and department-level attrition rates were visualized to compare workforce distribution and identify departments with comparatively higher attrition.

4. **Employee Segmentation.** Age groups, gender, education fields, and job roles were analyzed to understand how employee characteristics are distributed across the organization.

5. **Satisfaction Analysis.** A job satisfaction heatmap was created to compare satisfaction ratings across different job roles, making it easier to identify differences in satisfaction levels between employee groups.

6. **Interactive Dashboard.** All visualizations were combined into a single Tableau dashboard, allowing HR-related metrics and patterns to be analyzed from multiple perspectives in one place.

## A Real Insight I Found (and Why It Matters)

The dashboard highlights that employee attrition is not evenly distributed across the organization. Department-level analysis shows differences in attrition rates, with Sales having the highest attrition rate among the three departments displayed.

The age and gender analysis also reveals noticeable differences in attrition rates across age groups. Some younger employee segments show substantially higher attrition rates than older groups, suggesting that employee retention may vary considerably across different stages of an employee's career.

The job satisfaction analysis provides another useful perspective by showing how satisfaction ratings are distributed across job roles. Combining these views makes it possible to move beyond simply asking "how many employees left?" and instead investigate **which employee groups and organizational areas may require greater retention attention.**

## Key Design Decisions

* **KPI-first dashboard structure** — the most important workforce metrics are positioned at the top so users can understand the overall HR situation immediately.
* **Department-level comparison** — department headcount and attrition rate are displayed separately to distinguish workforce size from turnover intensity.
* **Heatmap for job satisfaction** — a heatmap was used to compare satisfaction ratings across multiple job roles without requiring several separate charts.
* **Demographic segmentation** — age, gender, and education visualizations provide additional context for understanding employee attrition patterns.
* **Age + gender analysis** — the final visualization combines age groups and gender to provide a more granular view of attrition-rate differences.
* **Single-dashboard approach** — related HR metrics were consolidated into one dashboard so users can analyze workforce composition and attrition without switching between multiple views.

## Known Limitations

* The dataset contains only 1,470 employee records and represents a specific historical workforce, so the findings should not automatically be generalized to other organizations.
* The analysis identifies patterns and relationships in the available data but does not establish the underlying causes of employee attrition.
* Some employee attributes that could influence retention decisions may not be fully represented in the dataset.
* The dashboard is primarily designed for exploratory HR analysis and does not provide predictive attrition modeling.
* Attrition rates for very small employee segments can be sensitive to individual records, so smaller groups should be interpreted with appropriate context.

## Development Note

Built with Tableau as a data visualization and business intelligence project. The dashboard was developed by recreating and improving an HR attrition dashboard concept using the IBM HR Analytics dataset.

The project focuses on translating raw employee-level data into meaningful HR metrics and visualizations rather than simply creating individual charts. The dashboard structure, KPI selection, chart types, comparisons, and visual organization were designed to make the analysis understandable from both an analytical and business perspective.

AI assistance was used during the development process for dashboard planning, visualization guidance, and troubleshooting. The final dashboard was assembled and completed in Tableau, with the analytical logic and visualization choices reviewed against the underlying dataset.

## Project Structure

```text
ibm-hr-attrition-dashboard/
├── data/
│   └── IBM_HR_Analytics_Employee_Attrition.xlsx
├── dashboard/
│   └── IBM_HR_Attrition_Dashboard.twbx
├── screenshots/
│   └── IBM_HR_Attrition_Dashboard.png
└── README.md
```

## Author

Rahul Saha.
