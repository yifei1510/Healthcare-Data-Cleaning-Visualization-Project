# Healthcare-Data-Cleaning-Visualization-Project
This project focuses on cleaning, transforming, and analyzing a healthcare dataset containing patient demographics, medical conditions, billing information, admission details, and clinical outcomes. 
📘 Healthcare Data Cleaning & Visualization Project
📌 Overview

This project focuses on cleaning, transforming, and analyzing a healthcare dataset containing patient demographics, medical conditions, billing information, admission details, and clinical outcomes. The project demonstrates a full end-to-end data analysis workflow using Microsoft Excel, including data wrangling, derived metrics, pivot-based exploration, and visual storytelling through charts.

The dataset used for the project was provided manually and reconstructed into a clean tabular format.

🧹 Data Cleaning

Data cleaning involved identifying and resolving inconsistencies across multiple fields:

Text Cleanup

Standardized inconsistent capitalization using
=PROPER(), =TRIM(), =SUBSTITUTE()

Removed trailing punctuation in hospital names

Normalized categorical labels such as Gender, Medical Condition, Admission Type

Numeric Cleanup

Rounded billing amounts to two decimals
=ROUND()

Ensured integer-like fields (Age, Room Number) were consistent

Date Normalization

Converted dd/mm/yyyy formats to ISO (YYYY-MM-DD)

Ensured valid date arithmetic using
=DATEVALUE(), =TEXT()

🧮 Derived Columns

To enhance analytical depth, new metrics were generated:

Length of Stay (LOS)
=DATEDIF([Admission Date], [Discharge Date], "D")

Age Group Classification
=IFS(
   [Age] < 36, "Young Adult",
   [Age] < 56, "Adult",
   [Age] < 71, "Older Adult",
   TRUE, "Elderly"
)

Billing Category
=IFS(
   [Billing] < 15000, "Low",
   [Billing] < 30000, "Medium",
   TRUE, "High"
)

📊 Data Analysis

Excel summary functions were used to understand dataset patterns:

Count of medical conditions
=COUNTIF(), =COUNTIFS()

Age and billing statistics
=AVERAGE(), =MEDIAN(), =MIN(), =MAX()

Category-level insights using PivotTables

📈 Visualizations

The project includes several visual analyses built in Excel:

Age Distribution Histogram

Billing Amount Histogram & Boxplot

Medical Condition Frequency Bar Chart

Admission Type Breakdown

Test Result Donut Chart

Length of Stay Column Chart

Age Group & Billing Category Bar Charts

Charts were generated using:

PivotTables

PivotCharts

Histogram tool from the Data Analysis ToolPak

Standard Insert → Chart options

📁 Project Structure
Project/
│
├── data/
│   └── healthcare_dataset_cleaned.xlsx   # Cleaned dataset with formulas
│
├── visuals/
│   ├── age_distribution.png
│   ├── billing_boxplot.png
│   ├── condition_frequency.png
│   └── ...
│
└── README.md   # Project documentation

🎯 Key Skills Demonstrated

Data cleaning and normalization

Excel formula design and logical functions

Feature engineering

Exploratory data analysis (EDA)

PivotTables & PivotCharts

Healthcare analytics understanding

Presentation of insights through visualization
