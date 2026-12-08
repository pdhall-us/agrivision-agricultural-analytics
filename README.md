
<div align="center">

# 🌾 AgriVision
### Indian Agricultural Intelligence & Productivity Analytics

**Understand agriculture. Uncover productivity trends. Enable data-driven decisions.**

A Power BI portfolio project by **Prateek Dhall | PD Analytics**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-438765?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-244C3B?style=for-the-badge)
![CSV](https://img.shields.io/badge/CSV-Data-C4A467?style=for-the-badge)
![JSON](https://img.shields.io/badge/JSON-Theme-68796A?style=for-the-badge&logo=json&logoColor=white)

[Overview](#-project-overview) · [Objectives](#-business-objectives) · [Business Questions](#-business-questions-answered) · [Workflow](#-project-workflow) · [Dashboards](#-dashboard-previews) · [Insights](#-key-insights) · [Impact](#-project-impact) · [Setup](#-getting-started)

[View Power BI Report](AgriVision.pbix) · [View PDF Report](AgriVision.pdf)

![Agricultural Overview](Screenshots/Agricultural%20Overview.png)

</div>

---

## 📌 Project Overview

AgriVision is an interactive agricultural intelligence and productivity analytics project developed in Microsoft Power BI using ICRISAT district-level agricultural data.

The project transforms historical agricultural records into an interactive analytical report covering crop production, cultivated area, agricultural productivity and growth across India.

It provides a centralised platform for exploring historical trends, comparing crop performance, identifying leading agricultural regions and understanding the relationship between cultivated area and production.

By combining data cleaning, transformation, DAX calculations and interactive visualisation, AgriVision makes complex agricultural data more accessible and supports informed analytical decision-making.

### Dataset at a Glance

| Dataset Attribute | Details |
|---|---|
| Data Source | ICRISAT District-Level Agricultural Data |
| Period | 1980–2017 |
| Historical Coverage | 38 Years |
| Raw Records | 11,796 |
| Original Columns | 80 |
| States | 20 |
| Distinct District Codes | 311 |
| Interactive Dashboards | 2 |
| KPI Cards | 10 |

---

## 🎯 Business Objectives

- Analyse historical agricultural production and cultivated area trends across India.
- Identify leading crops and states based on reported agricultural production.
- Evaluate crop productivity using weighted average yield.
- Measure changes in agricultural production, cultivated area and yield over selected periods.
- Explore the relationship between cultivated area and agricultural output.
- Compare agricultural performance across states, districts and crop categories.
- Enable interactive and data-driven agricultural performance monitoring.

---

## ❓ Business Questions Answered

AgriVision is designed to address the following business and analytical questions:

| No. | Business Question | Analytical Approach | Business Value |
|---|---|---|---|
| 01 | How has agricultural production changed over the years? | Historical production trend and production growth analysis | Helps identify long-term growth patterns, fluctuations and periods of declining output. |
| 02 | Which crops and crop categories contribute the most to agricultural production? | Crop-wise production ranking and category-wise production distribution | Identifies major agricultural contributors and supports crop portfolio analysis. |
| 03 | Which states and districts contribute significantly to agricultural production? | State-wise production ranking and geographical slicers | Supports regional benchmarking and identification of high-producing agricultural regions. |
| 04 | Which crops generate the highest output per hectare? | Weighted average yield and crop-wise yield comparison | Enables comparison of physical crop productivity and identification of high-yielding crops. |
| 05 | Is agricultural production growth associated with increased cultivated area or improved productivity? | Production growth, cultivated area growth and yield growth KPIs | Helps distinguish cultivation expansion from productivity improvements. |
| 06 | What is the relationship between cultivated area and agricultural production across crops? | Area versus production scatter chart | Helps identify production patterns and differences in output relative to cultivated area. |
| 07 | How has the performance of individual crops evolved over time? | Historical crop productivity trend and crop performance matrix | Supports crop-level benchmarking, historical performance assessment and identification of improvement opportunities. |

These questions establish a connection between agricultural data, analytical findings and practical decision-making requirements.

---

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI Desktop | Interactive dashboard development and data visualisation |
| Power Query | Data cleaning, reshaping and transformation |
| DAX | KPI calculations, crop rankings, weighted yield and growth measures |
| CSV | Raw agricultural dataset |
| JSON | Custom Power BI theme and visual consistency |
| GitHub | Project documentation and version management |

---

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[ICRISAT CSV] --> B[Data Profiling]
    B --> C[Power Query]
    C --> D[Data Cleaning]
    D --> E[Unpivot and Reshape]
    E --> F[Agriculture Table]
    F --> G[DAX Measures]
    G --> H[Power BI Dashboards]
    H --> I[Agricultural Insights]
```

### 1. Data Collection

- Imported historical district-level agricultural data from ICRISAT.
- Reviewed the dataset structure, geographical attributes and agricultural measurements.
- Identified crop-specific area, production and yield columns.

### 2. Data Cleaning

- Reviewed column quality, column distribution and data profiles.
- Identified negative values and missing agricultural measurements.
- Replaced negative sentinel values with null values, treating them as missing observations.
- Preserved genuine zero values to maintain data integrity.
- Validated numerical, categorical and geographical data types.

### 3. Data Transformation

- Converted the original wide-format dataset into an analytical long-format structure using Power Query.
- Unpivoted crop-specific agricultural measurement columns.
- Extracted crop names and measurement types.
- Pivoted measurements into separate area, production and yield columns.
- Standardised crop names and categorised crops into relevant agricultural groups.
- Created a consolidated analytical table named `agriculture`.

### 4. DAX Calculations

Developed reusable DAX measures for:

- Total Production
- Total Cultivated Area
- Weighted Average Yield
- Total Crops
- Highest Producing Crop
- Highest Yielding Crop
- Production Growth %
- Cultivated Area Growth %
- Yield Growth %

### 5. Dashboard Development

- Developed two interactive Power BI dashboards.
- Designed custom agricultural-themed dashboard backgrounds.
- Applied a consistent colour palette and typography.
- Implemented dynamic slicers and cross-visual interactions.
- Applied conditional formatting for crop performance comparison.

### 6. Insights & Reporting

- Analysed historical agricultural trends.
- Compared crop production and productivity.
- Identified leading agricultural contributors.
- Evaluated changes in cultivated area, production and yield.

---

## 🗂️ Data Structure

The transformed dataset uses a single analytical table named `agriculture`.

| Column Name | Data Type | Description |
|---|---|---|
| Dist Code | Whole Number | District identifier |
| Year | Whole Number | Agricultural reporting year |
| State Code | Whole Number | State identifier |
| State Name | Text | Name of the state |
| Dist Name | Text | Name of the district |
| Crop Name | Text | Name of the agricultural crop |
| Area (1000ha) | Decimal Number | Cultivated area in thousand hectares |
| Production (1000 tons) | Decimal Number | Crop production in thousand tonnes |
| Yield (Kg/ha) | Decimal Number | Reported crop yield in kilograms per hectare |
| Crop Category | Text | Agricultural crop classification |

### Crop Classification

| Crop Category | Example Crops |
|---|---|
| Cereals | Rice, Wheat, Maize, Barley and Millets |
| Pulses | Chickpea, Pigeonpea and Minor Pulses |
| Oilseeds | Groundnut, Soyabean, Sunflower and Mustard |
| Commercial Crops | Sugarcane and Cotton |
| Horticulture | Fruits, Vegetables, Potatoes and Onion |
| Fodder | Fodder Crops |

---

## 📊 Dashboard Previews

### 01 — Agricultural Overview

![Agricultural Overview](Screenshots/Agricultural%20Overview.png)

#### Dashboard Objective

Provides a consolidated overview of historical agricultural production, cultivated area, crop diversity and productivity across the available geographical regions.

#### Key Performance Indicators

| KPI | Purpose |
|---|---|
| Total Production | Measures overall reported agricultural output |
| Total Cultivated Area | Measures cumulative reported crop area |
| Weighted Average Yield | Measures agricultural output per hectare |
| Total Crops | Identifies the number of distinct crop labels |
| Production Growth % | Measures production change over the selected period |

#### Key Visualisations

| Visualisation | Analytical Purpose |
|---|---|
| Agricultural Production Trend | Tracks historical changes in agricultural output |
| Production by Crop Category | Identifies the contribution of different crop categories |
| Top Producing States | Highlights leading agricultural regions |
| Cultivated Area Trend | Tracks changes in reported cultivated area |
| Production vs Cultivated Area | Compares agricultural output with cultivation patterns |

#### Business Value

- Provides a consolidated view of agricultural performance.
- Supports historical production and cultivation analysis.
- Identifies major agricultural contributors.
- Enables geographical and crop-specific exploration.
- Supports preliminary agricultural planning and benchmarking.

---

### 02 — Crop Performance & Productivity

![Crop Performance](Screenshots/Crop%20Performance.png)

#### Dashboard Objective

Provides detailed crop-level analysis to evaluate agricultural production, productivity, cultivated area and historical growth patterns.

#### Key Performance Indicators

| KPI | Purpose |
|---|---|
| Highest Producing Crop | Identifies the leading crop by reported production |
| Highest Yielding Crop | Identifies the crop with the highest weighted yield |
| Production Growth % | Measures changes in crop production |
| Cultivated Area Growth % | Measures changes in reported cultivated area |
| Yield Growth % | Measures changes in crop productivity |

#### Key Visualisations

| Visualisation | Chart Type | Analytical Purpose |
|---|---|---|
| Crop-wise Production Ranking | Bar Chart | Compares production across crops |
| Crop-wise Yield Comparison | Column Chart | Compares crop output per hectare |
| Area vs Production | Scatter Chart | Explores the relationship between area and output |
| Historical Crop Productivity Trend | Line Chart | Tracks changes in crop productivity over time |
| Crop Performance Matrix | Matrix | Enables detailed comparison of production, area, yield and growth |

#### Business Value

- Supports detailed crop performance benchmarking.
- Identifies high-producing and high-yielding crops.
- Helps distinguish production growth from cultivated area expansion.
- Enables historical crop productivity assessment.
- Supports identification of areas requiring further agricultural investigation.

---

## 🎛️ Interactive Dashboard Features

Both dashboards include interactive slicers that allow users to customise their analysis.

| Slicer | Function |
|---|---|
| Year Range | Analyse agricultural performance within a selected period |
| State | Filter agricultural records by state |
| District | Perform district-level agricultural analysis |
| Crop Name | Analyse individual or multiple crops |
| Crop Category | Compare different agricultural crop groups |

### Additional Features

- Dynamic KPI calculations.
- Interactive chart filtering.
- Cross-visual interactions.
- Custom dashboard backgrounds.
- Conditional formatting in the crop performance matrix.
- Consistent agricultural-themed visual design.
- Multi-dimensional analysis using geographical and crop-specific filters.

---

## 📐 KPI Definitions

| Metric | Calculation / Interpretation |
|---|---|
| Total Production | Sum of reported agricultural production in thousand tonnes |
| Total Cultivated Area | Sum of reported cultivated area in thousand hectares |
| Total Crops | Distinct count of crop labels in the selected data |
| Weighted Average Yield | Production divided by corresponding cultivated area, converted to kg/ha |
| Highest Producing Crop | Crop ranked highest by total reported production |
| Highest Yielding Crop | Crop ranked highest by weighted average yield |
| Production Growth % | Percentage change in production over the selected comparison period |
| Cultivated Area Growth % | Percentage change in cultivated area over the selected comparison period |
| Yield Growth % | Percentage change in weighted yield over the selected comparison period |

### Weighted Average Yield

Weighted average yield provides a more representative productivity measurement than a simple average of individual yield values by accounting for the cultivated area associated with reported production.

```text
Weighted Average Yield (kg/ha) =
(Total Production / Corresponding Cultivated Area) × 1000
```

### Growth Calculation

```text
Growth (%) =
((Ending Value - Beginning Value) / Beginning Value) × 100
```

Growth calculations should be interpreted according to the comparison period defined in the report's DAX measures.

---

## 💡 Key Insights

The following observations reflect the supplied dashboard screenshots with the full 1980–2017 year range selected and other slicers set to All.

### 1. Dominance of Major Agricultural Crops

Rice ranks first in reported crop production, followed by wheat, highlighting their significant contribution to the agricultural output represented in the dataset.

### 2. Cereals as the Leading Crop Category

Cereals account for approximately **69.36%** of the production displayed in the category breakdown, making them the dominant crop category within the reported analysis.

### 3. Leading Agricultural State

Uttar Pradesh ranks first among the five displayed producing states, highlighting its significant contribution to historical agricultural production within the dataset.

### 4. Variation in Crop Productivity

Sugarcane leads the displayed crop yield comparison at **6,644 kg/ha**, demonstrating differences in physical output per hectare across crop types.

### 5. Long-Term Agricultural Production Growth

The historical production trend shows a broad upward movement accompanied by periodic fluctuations, indicating changes in agricultural output over the observed period.

### 6. Cultivated Area and Production Relationship

The scatter chart enables comparison of cultivated area and production across crops, helping identify differences in output relative to cultivation levels.

### 7. Multi-Dimensional Crop Performance

The crop performance matrix enables simultaneous comparison of production, cultivated area, weighted yield and growth, providing a more comprehensive view than evaluating individual metrics in isolation.

---

## 🏢 Business Value & Applications

AgriVision converts historical agricultural data into accessible analytical information that can support different stakeholders.

| Stakeholder | Application | Potential Business Value |
|---|---|---|
| Agricultural Researchers | Historical crop production and productivity analysis | Supports identification of long-term patterns and research opportunities |
| Government & Policymakers | Regional agricultural performance benchmarking | Supports preliminary agricultural planning and identification of regions requiring further assessment |
| Agribusiness Companies | Crop production and geographical performance analysis | Provides historical context for sourcing and agricultural market research |
| Agricultural Consultants | Crop-level productivity and growth comparison | Supports evidence-based agricultural assessments |
| Supply Chain Analysts | Historical production and regional contribution analysis | Provides context for agricultural sourcing and supply planning |
| Data & Business Analysts | Interactive reporting and KPI monitoring | Simplifies exploration and communication of complex agricultural datasets |

### How AgriVision Supports Decision-Making

- **Agricultural Performance Monitoring:** Provides a consolidated view of production, cultivated area and productivity.
- **Regional Benchmarking:** Enables comparison of agricultural performance across states and districts.
- **Crop Portfolio Analysis:** Identifies major crop contributors and differences in crop productivity.
- **Growth Assessment:** Helps evaluate whether changes in production are associated with cultivation expansion or productivity improvements.
- **Resource Planning Support:** Provides historical context for further investigation of agricultural resource utilisation.
- **Data-Driven Reporting:** Replaces fragmented exploration of raw agricultural records with interactive visual reporting.

---

## 📈 Project Impact

AgriVision demonstrates how business intelligence can transform complex historical agricultural datasets into structured and decision-oriented analytical reports.

### Quantifiable Project Deliverables

| Impact Area | Project Deliverable |
|---|---|
| Historical Data Analysis | 38 years of agricultural records analysed |
| Data Processing | 11,796 original records processed |
| Data Transformation | 80 original columns reshaped into a 10-column analytical structure |
| Geographical Coverage | 20 states and 311 distinct district codes |
| Dashboard Development | 2 interactive Power BI dashboards |
| Performance Monitoring | 10 KPI cards |
| Data Visualisation | 10 analytical visuals |
| Business Analysis | 7 core business questions addressed |
| Interactive Exploration | 5 dynamic slicers per dashboard |

### Analytical Impact

- Transformed a complex wide-format agricultural dataset into a structured analytical format.
- Consolidated historical agricultural performance metrics into a single reporting solution.
- Enabled dynamic analysis across multiple geographical and agricultural dimensions.
- Improved the accessibility and interpretability of historical agricultural records.
- Established a consistent framework for comparing crop production, cultivated area and productivity.
- Enabled users to investigate agricultural trends without manually reviewing thousands of raw records.
- Demonstrated an end-to-end business intelligence workflow from data preparation to insight generation.

### Decision-Making Impact

AgriVision provides a foundation for understanding historical agricultural performance, identifying major production contributors and investigating changes in crop productivity.

The dashboard can support preliminary agricultural research, regional benchmarking, sourcing assessments and strategic planning by making relevant historical information easier to explore and interpret.

> The impact described represents the analytical capabilities and deliverables of the project. Actual operational improvements, cost savings or policy outcomes have not been independently measured.

---

## ⚠️ Data Limitations & Analytical Considerations

- The dataset covers historical agricultural records from 1980 to 2017 and does not represent current agricultural conditions.
- Negative sentinel values were treated as missing observations. This interpretation should be validated against the original source documentation.
- Certain crops have cultivated area information but no corresponding production or yield measurements.
- Missing agricultural measurements should not be interpreted as zero production.
- Aggregate crop labels may overlap with individual crop records, potentially affecting cumulative production and cultivated area totals.
- Reported totals and category shares should not be interpreted as deduplicated national estimates where overlapping crop labels are included.
- Cultivated area aggregated across multiple years represents cumulative reported crop area rather than unique physical land area.
- Cross-crop yield comparisons reflect differences in physical output per hectare and do not directly measure profitability or economic efficiency.
- The final five-year period contains fewer years than preceding complete periods, which may affect cumulative comparisons.
- The dashboard provides descriptive historical analysis rather than predictive forecasting or causal analysis.

---

## 🎨 Dashboard Theme

AgriVision uses a custom agricultural-inspired visual identity designed to maintain consistency, readability and professional presentation across both dashboards.

| Colour | Hex Code | Purpose |
|---|---|---|
| Forest Green | `#244C3B` | Primary colour |
| Leaf Green | `#438765` | Secondary colour |
| Harvest Gold | `#C4A467` | Accent colour |
| Soft Green | `#8BB28B` | Supporting colour |
| Pale Background | `#F3F5F0` | Dashboard canvas |
| White | `#FFFFFF` | Visual containers |
| Charcoal | `#263238` | Primary text |
| Muted Green | `#68796A` | Secondary text |

**Typography:** Segoe UI Semibold

**Canvas Dimensions:** 1750 × 1100 pixels

The project includes a custom JSON theme and two agricultural-themed dashboard backgrounds.

---

## 📁 Repository Structure

```text
AgriVision/
│
├── Dataset/
│   └── ICRISAT-District Level Data.csv
│
├── Screenshots/
│   ├── Agricultural Overview.png
│   └── Crop Performance.png
│
├── Theme/
│   ├── AgriVision_Theme.json
│   └── Background/
│       ├── Dashboard-1_BG.png
│       └── Dashboard-2_BG.png
│
├── AgriVision.pbix
├── AgriVision.pdf
└── README.md
```

### Repository Contents

| File / Folder | Description |
|---|---|
| `Dataset/` | Original agricultural dataset |
| `Screenshots/` | Dashboard preview images |
| `Theme/` | Custom Power BI JSON theme |
| `Theme/Background/` | Custom dashboard background images |
| `AgriVision.pbix` | Interactive Power BI report |
| `AgriVision.pdf` | Static dashboard report |
| `README.md` | Complete project documentation |

---

## 🚀 Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Windows operating system or a compatible Windows environment
- Access to the agricultural dataset


### Static Report

If Power BI Desktop is unavailable, the complete dashboard report can be viewed using the PDF file.

[View AgriVision PDF Report](AgriVision.pdf)

---

## 📚 Data Source

**ICRISAT — International Crops Research Institute for the Semi-Arid Tropics**

The project uses historical district-level agricultural data supplied in the Dataset folder.

- Dataset: ICRISAT District-Level Agricultural Data
- Historical Period: 1980–2017
- Data Format: CSV
- Geographical Coverage: India

[ICRISAT Official Website](https://www.icrisat.org/)

The dataset is used for educational, analytical and portfolio development purposes.

---

## 👨‍💻 Author

<div>

**Prateek Dhall**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prateek-dhall-pd/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pdhall-us)

</div>

---

<div align="center">

### 🌾 AgriVision | PD Analytics

**Transforming Agricultural Data into Meaningful Intelligence**

*Turning data into actionable business intelligence.*

⭐ If you find this project useful, consider starring the repository.

</div>
