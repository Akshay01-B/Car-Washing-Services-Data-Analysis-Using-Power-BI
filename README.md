# Car Washing and Services Data Analysis Dashboard

A Power BI dashboard that summarises a car inventory, sales and servicing dataset of 50,000 records stored in SQL Server. It shows the size of the fleet, the split by fuel type, model and transmission, and sales value over time.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Data%20Source-CC2927)

## Table of Contents

- [Project Overview](#project-overview)
- [Dashboard Preview](#dashboard-preview)
- [Dataset](#dataset)
- [Dashboard Contents](#dashboard-contents)
- [Key Findings](#key-findings)
- [Known Issues and Improvements](#known-issues-and-improvements)
- [Tools Used](#tools-used)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Author](#author)

## Project Overview

The project connects Power BI to a SQL Server database (`cardb`), loads the `Master_Car_Data` table through Power Query, and presents the main numbers on a single-page dashboard.

**Objectives**

- Summarise the fleet size and variety with KPI cards
- Show the split of cars by fuel type, model and transmission
- Track the value of car sales over time
- Review the dashboard for accuracy and suggest improvements

## Dashboard Preview

Add a screenshot of your dashboard here:

```
![Dashboard](images/dashboard.png)
```

## Dataset

| Detail | Value |
|--------|-------|
| Source | SQL Server, database `cardb`, table `dbo.Master_Car_Data` |
| Rows | 50,000 (one row per car, no duplicate `Car_ID`) |
| Columns | 25 |

| Group | Columns |
|-------|---------|
| Car details | `Car_ID`, `Brand`, `Model`, `Year`, `Fuel_Type`, `Transmission`, `Color`, `Owner_Type`, `Mileage_kmpl`, `Price_Lakh` |
| Insurance | `Provider`, `Policy_Number`, `Expiry_Date`, `Status` |
| Owner | `Owner_Name`, `Contact`, `City`, `Purchase_Year` |
| Sale | `Sale_Price_Lakh`, `Sale_Date`, `Buyer_Name` |
| Service | `Service_Type`, `Service_Date`, `Service_Cost`, `Service_Center` |

The model has one table with no relationships.

## Dashboard Contents

The report has one page, "Dashboard Summary".

**KPI cards:** Cars (`Car_ID`), Total Revenue (`Price_Lakh`), Total Brands, Fuel Types, Total Models

**Charts:**

| Chart | Type | Fields |
|-------|------|--------|
| Cars by fuel type | Bar chart | `Fuel_Type`, distinct count of `Car_ID` |
| Sales by year | Column chart | `Sale_Date` (year), sum of `Sale_Price_Lakh` |
| Cars by model | Donut chart | `Model`, distinct count of `Car_ID` |
| Cars by transmission | Pie chart | `Transmission`, distinct count of `Car_ID` |

## Key Findings

- **Fleet size:** 50,000 cars across 10 brands, 10 models and 5 fuel types.
- **Fuel type:** Diesel (10,166), Electric (10,149), CNG (9,963), Hybrid (9,874) and Petrol (9,848) are almost equal.
- **Transmission:** Manual 25,025 and Automatic 24,975, a near 50/50 split.
- **Models:** Each model holds about 10% of cars, from City (5,077) to Polo (4,904).
- **Sales value:** 649,324 lakh in 2022 and 645,302 lakh in 2023 (about 0.6% lower). 2024 has only 1,776 lakh because sale dates barely reach 2024, so it is a partial year.
- **Service:** Average service cost is about Rs. 11,012 per record, with very similar costs across service types and centres.
- **Insurance:** 25,013 active and 24,987 expired policies.

## Known Issues and Improvements

- The cards for cars, brands, fuel types and models use the **Min** aggregation, which returns the first value instead of a count. Change them to **Count (Distinct)**.
- **Total Revenue** sums `Price_Lakh` (car price), not sales income. Rename it or use `Sale_Price_Lakh`.
- The 2024 bar in Sales by year reflects a partial year, not a decline.
- Add slicers (city, brand, year) and visuals for service cost, service type and service centre.
- The data has no washing-service records, only service types such as oil change and brake service. Add a washing service type to the data to match the dashboard title.
- Values are very evenly spread across categories, which suggests sample or generated data.

## Tools Used

- Power BI Desktop
- Power Query
- Microsoft SQL Server (SQL Server Express)

## Repository Structure

```
.
├── README.md
├── dashboard/
│   └── Car_Data_Analysis_Dashboard.pbix
├── presentation/
│   └── Car_Data_Analysis_Dashboard.pptx
├── report/
│   └── Car_Washing_and_Services_Final_Project_Report.pdf
└── images/
    └── dashboard.png
```

> Adjust the paths above to match how you organise your repository.

## How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).    
2. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
3. Open `dashboard/Car_Data_Analysis_Dashboard.pbix` in Power BI Desktop.
4. The file was built against a local SQL Server (`localhost\SQLEXPRESS`, database `cardb`). To refresh the data, restore the database on your machine, or change the source under **Transform data > Data source settings**.

## Author

**Akshay Besekar**
[LinkedIn](https://www.linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)  
