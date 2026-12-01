# Hospital Healthcare Data Analysis

## Project Overview

This project explores a hospital healthcare dataset using Python and Power BI. It focuses on patient demographics, medical conditions, hospital admissions, billing, length of stay, medication records, and test results.

The analysis was completed in the Jupyter Notebook `Hospital_Healthcare_Data_Analysis.ipynb`. The project also includes Power BI dashboards that present the results through interactive-style KPI cards, charts, and tables.

## Project Objectives

- Inspect the dataset structure and assess data quality.
- Clean text fields, parse admission and discharge dates, and remove exact duplicate rows.
- Create derived fields such as age group, stay duration, and admission month.
- Analyze patient demographics and medical-condition patterns.
- Explore admission types, monthly admissions, and hospital record counts.
- Summarize billing amounts, medication labels, and hospital stay duration.
- Examine correlations between age, billing amount, and length of stay.
- Communicate key results through visualizations and Power BI dashboards.

## Dataset

The notebook loads a CSV file named `healthcare_Analysis.csv`.

- Original size: **55,500 rows and 15 columns**
- Exact duplicate rows identified: **534**
- Records after duplicate removal: **54,966**
- Missing values: **0 reported across the 15 columns in the initial quality check**

The columns cover patient name, age, gender, blood type, medical condition, admission and discharge dates, doctor, hospital, insurance provider, billing amount, room number, admission type, medication, and test results.

> The dataset contains patient-related fields. Do not publish identifiable or sensitive patient data to a public repository. Add the CSV to `.gitignore` unless you have verified that you are permitted to share it and that it has been appropriately de-identified.

## Tools and Technologies

- **Python** – data analysis and preparation
- **Jupyter Notebook** – analysis workflow
- **Pandas** – data manipulation and tabular summaries
- **NumPy** – numerical operations
- **Matplotlib** – data visualization
- **Seaborn** – statistical visualization
- **Power BI** – dashboarding and visual reporting

## Analysis Workflow

1. **Load and inspect data:** Read the CSV and review its dimensions, columns, data types, and descriptive information.
2. **Assess data quality:** Check missing values, unique values, and exact duplicate rows.
3. **Clean and prepare:** Work on a separate analysis copy, standardize text spacing, parse date columns, and remove exact duplicate rows.
4. **Engineer features:** Derive age groups, length of stay in days, and admission month.
5. **Analyze and visualize:** Explore demographics, medical conditions, test results, admissions, hospitals, billing, medication labels, and stay duration.
6. **Explore relationships and outliers:** Calculate numerical correlations and use the IQR rule to flag potential billing outliers.
7. **Build dashboards:** Present operational, demographic, medical, and treatment-related summaries in Power BI.

## Key Findings

The figures below are taken from the notebook's analysis after exact duplicate removal.

| Metric | Result |
|---|---:|
| Patient records | 54,966 |
| Unique hospital names | 39,876 |
| Average patient age | 51.54 years |
| Average billing amount | 25,544.31 |
| Median billing amount | 25,542.75 |
| Total recorded billing | 1,404,068,339.23 |
| Average length of stay | 15.50 days |

### Patient demographics

- The age group **66+** has the largest number of records: **16,096**.
- The **19–35** age group has **13,519** records.
- Gender counts are nearly balanced: **27,496 male** and **27,470 female** records.

### Medical profile

- **Arthritis** is the most frequent medical condition, with **9,218** records.
- The other condition counts are also close: Diabetes (9,216), Hypertension (9,151), Obesity (9,146), Cancer (9,140), and Asthma (9,095).
- Test-result counts are Abnormal (**18,437**), Normal (**18,331**), and Inconclusive (**18,198**).

### Admissions and hospitals

- Elective admissions are the most frequent (**18,473**), followed by Urgent (**18,391**) and Emergency (**18,102**).
- The top hospital by record count is **LLC Smith** with **44** records, followed by **Ltd Smith** with **39**.
- Admission records in the notebook span monthly periods from **May 2019 through May 2024**.

### Billing, medication, and length of stay

- Obesity has the highest average billing amount among the listed medical conditions (**25,804.36**).
- Elective admissions have the highest average billing amount among admission types (**25,612.14**).
- Lipitor is the most frequent medication label (**11,038** records).
- Asthma has the highest average stay among the listed conditions (**15.68 days**); the overall average stay is **15.50 days**.
- The IQR check flagged **0 potential billing outliers**. However, the observed minimum billing amount is negative (**-2,008.49**), so those values should still be reviewed as a data-quality question rather than assumed to be valid.

### Correlation analysis

The notebook reports correlations close to zero between the selected numerical variables:

| Variable pair | Correlation |
|---|---:|
| Age and Billing Amount | -0.003427 |
| Age and Stay Days | 0.007890 |
| Billing Amount and Stay Days | -0.004891 |

These values indicate little to no linear association in this dataset for these pairs. Correlation does not establish causation.

## Dashboards

The project visuals include three Power BI dashboard views:

1. **Hospital Healthcare Overview Dashboard** – headline KPIs, gender split, monthly admission trends, medical-condition counts, and admission-type distribution.
2. **Patient Demographics & Medical Insights** – age distribution, medical conditions by age group, gender-wise test results, and condition breakdowns.
3. **Hospital Operation & Treatment Analysis** – top hospitals, medication distribution, monthly admission trends, average stay by condition, and admission type versus test results.

Additional notebook charts include billing and medication distributions and a correlation heatmap.

## Repository Structure

A suggested repository layout is:

```text
Hospital-Healthcare-Data-Analysis/
│
├── Dashboard/
│   ├── Dashboard_Overview.pbix
│   ├── Hospital Operation & Treatment Analysis.pbix
│   └── Patient Demographics & Medical Insights.pbix
│
├── Data/
│   └── healthcare_dataset.csv
│
├── Notebook/
│   └── Hospital_Healthcare_Data_Analysis.ipynb
│
├── Screenshots/
│   ├── Dashboard_1.png
│   ├── Dashboard_2.png
│   ├── Dashboard_3.png
│   ├── Record_1.png
│   └── Record_2.png
│
├── README.md
├── requirements.txt
└── .gitignore
└── .gitignore
```


## Notes and Limitations

- The notebook removes exact duplicate rows from an analysis copy; the original DataFrame is retained.
- The initial quality check reports no missing values. Date parsing and derived stay-duration checks should still be reviewed if the source data changes.
- A duplicate hospital-name count is not necessarily the same as a count of distinct real-world hospital organizations.
- Medication counts describe labels in the dataset; they do not measure medication effectiveness or appropriateness.
- The analysis is descriptive. It does not establish clinical conclusions, causal relationships, or hospital performance quality.
- Billing values are reported in the dataset's units; the notebook does not establish a currency.

## Author

## Author
Kratika Bathav

## Project
Hospital Healthcare Data Analysis

## Tools & Technologies
Python | Jupyter Notebook | Power BI | Pandas
