

<h1 align="center">🚗 DVM-CAR | Automotive Sales & Performance Dashboard</h1>

<p align="center">
  <b>Transforming $2.8B of automotive sales data into actionable business insights</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
</p>

<p align="center">
  <a href="https://app.powerbi.com/links/96PIGG67ZJ?ctid=f98fcc71-e6ee-4e94-8ec2-8a6fe3272fb6&pbi_source=linkShare"><b>🔗 View Live Dashboard</b></a> •
  <a href="https://github.com/HarshGarg5010/DVM--Cars-Dashboard/tree/71809e2b35dcc2b6831376c25a46f17a54779ea0/Screenshots">Screenshots</a>
</p>

---

## 📌 Project Overview

**DVM-CAR** is an interactive Power BI dashboard that analyzes **$2.8 billion in automotive sales across 192 car models over 20 years**. It uses interactive visualizations, dynamic filters, and DAX-powered KPIs to support strategic decision-making and business performance monitoring.

The project focuses on transforming raw automotive sales data into meaningful insights by analyzing sales performance, brands, models, regions, and yearly trends.

## 📊 Project at a Glance

| Metric | Details |
|---|---|
| Total Sales Analyzed | $2.8 Billion |
| Car Models | 192 |
| Analysis Period | 20 Years |
| Dashboard Pages | 4 |
| Visualization Tool | Power BI |
| Data Processing | Power Query |
| Calculations | DAX |
| Data Preparation | Microsoft Excel |

---

## 🎯 Project Objectives

- Analyze overall automotive sales performance.
- Evaluate brand-wise and model-wise sales contribution.
- Identify regional sales patterns and performance.
- Track yearly sales trends over two decades.
- Develop dynamic KPIs for business performance monitoring.
- Enable interactive analysis through business filters.
- Transform raw data into meaningful and actionable business insights.

---

## 🛠️ Project Development Workflow

The project followed an end-to-end data analytics workflow, beginning with raw dataset collection and ending with an interactive dashboard published online.

### 1. Data Collection

- Downloaded the automotive sales dataset from [Deep Visual Marketing](https://deepvisualmarketing.github.io/).
- Explored the available files, tables, and columns to understand the structure of the dataset.
- Identified datasets relevant to automotive sales analysis.
- Selected the required files and data fields for further analysis.

### 2. Data Cleaning & Preprocessing — Microsoft Excel

Performed initial data cleaning and preprocessing using Microsoft Excel.

- Removed duplicate records to maintain data consistency.
- Identified and handled missing values.
- Removed irrelevant columns and unnecessary data that were not required for the analysis.
- Reduced the dataset size by eliminating unused data from the original large dataset.
- Reviewed the data to ensure consistency and usability across the selected files.
- Obtained additional customer-name data using AI-generated synthetic names to replace alphanumeric customer codes, making customer-related analysis more readable.

### 3. Data Import into Power BI

- Imported the cleaned datasets into Microsoft Power BI.
- Verified column names and data types.
- Ensured the datasets were structured properly for analysis.
- Performed additional transformations wherever required.

### 4. Data Modeling & Relationship Creation

- Identified common columns and key fields across the datasets.
- Created relationships between tables in Power BI.
- Structured the data model to support cross-table analysis.
- Ensured relationships supported filtering and interaction between different dashboard visuals.

### 5. DAX Measures & KPI Development

- Created DAX measures for calculating key business metrics.
- Developed dynamic KPIs to monitor overall sales performance.
- Implemented calculations for revenue, profitability, vehicle sales, buyers, and average selling price.
- Used DAX measures to enable dynamic analysis across different brands, models, regions, and years.

### 6. Dashboard Development

Developed a four-page interactive dashboard using Microsoft Power BI.

- Designed KPI cards for high-level business performance monitoring.
- Selected appropriate visualizations to represent sales data.
- Implemented interactive filters and slicers.
- Organized visuals into analytical pages for easier navigation.
- Used a consistent design approach to improve readability and user experience.

### 7. Data Analysis & Business Insights

- Analyzed sales performance across brands, models, and regions.
- Evaluated yearly sales patterns across the 20-year period.
- Identified top-performing brands, models, and regions.
- Examined business performance using KPIs and comparative visualizations.

### 8. Publishing & GitHub Deployment

- Published the dashboard through Power BI Service.
- Generated a shareable link to access the interactive dashboard.
- Uploaded the Power BI project file and supporting project resources to GitHub.
- Added dashboard screenshots for users to preview the report.
- Documented the project workflow, objectives, tools, and analytical features in the README.

---

## 📈 Dashboard Pages

### 1. Executive Sales Overview

Provides a high-level overview of automotive business performance through KPI cards, sales metrics, interactive filters, and summary visualizations.

### 2. Brand & Model Performance

Analyzes brand-wise and model-wise sales performance, allowing comparison of brands and individual car models across the dataset of 192 models.

### 3. Regional Sales Analysis

Explores sales performance across regions, highlighting geographical distribution, regional comparisons, and high-performing markets.

### 4. Yearly Sales Analysis

Analyzes automotive sales trends across 20 years, enabling historical performance evaluation and year-wise comparison.

---

## 🖼️ Dashboard Preview

Explore the dashboard screenshots available in the repository:

📂 [View Dashboard Screenshots](https://github.com/HarshGarg5010/DVM--Cars-Dashboard/tree/71809e2b35dcc2b6831376c25a46f17a54779ea0/Screenshots)

---

## 🧮 DAX Measures & KPIs

Developed DAX measures to calculate and track important business metrics.

| KPI | Business Purpose |
|---|---|
| Total Sales | Measures overall revenue generated |
| Average Selling Price | Evaluates average vehicle selling price |
| Profit Margin | Measures profitability performance |
| Total Buyers | Tracks customer/buyer volume |
| Total Units Sold | Measures total vehicle sales volume |

<details>
<summary><b>View Sample DAX Measures</b></summary>

```dax
Total Sales = SUM(Sales[SalesAmount])

Total Units Sold = SUM(Sales[Units])

Average Selling Price = DIVIDE([Total Sales], [Total Units Sold])

Profit Margin % = DIVIDE(SUM(Sales[Profit]), [Total Sales])
```

*Note: Sample DAX formulas are illustrative. Column and table names may differ from the actual implementation.*

</details>

---

## 🔍 Key Insights

The dashboard is designed to uncover meaningful patterns and business insights from automotive sales data.

- 🏆 **Top Brand/Model:** Identify brands and car models contributing the most to overall sales.
- 🌍 **Regional Performance:** Evaluate sales distribution and identify high-performing regions.
- 📈 **Sales Trends:** Analyze yearly sales performance and identify growth, decline, and historical trends.
- 💰 **Profitability:** Monitor profit margins and evaluate overall financial performance.
- 🚗 **Product Performance:** Compare car models to identify popular products and their contribution to sales.

> Add 3–5 quantified insights from your actual dashboard here. Specific findings and figures make the project significantly stronger for recruiters.

---

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboard development and data visualization |
| DAX | Calculated measures, KPIs, and dynamic analysis |
| Power Query | Data transformation and preparation |
| Microsoft Excel | Data cleaning, preprocessing, and source data management |
| GitHub | Project hosting, version control, and documentation |

---

## 💼 Skills Demonstrated

- Power BI Dashboard Development
- Data Cleaning & Preprocessing
- Data Modeling & Relationship Management
- DAX Measures & Calculations
- KPI Development
- Data Visualization
- Exploratory Data Analysis
- Business Intelligence
- Sales Performance Analysis
- Trend Analysis
- Data-Driven Decision Making
- Problem-Solving

---

## 📁 Repository Structure

```text
DVM-CAR/
│
├── DVM-CAR.pbix             # Power BI dashboard file
│
├── data/                     # Source and cleaned datasets
│
├── Screenshots/               # Dashboard screenshots
│
└── README.md                  # Project documentation
```

---

## 🚀 How to Explore the Project

### Quick View

Explore the interactive Power BI dashboard online:

🔗 [View Live Dashboard](https://app.powerbi.com/links/96PIGG67ZJ?ctid=f98fcc71-e6ee-4e94-8ec2-8a6fe3272fb6&pbi_source=linkShare)

### Full Access

1. Clone or download this repository.
2. Download the `DVM-CAR.pbix` file.
3. Open the file using **Power BI Desktop**.
4. Navigate through the four dashboard pages.
5. Use slicers, filters, and interactive visuals to analyze automotive sales across different dimensions.

---

## 👨‍💻 Project Information

| Attribute | Details |
|---|---|
| Project Name | DVM-CAR – Automotive Sales & Performance Dashboard |
| Domain | Automotive, Sales Analytics & Business Intelligence |
| Project Type | Data Analytics & BI |
| Dataset Source | [Deep Visual Marketing](https://deepvisualmarketing.github.io/) |
| Dashboard | Microsoft Power BI |
| Analysis Period | 20 Years |

---

## 📬 Connect With Me

**Harsh Garg**

🔗 [LinkedIn](https://www.linkedin.com/in/harsh-garg-161878291?utm_source=share_via&utm_content=profile&utm_medium=member_android)  
✉️ [harshgarg5010@gmail.com](mailto:harshgarg5010@gmail.com)

---

<p align="center">
  <i>Turning Data into Decisions. Driving Insights through Analytics. 🚗</i>
</p>

