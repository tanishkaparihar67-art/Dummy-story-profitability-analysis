# Dummy Store – Sales Channel & Profitability Analysis

![Project](https://img.shields.io/badge/Project-Sales%20%26%20Profitability%20Analysis-1f6feb)
![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346)
![Status](https://img.shields.io/badge/Status-Completed-success)

A business data analytics project focused on understanding sales performance and profitability across countries, regions, sales channels, product categories, and years. The project uses Microsoft Excel to clean the dataset, build pivot-based analysis, create charts, and identify insights that can support business decision-making.

> **Repository:** [Dummy-story-profitability-analysis](https://github.com/tanishkaparihar67-art/Dummy-story-profitability-analysis)  
> **Author:** [Tanishka Parihar](https://github.com/tanishkaparihar67-art)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Description](#dataset-description)
- [Repository Structure](#repository-structure)
- [Tools and Technologies](#tools-and-technologies)
- [Data Cleaning Process](#data-cleaning-process)
- [Analysis Methodology](#analysis-methodology)
- [Dashboard and Visual Analysis](#dashboard-and-visual-analysis)
- [Key Performance Indicators](#key-performance-indicators)
- [Key Business Insights](#key-business-insights)
- [Business Recommendations](#business-recommendations)
- [Project Workflow](#project-workflow)
- [Project Architecture](#project-architecture)
- [How to Use This Project](#how-to-use-this-project)
- [Limitations and Data Notes](#limitations-and-data-notes)
- [Future Improvements](#future-improvements)
- [Conclusion](#conclusion)
- [Author](#author)

---

## Project Overview

The Dummy Store Sales Channel & Profitability Analysis project explores business sales data to understand how revenue and profit vary by geography, sales channel, product category, and time.

The work was completed using Microsoft Excel. The dataset was cleaned before analysis, and PivotTables, PivotCharts, and slicers were used to summarise and explore the information. The repository also contains a PowerPoint presentation, a PDF project report, and screenshots of the analysis.

The project is intended to demonstrate a practical data analytics workflow: preparing a dataset, analysing business performance, communicating findings, and identifying areas where business decisions could be improved.

## Business Problem

A business may generate sales through multiple channels and across different countries and regions. Looking only at total sales does not explain which markets or channels contribute most to revenue and profit, or how performance changes over time.

The analysis addresses questions such as:

- Which regions generate the highest revenue and profit?
- How do offline and online sales channels compare?
- Which countries contribute strongly to the results shown in the analysis?
- How does revenue and profit change from year to year?
- Which product categories can be explored using the available item-type filter?
- Where should the business investigate opportunities to improve performance?

## Project Objectives

The main objective of this project is:

> **To analyse Dummy Store sales data, evaluate revenue and profitability across different countries, regions, sales channels and years, and generate meaningful business insights to support better decision-making.**

The supporting objectives are to:

1. Clean and prepare the raw Excel dataset for analysis.
2. Standardise column names, data types, and date formats.
3. Compare revenue and profit across countries and regions.
4. Evaluate the contribution of online and offline sales channels.
5. Review yearly revenue and profit trends.
6. Use Excel PivotTables, PivotCharts, and slicers to explore the data.
7. Present findings and practical recommendations in a report and presentation.

## Dataset Description

The repository contains two Excel workbooks:

| File | Purpose |
|---|---|
| [`dataset/dummy_store (5).xlsx`](dataset/dummy_store%20%285%29.xlsx) | Original/raw dataset |
| [`analysis/dummy_store.xlsx`](analysis/dummy_store.xlsx) | Cleaned and prepared dataset used for analysis |

The analysis screenshots show fields and business dimensions including:

- **Geography:** Country and Region
- **Sales channel:** Online and Offline
- **Product dimension:** Item Type
- **Time:** Order Date and Year
- **Measures:** Total Revenue and Total Profit

The workbook should be treated as the source of truth for the complete field list, row count, and exact data definitions. Those details are not duplicated here because they are not established by the repository screenshots alone.

## Repository Structure

```text
Dummy-story-profitability-analysis/
│
├── README.md
│
├── dataset/
│   └── dummy_store (5).xlsx
│
├── analysis/
│   └── dummy_store.xlsx
│
└── result/
    ├── Dummy_Store_Data_Analytics_Project pdf file.pdf
    ├── Dummy_Store_Data_Analytics_Project.pptx
    │
    └── Screenshots/
        ├── country profit.png
        ├── country revenue.png
        ├── region profit.png
        ├── region wise revenue.png
        ├── sales channel profit.png
        ├── sales channel revenue.png
        ├── trend.png
        └── trend 2.png
```

### Project files

- [Original dataset](dataset/dummy_store%20%285%29.xlsx)
- [Cleaned analysis workbook](analysis/dummy_store.xlsx)
- [Project presentation (PPTX)](result/Dummy_Store_Data_Analytics_Project.pptx)
- [Project report (PDF)](result/Dummy_Store_Data_Analytics_Project%20pdf%20file.pdf)

## Tools and Technologies

| Tool / Feature | How it is used |
|---|---|
| Microsoft Excel | Data preparation, analysis, and reporting |
| Excel PivotTables | Summarising revenue and profit by business dimensions |
| Excel PivotCharts | Visualising comparisons and trends |
| Excel Slicers | Filtering the analysis interactively |
| Excel date hierarchy | Exploring performance over time |

## Data Cleaning Process

The raw workbook was prepared in Excel before carrying out the analysis. The following cleaning activities were performed:

1. **Remove duplicate records** – checked the dataset for duplicate rows and removed duplicate records where identified.
2. **Handle missing values** – reviewed blank or missing values and handled them as appropriate for the analysis.
3. **Correct data types** – checked that numeric, text, and date columns used suitable data types.
4. **Format dates** – standardised date formatting to support consistent time-based analysis.
5. **Standardise column names** – made column names consistent and easier to understand.

The cleaned workbook is available at [`analysis/dummy_store.xlsx`](analysis/dummy_store.xlsx).

## Analysis Methodology

The analysis is organised around the following business dimensions:

### 1. Country-wise analysis

- Compare total revenue by country.
- Compare total profit by country.
- Use charts to make country-level differences easier to identify.

### 2. Region-wise analysis

- Compare revenue across regions.
- Compare profit across regions.
- Identify high- and low-performing regions in the displayed analysis.

### 3. Sales channel analysis

- Compare Offline and Online revenue.
- Compare Offline and Online profit.
- Review the share contributed by each channel.

### 4. Year-wise trend analysis

- Review revenue by year.
- Review profit by year.
- Use the date hierarchy and available slicer to explore the displayed trends.

### 5. Item Type analysis

The trend-analysis screenshots show an Item Type slicer. This allows the workbook user to explore the displayed results by the available item-type selections.

## Dashboard and Visual Analysis

The repository includes Excel analysis screenshots showing PivotTables and charts. The trend views also show an Item Type slicer and date hierarchy.

### Country-wise revenue

![Country-wise revenue](result/Screenshots/country%20revenue.png)

### Country-wise profit

![Country-wise profit](result/Screenshots/country%20profit.png)

### Region-wise revenue

![Region-wise revenue](result/Screenshots/region%20wise%20revenue.png)

### Region-wise profit

![Region-wise profit](result/Screenshots/region%20profit.png)

### Sales channel revenue

![Sales channel revenue](result/Screenshots/sales%20channel%20revenue.png)

### Sales channel profit

![Sales channel profit](result/Screenshots/sales%20channel%20profit.png)

### Year-wise revenue trend

![Year-wise revenue trend](result/Screenshots/trend%202.png)

### Year-wise profit trend

![Year-wise profit trend](result/Screenshots/trend.png)

## Key Performance Indicators (KPIs)

The analysis focuses on these measures:

| KPI | Meaning |
|---|---|
| Total Revenue | Revenue generated from sales |
| Total Profit | Profit generated from sales |
| Revenue by Country | Revenue contribution of each country |
| Profit by Country | Profit contribution of each country |
| Revenue by Region | Revenue contribution of each region |
| Profit by Region | Profit contribution of each region |
| Revenue by Sales Channel | Revenue generated through Online and Offline channels |
| Profit by Sales Channel | Profit generated through Online and Offline channels |
| Year-wise Revenue | Revenue trend across years |
| Year-wise Profit | Profit trend across years |

## Key Business Insights

The following observations are based on the PivotTable and chart screenshots stored in the repository. They should be read with the filter and reconciliation notes in [Limitations and Data Notes](#limitations-and-data-notes).

### 1. Offline and Online channel contribution

The sales-channel screenshots show an approximate split of:

- **Offline:** 62% of revenue and profit
- **Online:** 38% of revenue and profit

This indicates that the Offline channel contributes the larger share in the displayed channel analysis. The Online channel remains a meaningful contributor and should also be monitored.

### 2. Regional revenue performance

The regional revenue screenshot shows:

- Europe as the highest-revenue region, at approximately **11.19 million**.
- Sub-Saharan Africa as the next highest, at approximately **9.93 million**.
- Middle East and North Africa at approximately **8.60 million**.

### 3. Regional profit performance

In the regional profit screenshot:

- Europe has the highest displayed regional profit, at approximately **7.52 million**.
- Sub-Saharan Africa follows, at approximately **6.67 million**.
- Middle East and North Africa contributes approximately **5.78 million**.

### 4. Year-wise performance

The yearly trend screenshots show a visible peak in **2015**:

- Revenue: approximately **8.84 million**
- Profit: approximately **5.94 million**

The displayed trend then falls in the following years. The exact interpretation should take the selected Item Type and date filters into account.

### 5. Country-level comparison

The country screenshots compare revenue and profit for Cuba, Greenland, Guinea-Bissau, Montenegro, and Qatar. Qatar has the highest displayed revenue and profit among these five countries.

## Business Recommendations

Based on the patterns visible in the current analysis, the following actions could be considered:

1. **Review the Offline channel strategy.** Understand which activities and customer groups are driving its larger contribution, and identify practices that may also benefit the Online channel.
2. **Investigate Online growth opportunities.** Review product mix, customer experience, and channel performance to identify realistic ways to increase Online sales and profitability.
3. **Study high-performing regions.** Examine the products, customers, and sales conditions contributing to the strong results shown for Europe and Sub-Saharan Africa.
4. **Investigate lower-performing regions.** Review market conditions, costs, product demand, and channel mix before deciding on corrective action.
5. **Study the 2015 peak.** Investigate what contributed to the high displayed revenue and profit in 2015, and whether those conditions can be repeated.
6. **Monitor performance regularly.** Refresh the analysis periodically and use consistent filters and definitions when comparing results.

These are recommendations for further business investigation, not proof of the causes behind the reported results.

## Project Workflow

The following diagram summarises the analysis process:

```mermaid
flowchart TD
    A["Original Excel Dataset"] --> B["Inspect Dataset"]
    B --> C["Clean Data in Excel"]
    C --> D["Standardise Columns, Dates and Data Types"]
    D --> E["Prepare Cleaned Workbook"]
    E --> F["Create PivotTables"]
    F --> G["Build PivotCharts"]
    G --> H["Add Slicers and Date Filters"]
    H --> I["Analyse Revenue and Profit"]
    I --> J["Identify Business Insights"]
    J --> K["Prepare Report and Presentation"]
```

## Project Architecture

This diagram shows how the repository files support the project:

```mermaid
flowchart TB
    A["Dummy Store Project"] --> B["dataset/"]
    A --> C["analysis/"]
    A --> D["result/"]

    B --> E["Original Excel Dataset"]
    C --> F["Cleaned Excel Workbook"]

    F --> G["PivotTables"]
    G --> H["PivotCharts and Slicers"]
    H --> I["Country, Region, Channel and Trend Analysis"]

    D --> J["Screenshots"]
    D --> K["PDF Report"]
    D --> L["PowerPoint Presentation"]

    I --> J
    I --> K
    I --> L
```

## How to Use This Project

1. Open the [GitHub repository](https://github.com/tanishkaparihar67-art/Dummy-story-profitability-analysis).
2. Download or clone the repository.
3. Open `dataset/dummy_store (5).xlsx` to review the original dataset.
4. Open `analysis/dummy_store.xlsx` to review the cleaned workbook and analysis.
5. Explore the PivotTables, PivotCharts, and available slicers in Microsoft Excel.
6. Open the [PowerPoint presentation](result/Dummy_Store_Data_Analytics_Project.pptx) or [PDF report](result/Dummy_Store_Data_Analytics_Project%20pdf%20file.pdf) for the project summary.

To clone the repository using Git:

```bash
git clone https://github.com/tanishkaparihar67-art/Dummy-story-profitability-analysis.git
```

## Limitations and Data Notes

- The insights in this README are based on the repository's visible analysis screenshots. The Excel workbooks should be checked before using the figures for operational or financial decisions.
- The country-level screenshots show only five countries and their displayed totals are lower than the regional and sales-channel totals. They may represent a filtered or partial view.
- The regional profit screenshot reports a grand total of approximately **24.73 million**, while the sales-channel profit screenshot reports approximately **27.76 million**. These totals do not reconcile in the available screenshots and should be checked in the workbook for active filters, pivot source ranges, and refresh status.
- The regional and sales-channel revenue screenshots both show approximately **41.31 million**, subject to displayed rounding.
- The yearly trend charts include an Item Type slicer. Results can change depending on the selected item type and date filters.
- The README does not assume that the screenshots represent one common filter state. Confirm the workbook's filter selections before comparing totals across views.

## Future Improvements

Possible next steps for the project include:

- Reconcile all PivotTable totals and confirm that each analysis uses the intended source range and filter state.
- Add a consolidated dashboard page with clearly labelled KPI cards.
- Add consistent currency units, number formatting, and chart titles.
- Include a wider set of country-level comparisons if the full dataset supports them.
- Add more detailed Item Type analysis.
- Add profit margin analysis if the required cost and revenue fields are available.
- Document the exact row count, column definitions, and cleaning rules.
- Consider building a Power BI version for additional interactive reporting.

## Conclusion

This project demonstrates how Microsoft Excel can be used to clean business data, analyse sales and profitability, and communicate findings through PivotTables, charts, and slicers. The analysis highlights differences across sales channels, regions, countries, and years.

The results provide a starting point for business discussions and further investigation. Before making final decisions, the workbook totals and filter settings should be validated, particularly where the current screenshots show differences between summary views.

## Author

**Tanishka Parihar**

- GitHub: [tanishkaparihar67-art](https://github.com/tanishkaparihar67-art)
- Project repository: [Dummy-story-profitability-analysis](https://github.com/tanishkaparihar67-art/Dummy-story-profitability-analysis)

---

If you find this project useful, feel free to explore the repository and its analysis files.
