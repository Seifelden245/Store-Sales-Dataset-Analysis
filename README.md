# Store Sales Analysis: From Raw CSV to Dashboard

> Clean, model, visualise and present what drives sales.

**Digital Egypt Pioneers Initiative (DEPI) · Track: Junior Data Analysis**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-Dimension%20Tables-orange)
![Python](https://img.shields.io/badge/Python-Visuals-3776AB?logo=python&logoColor=white)
![Rows](https://img.shields.io/badge/Rows-9%2C800-blue)
![Period](https://img.shields.io/badge/Period-2015--2018-green)

---

## Overview

This project takes a raw store sales CSV (9,800 orders, 2015–2018) and turns it into an interactive Power BI report. The data was cleaned and organized, remodeled into a **star schema** with dimension tables, and then used to build a **12-page Power BI report** that explains what drives sales across products, regions, time, customers and shipping.

It was completed by a team of 5 over a 4-week timeline.

## Dataset

| Item | Detail |
|---|---|
| File | `Superstore_Sales_Dataset.csv` |
| Rows | 9,800 orders |
| Columns | 18 |
| Period | 2015 – 2018 |
| Measure | **Sales only** (the dataset has no Profit column) |

**Columns:** Row ID, Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Postal Code, Region, Product ID, Category, Sub-Category, Product Name, Sales.

> Because there is no Profit or cost data, all analysis is based on **Sales** (revenue), not profitability.

## Workflow

```
Raw CSV  →  Clean  →  Model (Star Schema)  →  Dashboard  →  Visuals  →  Insights
```

### 1. Data
Loaded the raw CSV and profiled it: row counts, data types, missing values and duplicates.

### 2. Clean
Cleaning was done in Power Query and documented in the preprocessing document.

- **Dates:** fixed Order Date and Ship Date, which used a UK (day/month/year) locale, so they were parsed correctly.
- **Postal codes:** handled the 11 rows with missing postal codes.
- **Customer names:** ensured one consistent name per Customer ID.
- Standardized data types and organized columns for modeling.

### 3. Model (Star Schema)
Dimension tables were built with SQL and loaded into Power BI alongside a central fact table.

```
              Dim_Customer
                   │
 Dim_Product ──  Fact_Sales  ── Dim_Location
                   │
          Dim_Date / Dim_Ship
```

| Table | Type | Purpose |
|---|---|---|
| `Fact_Sales` | Fact | One row per order line, with Sales and keys to each dimension |
| `Dim_Customer` | Dimension | Customer ID, name, segment |
| `Dim_Product` | Dimension | Product ID, name, category, sub-category |
| `Dim_Location` | Dimension | Country, region, state, city, postal code |
| `Dim_Date` | Dimension | Calendar table for time intelligence |
| `Dim_Ship` | Dimension | Ship mode |

<!-- Adjust the table names above to match your actual model in The_Finale.pbix -->

Relationships are one-to-many from each dimension to the fact table, which keeps filtering simple and the model fast.

### 4. Dashboard
Built in Power BI using **DAX measures** and slicers across **12 report pages**.

<!-- Optional: list your pages here -->
| # | Page | What it shows |
|---|---|---|
| 1 | Overview | Headline KPIs and sales trend |
| 2–12 | … | … |

### 5. Visuals
Python charts were used for visuals that go beyond what Power BI offers out of the box, and fed into the report.

### 6. Insights
The report answers 10–15 business questions grouped around:

- **Products and regions:** which categories, sub-categories and regions drive sales
- **Sales trends:** performance over time (yearly, monthly, seasonal)
- **Customers:** segments and top customers
- **Shipping:** ship mode usage and delivery patterns

## Tech Stack

| Tool | Used for |
|---|---|
| Power BI | Report and dashboard |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| SQL | Dimension tables for the star schema |
| Python | Extra charts and visuals |
| CSV | Source data |

## Timeline

| Week | Focus |
|---|---|
| 1 | Clean the data and document it |
| 2 | Define 10–15 analysis questions |
| 3 | Build the dashboard |
| 4 | Final report and presentation |

## Project Outcomes

- [x] Clean dataset
- [x] Preprocessing document
- [x] Question list
- [x] Dashboard (12 pages)
- [x] Final report
- [x] Presentation

## Repository Structure

```
├── data/
│   ├── Superstore_Sales_Dataset.csv     # raw data
│   └── cleaned/                         # cleaned dataset
├── sql/                                 # dimension table scripts
├── python/                              # chart scripts
├── powerbi/
│   └── The_Finale.pbix                  # Power BI report
├── docs/                                # preprocessing doc, report, slides
└── README.md
```

<!-- Update folders to match your repo -->

## How to Use

1. Clone or download this repository.
2. Open `powerbi/The_Finale.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path under **Transform data → Data source settings**.
4. Use the slicers to filter by region, category, segment, year and more.

## Team

Team of 5, DEPI Junior Data Analysis track.

| Name | Role |

|Seif El-Den Walid |Team Leader |

| Ebraam Tharwat |Visualizer |

| Abdelrahman Alaa | Data Entry |

| Adham Marwan | Data Cleanser |

| Mohamed Ashraf | Filtering |

## Acknowledgements

Thanks to the **Digital Egypt Pioneers Initiative (DEPI)** for the program and project brief.
