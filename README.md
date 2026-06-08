# excel-data-analysis-project
Final project: data cleaning, EDA, and visualization of an Excel dataset using Python.
# 👥 Employee Attrition & HR Analytics

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-IBM%20HR%20Analytics-0052CC?style=flat)
![Records](https://img.shields.io/badge/Records-1%2C470%20Employees-brightgreen?style=flat)
![Features](https://img.shields.io/badge/Features-35%20Columns-orange?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)

---

## 📌 Project Overview

This project performs an in-depth **HR Analytics and Employee Attrition Analysis** using the IBM HR Analytics dataset. The goal is to understand why employees leave the organization — and what factors (such as income, job satisfaction, distance from home, or overtime) most strongly predict attrition.

The workbook includes raw data ingestion, data cleaning, feature engineering, pivot table summaries, and visual charts — all built entirely within Microsoft Excel, making it accessible to non-coders and HR professionals alike.

---

## 🎯 Objectives

- Identify key drivers of employee attrition across departments, roles, and demographics
- Segment employees by income tier and commute distance to find at-risk groups
- Summarize departmental attrition rates using pivot tables
- Create a binary attrition flag to enable quantitative analysis
- Provide actionable HR insights through structured data exploration

---

## 📁 Dataset Description

| Property | Details |
|---|---|
| **Source** | IBM HR Analytics Employee Attrition & Performance |
| **Total Records** | 1,470 employees |
| **Original Features** | 35 columns |
| **Engineered Features** | 3 additional columns (after cleaning) |
| **Target Variable** | `Attrition` (Yes / No) |
| **Attrition Rate** | ~16.1% (237 out of 1,470 employees) |

---

## 🗂️ File Descriptions

| Sheet Name | Description |
|---|---|
| **Raw Data** | Original, unmodified IBM HR dataset with 1,470 rows and 35 columns |
| **Clean Date** | Cleaned version of the raw data with 3 engineered feature columns added |
| **Pivot Table** | Departmental attrition summary — count and sum of attrition broken down by department and attrition status |
| **Pivot Charts** | Visual charts generated from the pivot table data for presentation and storytelling |

---

## 🧩 Column / Feature Explanation

### Demographics

| Column | Type | Description |
|---|---|---|
| `Age` | Numeric | Employee age (range: 18–60) |
| `Gender` | Categorical | Male / Female |
| `MaritalStatus` | Categorical | Single, Married, or Divorced |
| `Education` | Ordinal (1–5) | 1 = Below College, 2 = College, 3 = Bachelor, 4 = Master, 5 = Doctor |
| `EducationField` | Categorical | Field of study (e.g., Life Sciences, Medical, Marketing) |
| `Over18` | Categorical | Whether the employee is over 18 (always "Y" in this dataset) |

### Job Information

| Column | Type | Description |
|---|---|---|
| `Department` | Categorical | HR, Research & Development, or Sales |
| `JobRole` | Categorical | One of 9 roles (e.g., Sales Executive, Research Scientist, Manager) |
| `JobLevel` | Ordinal (1–5) | Seniority level within the organization |
| `JobInvolvement` | Ordinal (1–4) | 1 = Low, 4 = Very High |
| `JobSatisfaction` | Ordinal (1–4) | 1 = Low, 4 = Very High |
| `BusinessTravel` | Categorical | Non-Travel, Travel_Rarely, or Travel_Frequently |
| `OverTime` | Categorical | Whether the employee works overtime (Yes / No) |

### Compensation

| Column | Type | Description |
|---|---|---|
| `MonthlyIncome` | Numeric | Monthly salary in USD (range: $1,009–$19,999) |
| `MonthlyRate` | Numeric | Monthly rate (a separate compensation metric) |
| `DailyRate` | Numeric | Daily compensation rate |
| `HourlyRate` | Numeric | Hourly compensation rate |
| `PercentSalaryHike` | Numeric | Percentage salary increase in the last review (11%–25%) |
| `StockOptionLevel` | Ordinal (0–3) | Level of stock options granted |

### Satisfaction & Performance

| Column | Type | Description |
|---|---|---|
| `EnvironmentSatisfaction` | Ordinal (1–4) | Satisfaction with the work environment |
| `RelationshipSatisfaction` | Ordinal (1–4) | Satisfaction with workplace relationships |
| `WorkLifeBalance` | Ordinal (1–4) | 1 = Bad, 4 = Best |
| `PerformanceRating` | Ordinal (1–4) | 1 = Low, 4 = Outstanding |

### Tenure & Experience

| Column | Type | Description |
|---|---|---|
| `TotalWorkingYears` | Numeric | Total years in the workforce |
| `YearsAtCompany` | Numeric | Years at current company |
| `YearsInCurrentRole` | Numeric | Years in current role |
| `YearsSinceLastPromotion` | Numeric | Years since the last promotion |
| `YearsWithCurrManager` | Numeric | Years working under the current manager |
| `NumCompaniesWorked` | Numeric | Number of previous employers |
| `TrainingTimesLastYear` | Numeric | Number of training sessions attended last year |

### Other

| Column | Type | Description |
|---|---|---|
| `DistanceFromHome` | Numeric | Distance from home to office (in miles, range: 1–29) |
| `EmployeeNumber` | Numeric | Unique employee identifier |
| `EmployeeCount` | Numeric | Always 1 (used for aggregation) |
| `StandardHours` | Numeric | Always 80 (constant in this dataset) |

### 🔧 Engineered Features (in "Clean Date" sheet)

| Column | Description |
|---|---|
| `Income Tier` | Categorizes `MonthlyIncome` into: Low (<$5K), Medium ($5K–$10K), High (>$10K) |
| `Distance Segment` | Categorizes `DistanceFromHome` into: Near (0–5 mi), Moderate (6–15 mi), Far (16+ mi) |
| `Attrition Binary Flag` | Converts `Attrition` to numeric: 1 = Yes (left), 0 = No (stayed) |

---

## 💻 Technologies Used

| Technology | Purpose |
|---|---|
| **Microsoft Excel** | Data storage, cleaning, analysis, pivot tables, and charting |
| **Excel Pivot Tables** | Departmental attrition aggregation and cross-tabulation |
| **Excel Charts** | Visual representation of attrition trends |
| **Conditional Formatting** | Highlighting key patterns in the data |

---

## ⚙️ Installation Instructions

No programming environment is required. This project runs entirely in Microsoft Excel.

1. **Download** the file `Adeen_final_project.xlsx`
2. **Open** it with Microsoft Excel (2016 or later recommended)
3. Navigate between the sheets using the tabs at the bottom:
   - `Raw Data` → `Clean Date` → `Pivot Table` → `Pivot Charts`

> 💡 **Tip:** If pivot tables appear blank or charts are missing, right-click any pivot table and select **Refresh** to reload the data connections.

---

## 📖 Usage Guide

### Exploring Raw Data
- Open the **Raw Data** sheet to view the original 1,470 employee records
- Use Excel's built-in **Filter** (Ctrl + Shift + L) to explore specific departments, roles, or attrition status

### Reviewing Cleaned Data
- Open the **Clean Date** sheet to see the processed version with three additional engineered columns
- The `Attrition Binary Flag` column (0/1) enables numeric aggregation

### Analyzing with Pivot Tables
- The **Pivot Table** sheet breaks down attrition by department
- You can modify slicer filters to drill into specific employee segments

### Viewing Charts
- Navigate to **Pivot Charts** for visual summaries
- Charts auto-update when underlying pivot data is refreshed

---

## 🧹 Data Preprocessing Steps

The following preprocessing steps were applied in the **Clean Date** sheet:

1. **Data Validation** — Verified no missing values across all 35 columns
2. **Constant Column Identification** — Identified `EmployeeCount` (always 1), `StandardHours` (always 80), and `Over18` (always "Y") as non-informative constants
3. **Income Tier Engineering** — Created `Income Tier` by binning `MonthlyIncome`:
   - Low: < $5,000
   - Medium: $5,000 – $10,000
   - High: > $10,000
4. **Distance Segmentation** — Created `Distance Segment` by binning `DistanceFromHome`:
   - Near: 0–5 miles
   - Moderate: 6–15 miles
   - Far: 16+ miles
5. **Binary Target Encoding** — Converted `Attrition` (Yes/No) to `Attrition Binary Flag` (1/0) for quantitative analysis

---

## 📊 Example Outputs / Results

### Overall Attrition Summary

| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Employees Who Left | 237 |
| Employees Who Stayed | 1,233 |
| Attrition Rate | **16.1%** |

### Departmental Attrition Breakdown

| Department | Total Employees | Employees Who Left | Attrition Rate |
|---|---|---|---|
| Human Resources | 63 | 12 | 19.0% |
| Research & Development | 961 | 133 | 13.8% |
| Sales | 446 | 92 | 20.6% |

### Key Observations

- **Sales** has the highest attrition rate at ~20.6%, potentially driven by high travel frequency and overtime demands
- **~84%** of employees who left were working overtime, suggesting a strong link between overwork and attrition
- Employees in the **Low income tier** (<$5K/month) account for the majority of attrition cases
- Single employees and those with fewer years at the company show higher attrition rates

---

## 📂 Folder Structure

```
Adeen_final_project.xlsx
│
├── Sheet: Raw Data
│   └── 1,470 rows × 35 columns (original IBM HR dataset)
│
├── Sheet: Clean Date
│   └── 1,470 rows × 38 columns (with engineered features)
│
├── Sheet: Pivot Table
│   └── Departmental attrition cross-tabulation
│
└── Sheet: Pivot Charts
    └── Visual charts derived from pivot table
```

---

## 🚀 Future Improvements

- [ ] **Machine Learning Model** — Build a logistic regression or random forest classifier in Python to predict attrition probability for each employee
- [ ] **Power BI / Tableau Dashboard** — Migrate the Excel charts to an interactive BI dashboard for real-time filtering
- [ ] **Statistical Testing** — Apply chi-square tests and correlation analysis to validate which features are statistically significant predictors of attrition
- [ ] **Cohort Analysis** — Segment employees by hire year to identify if attrition trends are worsening over time
- [ ] **Survival Analysis** — Model how long employees typically stay before leaving using techniques like Kaplan-Meier estimation
- [ ] **Recommendation Engine** — Build an HR recommendation system to flag at-risk employees before they resign

---

## 👤 Author Information

**Omer Adeen**

> 📧 Feel free to reach out for questions, suggestions, or collaboration opportunities.

---

*This project was developed as a final project submission for an HR Analytics or Data Analysis course.*
