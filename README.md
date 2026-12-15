
[README (2).md](https://github.com/user-attachments/files/36380268/README.2.md)
# NileMart Sales Data Warehouse

An end-to-end data project on a retail training database: **explore and clean** the source data, **model** a star-schema warehouse in SQL Server, **load** it with an **SSIS ETL** package, **validate** it against the source, and **analyze** it in a **Power BI** report.

> Practice project built on a training database (`NileMartTraining`). Built solo.

![Sales Overview](images/01_sales_overview.png)

## Tech stack

SQL Server · T-SQL · SSIS (SQL Server Integration Services) · Star-schema modeling · Power BI · DAX

## Project at a glance

| | |
|---|---|
| Source database | `NileMartTraining` |
| Warehouse | `NileMartDW` (1 fact table + 7 dimensions) |
| Fact table | `FactSales`: 27,635 order lines, 10,959 completed orders (2022-2025) |
| ETL | 1 SSIS package, 8 data flows, staging-table pattern |
| Report | 5-page Power BI report with DAX measures |

## Architecture

```mermaid
flowchart LR
    A[(NileMartTraining<br/>source DB)] -->|SSIS data flows| B[Stg_* staging tables]
    B -->|T-SQL loads| C[(NileMartDW<br/>star schema)]
    C --> D[Power BI report]
```

## Data model

`FactSales` has one row per order line of a **Completed** order. `DimCategory` hangs off `DimProduct` and provides the category hierarchy.

```mermaid
erDiagram
    FactSales }o--|| DimDate : DateKey
    FactSales }o--|| DimProduct : ProductID
    FactSales }o--|| DimCustomer : CustomerID
    FactSales }o--|| DimStore : StoreID
    FactSales }o--|| DimPaymentMethod : PaymentMethodID
    FactSales }o--|| DimEmployee : EmployeeKey
    DimProduct }o--|| DimCategory : CategoryID
```

| Table | Rows (in Power BI model) |
|---|---|
| FactSales | 27,635 |
| DimCustomer | 2,525 |
| DimProduct | 300 |
| DimCategory | 23 |
| DimStore | 15 |
| DimEmployee | 60 |
| DimPaymentMethod | 5 |
| DimDate | 1,446 |

## Repository structure

```
NileMart-Sales-Data-Warehouse/
├── sql/
│   ├── 01_Data_Exploration.sql
│   ├── 02_Data_Cleaning.sql
│   ├── 03_Sales_Analysis.sql
│   ├── 04_DW_Build.sql
│   ├── 05_DW_Validation.sql
│   └── 07_Load_DimCategory.sql
├── ssis/                 # SSIS project (Package.dtsx)
├── powerbi/
│   ├── NileMart.pbix
│   └── dax_measures.md
├── images/               # screenshots
└── README.md
```

## 1. SQL scripts

Run in order (see *How to run*).

| Script | Purpose |
|---|---|
| `01_Data_Exploration.sql` | Read-only review of tables, columns, row counts and data-quality issues (NULLs, orders without an employee) |
| `02_Data_Cleaning.sql` | NULL replacement, name cleanup, duplicate-customer detection |
| `03_Sales_Analysis.sql` | Sales by store and year (Completed orders only) and a reusable product-sales view, using JOINs, CTEs and window functions |
| `04_DW_Build.sql` | Creates the warehouse tables with primary and foreign keys |
| `05_DW_Validation.sql` | Checks completeness, that the warehouse sales total matches the source, and that relationships are correct |
| `07_Load_DimCategory.sql` | Loads `DimCategory` |

## 2. SSIS ETL

The package `Package.dtsx` loads `NileMartDW` from `NileMartTraining` through staging tables. Every table follows the same three steps:

```
SQL_Clear_Stg_<Table>  ->  DFT_Load_<Table>  ->  SQL_Load_<Table>
   TRUNCATE staging        source -> staging       staging -> warehouse
```

**8 tables x 3 tasks = 24 tasks** (7 dimensions + `FactSales`).

| Table | Source logic in the data flow |
|---|---|
| DimDate | Generated with a recursive CTE from the min to max `OrderDate` in `Orders` |
| DimProduct | `Products` joined to `Suppliers` to bring in `SupplierName` |
| DimStore | `IsOnline` flag derived from `StoreType = 'Online'` |
| DimCustomer, DimEmployee, DimCategory, DimPaymentMethod | Direct copy from the source tables |
| FactSales | `OrderItems` joined to `Orders`, filtered to `OrderStatus = 'Completed'` |

**Load logic**
- **Dimensions:** insert-only. New keys are added with `WHERE NOT EXISTS`; existing rows are not updated.
- **FactSales:** full reload inside a transaction (`XACT_ABORT ON`, `TRY/CATCH`, rollback on error). `DateKey` comes from an inner join to `DimDate`, and `EmployeeKey` from a left join to `DimEmployee`.

<!-- Add a screenshot of the SSIS control flow as images/06_ssis_control_flow.png, then uncomment: -->
<!-- ![SSIS control flow](images/06_ssis_control_flow.png) -->


## 3. Power BI report

A 5-page report on the warehouse (file: `powerbi/NileMart.pbix`).

### Sales Overview
KPI cards (total sales, quantity, orders, average order value), yearly and monthly trends, and sales by category, store type and payment method.
<img width="1920" height="1080" alt="Screenshot (190)" src="https://github.com/user-attachments/assets/dcfedec0-6ad2-407a-a325-6981a0faffbd" />

### Customer Analysis
Dynamic Top-N customers by sales (5 to 100, chosen with a slicer) and customer count by year.

<img width="1920" height="1080" alt="Screenshot (191)" src="https://github.com/user-attachments/assets/47cf6efb-0ebd-4712-aab6-5896d7485a06" />

### Market Basket Analysis
Three-product combinations scored by support, confidence and lift, with a recommendation tier for each.
<img width="1920" height="1080" alt="Screenshot (192)" src="https://github.com/user-attachments/assets/bb71562d-b6a6-42da-b35c-31cd178e34a3" />

### Sales Exploration
A decomposition tree that breaks the 831 co-purchased combinations down by marketing recommendation and then by product.

<img width="1920" height="1080" alt="Screenshot (193)" src="https://github.com/user-attachments/assets/fb7e5481-a3cb-4f71-92b7-ad5f4c4db02e" />

### September Sales Investigation
A category by month matrix with month-over-month change, filterable by year (shown for 2025).

<img width="1920" height="1080" alt="Screenshot (194)" src="https://github.com/user-attachments/assets/bf75c9af-e879-4c76-8a8a-b4baf49c5100" />

### Key DAX measures

`Total Sales`, `Total Quantity`, `Total Orders`, `Average Order Value`, `Sales Changes` (month-over-month), `Customer Rank`, dynamic Top-N (`Top N Customers Value`, `Show Top N Customers`), and the market basket measures (`Average / Median Lift`, `Average / Median Confidence`, `Average Orders Together`). Full list in [`powerbi/dax_measures.md`](powerbi/dax_measures.md).

### Market basket analysis

Built in DAX across the 300 products: every three-product combination (A + B -> C) is scored with

- **Support:** share of all orders containing all three products
- **Confidence:** probability of buying C given A and B were bought
- **Lift:** how much more likely C is bought with A and B than on its own

Of the 4,455,100 combinations evaluated, 831 occur together in at least one order. Those are graded by evidence level (58 Strong, 192 Moderate) and grouped into marketing recommendations: **16 Priority**, **122 Test** and **693 Low-priority** opportunities.

## Selected findings

- Total sales of $21.8M across 10,959 orders (average order value $1,991).
- Yearly sales: $0.91M (2022), $2.95M (2023), $6.46M (2024), $11.49M (2025).
- Top categories by sales: Gaming Laptops (23.7%), Business Laptops (18.2%), Furniture (13.1%), Cycling (12.3%).
- Physical stores account for 55.3% of sales and online for 44.7%.
- In 2025, September sales were $1.01M, down $106.5K (about 9.6%) from August. The biggest drops were Gaming Laptops (-$52.5K) and Business Laptops (-$27.6K).
- Market basket: average confidence 57.7% and median lift 67.9 across the 831 co-purchased combinations.

## How to run

1. Install SQL Server and SSMS. Make sure the `NileMartTraining` source database exists.
2. Run `sql/01` to `sql/05` in order (and `07_Load_DimCategory.sql`).
3. Open the project in `ssis/` with Visual Studio (SSIS extension), update the two connection managers (`NileMartTraining` and `NileMartDW`) to your server, and run `Package.dtsx`.
4. Open `powerbi/NileMart.pbix` in Power BI Desktop and refresh the data source to your `NileMartDW`.

## Known limitations and next steps

- Dimension loads are insert-only (no updates for changed rows or slowly changing dimensions).
- The SSIS fact load should run only after all dimension loads finish; add precedence constraints from the dimension loads to the fact chain.
- Add logging and error handling to the package, and schedule it with SQL Server Agent.

## Author

**Hossam Abdelaziz Ammar**: Data Analyst | Aspiring Data Engineer
[LinkedIn](https://www.linkedin.com/in/hossam-abdelazizammar) · [GitHub](https://github.com/HOSSAMMAR)
