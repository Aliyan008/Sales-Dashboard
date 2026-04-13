# Sales Performance Dashboard Analysis

An interactive sales dashboard built with **Power BI** as part of a Hackathon project. The dashboard provides a comprehensive overview of sales performance across customers, regions, and time periods.

![Sales Performance Dashboard](dashboard.png)

## 🔗 Live Dashboard
👉 [View Live on Power BI](https://app.powerbi.com/links/Tiy3VGAxU9?ctid=241ce7ee-5cbe-4736-aac4-fd9ff3cc1dd1&pbi_source=linkShare)

---

## 📊 Key Metrics

| KPI | Value |
|-----|-------|
| Total Sales | 56.08M |
| Total Orders | 5.2K |
| Total Quantity | 76K |
| Avg Order Value | 10.79K |

---

## 📈 Dashboard Features

- **Sales Revenue by Month** — Horizontal bar chart showing monthly revenue trends, sorted from highest to lowest
- **Top 10 Customers** — Ranked bar chart showing highest value customers by total sales
- **Sales by Year** — Donut chart breaking down revenue across 2001, 2002, and 2003
- **Sales by Country** — Bubble map showing geographic distribution of sales globally
- **Customer Sales Table** — Detailed table with customer name, ID, and individual sales figures
- **Interactive Slicers** — Filter the entire dashboard by Month, City, and Country

---

## 🛠️ Tools Used

- Power BI Desktop
- DAX (Data Analysis Expressions) for custom measures
- Data modeling with relationships across multiple tables

## 📐 Data Model

The dashboard is built on a relational data model with the following tables:

- `Sales_SalesOrderHeader` — Order-level sales data
- `Sales_SalesOrderDetail` — Line-item detail per order
- `Sales_Customer` — Customer information
- `Person_Address` — Address and location data
- `Person_StateProvince` — State and country mapping
- `Production_Product` — Product catalog
- `Production_ProductSubcategory` — Product category hierarchy

---

## 📁 Files

| File | Description |
|------|-------------|
| `dashboard.png` | Screenshot of the dashboard |
| `dashboard.pdf` | Exported PDF version |
| `Sales Performance Dashboard.pbix` | Power BI source file |

---

## 👤 Author

**Aliyan Azam**  
Full Stack Developer & Data Analyst  
Karachi, Pakistan
