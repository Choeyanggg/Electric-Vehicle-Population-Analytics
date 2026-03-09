# Electric Vehicle Population Analytics (Power BI)

## Project Overview
This project presents an **interactive Power BI dashboard** analyzing the growth and distribution of electric vehicles (EVs) in Washington State. The dashboard explores EV adoption trends, vehicle type distribution, geographic concentration, and manufacturer performance using historical registration data.

The goal of this project is to provide **data-driven insights** into how electric vehicles are evolving over time and across regions, helping policymakers, researchers, and analysts better understand EV adoption patterns.

---

## Dashboard Preview
<img width="1412" height="789" alt="Screenshot 2026-03-09 203101" src="https://github.com/user-attachments/assets/b99b1506-7079-4931-a56e-f2365efb6c03" />

Example sections included in the dashboard:
- EV Adoption Trend by Year
- EV Type Distribution (BEV vs PHEV)
- Top EV Manufacturers
- Most Popular EV Models
- Geographic Distribution by County and City
- Utility-level EV Distribution

---

## Key Features

### Interactive Data Exploration
Users can dynamically explore the dataset using interactive filters and slicers such as:
- Model Year
- EV Type
- Manufacturer
- County
- City

### Time-Series Analysis
Line charts visualize **year-wise EV adoption trends**, helping identify growth patterns and acceleration phases.

### Geographic Analysis
Map visualizations display EV concentration across Washington State using geographic coordinates to identify regional adoption clusters.

### Top-N Dynamic Filtering
A **Top-N parameter** allows users to dynamically control how many manufacturers or models are displayed in the charts.

### Key Performance Indicators (KPIs)
Dashboard KPI cards summarize key metrics including:
- Total EV Count
- Average Electric Range
- BEV Percentage
- Average MSRP

---

## Dataset

**Dataset:** Electric Vehicle Population Data  
**Source:** Washington State Department of Licensing  
**Data Portal:** https://data.wa.gov

### Key Attributes
- Make
- Model
- Model Year
- EV Type
- Electric Range
- MSRP
- County
- City
- Electric Utility
- Geographic Coordinates

---

## Data Model

The project uses a **Star Schema Data Model** to enable efficient analysis.

### Fact Table
**FactVehicle**
- Vehicle ID
- EV Count
- Electric Range
- MSRP
- Model Year

### Dimension Tables
- **DimMake** – Manufacturer details  
- **DimModel** – Vehicle model information  
- **DimLocation** – County, city, and geographic coordinates  
- **DimYear** – Model year and time hierarchy  

This structure allows efficient slicing and filtering across multiple analytical dimensions.

---

## Key Insights

The analysis highlights several important EV adoption trends:

- EV registrations have **grown rapidly in recent years**.
- **Battery Electric Vehicles (BEVs)** dominate the EV market.
- EV adoption is **concentrated in urban areas**, especially King County.
- **Tesla is the leading EV manufacturer** in terms of registrations.
- **Tesla Model Y and Model 3 are the most popular EV models**.

---

## Technologies Used

- Microsoft Power BI  
- Power Query (Data Transformation & Cleaning)  
- DAX (Data Analysis Expressions)  
- Star Schema Data Modeling  

---

## Example DAX Measures

### Total EV Count
```DAX
Total EV Count = COUNT(FactVehicle[Vehicle ID])
```

### BEV Count
```DAX
BEV Count =
CALCULATE(
    [Total EV Count],
    FactVehicle[EV Type] = "Battery Electric Vehicle"
)
```

### Year-over-Year Growth
```DAX
YoY Growth (%) =
VAR PrevYearEV =
    CALCULATE(
        [Total EV Count],
        PREVIOUSYEAR(DimYear[Date])
    )
RETURN
DIVIDE([Total EV Count] - PrevYearEV, PrevYearEV)
```

---

## Future Improvements

Potential future enhancements include:

- Integration of **real-time EV registration data**
- Incorporating **EV charging infrastructure datasets**
- Developing **predictive models for EV adoption**
- Expanding analysis to **multiple states or nationwide data**
- Studying the impact of **government policies and incentives**

---

## Repository Structure

```
Electric-Vehicle-Population-Analytics
│
├── ElectricVehiclePopulationDashboard.pbix
├── INT374 REPORT
├── dataset
│   └── ev_population_data.csv
├── screenshots
│   └── dashboard_preview.png
└── README.md
```

---
