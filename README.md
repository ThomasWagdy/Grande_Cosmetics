# Grande Cosmetics – Power BI Dashboard

A **Power BI** dashboard for *Grande Cosmetics*, providing a comprehensive overview of production, sales, shipping, and financial analytics across four interactive report pages.

## 📁 File
`Grande_Cosmetics.pbix`

## 📊 Report Pages

### 1. Home
Landing page displaying the key KPIs:
- **Total Revenue**
- **Expected Revenue**
- **Total Product Sold**
- **Total Profit**
- **AVG. Price**

### 2. Map
A geographic map visual showing customer/supplier locations, with interactive slicers.

### 3. Product
Production analysis:
- **Production Volumes** (Donut Chart + Clustered Bar Chart)
- **Production Defect** (defect rate breakdown)
- Detailed Pivot Table
- Slicers by product / category

### 4. Analysis
Advanced financial & operational analysis:
- **Average Product Price** (Clustered Column Chart)
- **Total Product Profit** (Donut Chart)
- **Shipping Carriers Costs** (Donut Chart)
- **Supplier Costs** (Ribbon Chart)
- **Transportation Modes Costs** (Clustered Bar Chart)
- **Top 10 SKU** (Pivot Table)

## 🗂️ Data Model

The report is built on the following tables:

| Table | Description |
|---|---|
| `Manufacturing Data` | Manufacturing details (costs, production time, defects) |
| `Product Data` | Product info (SKU, product type, quantities) |
| `Quality Data` | Quality inspection data and results |
| `Shipping Data` | Shipping details (carriers, costs, times) |
| `Transportation Data` | Transportation modes and their costs |
| `Measure` | Calculated DAX measures table |

### Key Measures
- Total Revenue
- Expected Revenue
- Total Profit
- Total Manufacturing Costs
- Total Production Volumes
- Total Ordered Quantities
- Average Price

### Key Fields
SKU · Product type · Supplier name · Shipping carriers · Transportation modes · Location · Customer demographics · Inspection results · Defect rates

## 🛠️ Requirements
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (latest version recommended).
- Access to the original data source if you want to refresh the data.

## 🚀 Usage
1. Download `Grande_Cosmetics.pbix`.
2. Open it with Power BI Desktop.
3. From the **Home** page, click **Refresh** to update the data (if a source connection is available).
4. Navigate between the four pages using the in-report navigation buttons.

## 📌 Notes
- The report includes custom navigation (action buttons) and images as part of the design.
- Colors and theme are custom, not the Power BI default theme.

## 📷 Preview

### Overview
![Overview](./Grande_Cosmetics/overview.png)

### Map
![Map](./Grande_Cosmetics/map.png)

### Products
![Products](./Grande_Cosmetics/Products.png)

### Analysis
![Analysis](./Grande_Cosmetics/Analysis.png)

## Author
**Thomas Wagdy** — Data Analyst

- GitHub: [ThomasWagdy](https://github.com/ThomasWagdy)
- LinkedIn: [thomas-wagdy](https://www.linkedin.com/in/thomas-wagdy-2355653b3/)
