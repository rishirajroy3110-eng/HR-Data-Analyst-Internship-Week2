# HR Data Analyst Internship — Week 2: Statistical Analysis & Trend Identification

**Intern:** Rishiraj Roy  
**Dataset:** Cleaned IBM HR Analytics Employee Attrition & Performance (`1,470 rows × 42 columns`)  
**Tools Used:** Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn), Jupyter Notebook, Microsoft Excel, Microsoft Word

## Project Overview
This repository contains the Week 2 deliverables for the HR Data Analyst Internship. Building on the validated dataset from Week 1, this analysis applies descriptive statistics, visual trend profiling, inferential hypothesis testing, and IQR anomaly detection to identify the key drivers of employee attrition and compensation structure.

## Repository Structure
* **`Cleaned Data/`** — Standardized `cleaned_hr_dataset.csv` prepared in Week 1.
* **`Python File/`** — Executed Jupyter Notebook (`HR_Statistical_Analysis_Week2.ipynb`) with statistical rationale, hypothesis tests, and embedded charts.
* **`Visualizations/`** — Four 300-DPI charts (`1_histograms_age_income.png`, `2_boxplots_attrition.png`, `3_scatter_experience_income.png`, `4_correlation_heatmap.png`).
* **`Excel Analysis/`** — Multi-tab statistical workbook (`HR_Statistical_Analysis_Week2.xlsx`) containing descriptive stats, hypothesis test summaries, correlation matrix, segment breakdowns, and outlier profiling.
* **`Report File/`** — Executive statistical report (`Week2_HR_Statistical_Analysis_Report.docx`).

## Key Statistical Findings
* **Overtime Burnout:** Employees working overtime have nearly triple the attrition rate (**30.53%** vs. **10.44%**, $\chi^2 = 87.564, p < 0.0001$).
* **Compensation & Tenure Gap:** Departing employees earn significantly less on average (**$4,787** vs. **$6,833**, Welch's $t = -7.483, p < 0.0001$) and have shorter median tenure (**3.0 yrs** vs. **6.0 yrs**).
* **High-Risk Roles:** **Sales Representatives (39.76%)** and **Laboratory Technicians (23.94%)** experience the highest turnover across the organization.
* **Pay & Performance Alignment:** Monthly income scales strongly with total working years ($r = 0.773, p < 0.0001$), and salary hikes align closely with performance ratings ($\rho = 0.629, p < 0.0001$).
