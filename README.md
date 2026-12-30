# Superstore Sales Analysis | Python EDA & Power BI

> A retail business intelligence case study focused on profitable growth, customer value, product economics, discount exposure, regional performance, and fulfillment.

![Python](https://img.shields.io/badge/Python-EDA-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Preparation-150458?logo=pandas&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-KPI%20Modeling-5A4FCF)

**Analysis period:** January 2014 – December 2017  
**Dataset:** United States Superstore transactions

---

## Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Executive Snapshot](#executive-snapshot)
- [Dataset](#dataset)
- [Python EDA Workflow](#python-eda-workflow)
- [Business Findings](#business-findings)
- [Power BI Dashboard](#power-bi-dashboard)
- [Data Model and DAX](#data-model-and-dax)
- [Recommendations](#recommendations)
- [Data Quality and KPI Reconciliation](#data-quality-and-kpi-reconciliation)
- [Tools and Reproducibility](#tools-and-reproducibility)
- [Repository Structure](#repository-structure)

## Project Overview

This project analyzes Superstore transactions to understand what drives revenue and profit, identify where the business loses money, and translate evidence into useful management questions.

The workflow combines **Python-based exploratory data analysis (EDA)** with a **four-page Power BI report**. Python is used to inspect and prepare the source data, engineer features, investigate product/customer/region/shipping/time patterns, and create customer quintiles. Power BI organizes the results into interactive business views.

The central principle is **profitable growth—not revenue growth alone**. High sales do not automatically mean high profit: product mix, discounting, customer economics, and fulfillment choices all influence the value retained by the business.

> **Important financial definition:** In the supplied source file, `Sales Price` and `Profit` are already order-line amounts. For source-based reporting, sum each once per line. Do not multiply either field by `Quantity` again.

## Business Problem

Sales can grow while profit remains weak when discounting, product mix, customer contribution, geography, or fulfillment economics are misaligned. The analysis addresses these questions:

- Which categories, sub-categories, products, customers, and regions generate the most profit?
- Which products or areas lose money despite meaningful sales?
- How are discount levels associated with line-level profit and margin?
- What does the shipping mix and delivery lead time look like?
- How do sales change over time, and how important is Q4 demand?
- Do the highest-sales customers also contribute the most profit?

The analysis provides evidence for management review. Observational relationships are not treated as proof of causation.

## Executive Snapshot

The figures below use the **source-based financial basis**: the raw CSV after removal of 18 repeated order-line records, while retaining the 668 observations flagged by the notebook's 3×IQR rule.

| KPI | Result |
|---|---:|
| Original source rows | 10,014 |
| Rows after content de-duplication | 9,996 |
| Distinct orders | 5,009 |
| Distinct customers | 793 |
| Distinct products | 1,862 |
| Source-based sales | **$2,297,015.26** |
| Source-based profit | **$286,431.36** |
| Overall profit margin | **12.47%** |
| Average order value | **$458.58** |
| Q4 sales | **$878,077.56** |
| Q4 share of sales | **38.23%** |

### Executive findings

| Area | Evidence | Interpretation |
|---|---|---|
| Category leadership | Technology: **$836.4K sales**, **$145.5K profit**, **17.39% margin**. | Technology led the categories in sales and profit. |
| Furniture margin | Furniture: **$741.7K sales**, **$18.5K profit**, **2.49% margin**. | Revenue scale did not translate into comparable profit; review product mix and discount exposure. |
| Regional performance | West: approximately **$725.7K sales**, **$108.4K profit**, **14.94% margin**. Central had the weakest regional margin at approximately **7.9%**. | West was strongest in the submitted summary; Central warrants investigation. |
| Deep discounts | Discounts ≥30%: **1,392 lines**, **$362.45K sales**, **-$135.36K profit**, approximately **-37.35% margin**. | High-discount lines were loss-making in aggregate in this sample; this is not proof of causation. |
| Product economics | Canon imageCLASS 2200 Advanced Copier: **$25,199.93 profit**. Cubify CubeX 3D Printer Double Head Print: **-$8,879.97 profit**. | Investigate realized price, discount, product cost, and fulfillment economics together. |
| Fulfillment | Average order-to-ship duration: **3.96 days**; 3,391 Standard, 1,366 Urgent, and 252 Immediate orders. | Approximately one-third of orders were classified as Urgent or Immediate. |
| Seasonality | Q4 contributed **38.23%** of four-year sales. | Plan inventory, staffing, campaigns, and fulfillment around Q4 demand. |

### Annual sales trend

| Year | Sales | YoY sales change |
|---|---:|---:|
| 2014 | $484.1K | — |
| 2015 | $470.5K | -2.83% |
| 2016 | $608.5K | +29.34% |
| 2017 | $733.9K | +20.62% |

Annual figures use the year encoded in `Order ID` to address the order-date year inconsistencies identified in the cleaning workflow. Values are rounded for display.

## Dataset

The original CSV contains **10,014 rows and 21 columns**. Each record represents an order line.

| Column | Description |
|---|---|
| `Row ID` | Source row identifier; three repeated Row ID conflicts remain for source review. |
| `Order ID` | Order identifier containing the order year. |
| `Order Date` | Date the order was placed. |
| `Ship Date` | Date the order was shipped. |
| `Ship Mode` | Shipping service used. |
| `Customer ID` | Customer identifier for customer-level aggregation. |
| `Customer Name` | Original name in raw source; removed from processed output. |
| `Segment` | Customer market segment. |
| `Country` | Country associated with the transaction. |
| `City` | City associated with the transaction. |
| `State` | State name, standardized during preparation. |
| `Postal Code` | Postal code retained as five-character text. |
| `Region` | Geographic sales region. |
| `Product ID` | Product identifier. |
| `Category` | Product category. |
| `Sub-Category` | Product sub-category. |
| `Product Name` | Product description. |
| `Sales Price` | Source order-line sales amount after discount; already a line-level amount. |
| `Quantity` | Units sold on the order line. |
| `Discount` | Discount rate applied to the line. |
| `Profit` | Source order-line profit amount; already a line-level amount. |

### Processed workbook

The submitted Excel workbook contains:

- `Cleaned_Sales_Data` — **9,328 rows × 34 columns**.
- `Customer_Quintiles` — **792 customer-level records × 8 columns**.

The 9,328-row export reflects the notebook's outlier-removal step. It is a different population from the 9,996-row de-duplicated source used for the source-based executive financial scorecard. See [Data Quality and KPI Reconciliation](#data-quality-and-kpi-reconciliation).

## Python EDA Workflow

### 1. Load and profile

- Loaded the CSV into a Pandas DataFrame.
- Inspected sample rows, dimensions, column names, data types, summary statistics, unique values, and missing-value counts.
- Reviewed categorical distributions and checked dates, category values, duplicates, and missing fields.

### 2. Duplicate handling

- Identified repeated order-line content and removed **18 duplicates**, reducing the source from 10,014 to **9,996 rows**.
- The repeated content affected **13 distinct Order IDs** in the raw CSV check.
- Three repeated `Row ID` conflicts remain and require source-level investigation.

### 3. Date validation

- Parsed `Order Date` and `Ship Date` as datetime values.
- Compared the year embedded in `Order ID` with the year in `Order Date`.
- Identified **40 rows across 16 orders** with mismatched years and corrected the order-date year using the Order ID as reference.
- Identified **7 rows across 5 orders** where ship date preceded the corrected order date; treated these as year-end rollover cases.
- Calculated `Days to Ship` from corrected dates.

### 4. Missing-value treatment

**Ship Mode — 98 missing rows across 29 orders**

- Calculated `Days to Ship`.
- Assigned `Same Day` for 0 days (**33 rows**).
- Assigned `Standard Class` for 7 days (**65 rows**).
- Included a mode-by-duration fallback for any remaining missing values.

**Quantity — 18 missing rows across 17 orders**

- Used median observed net unit price for matching Product ID and Discount combinations to estimate quantity where a comparable observation was available.
- Used the sub-category median quantity as a fallback.
- Converted the completed quantity field to integer.

Imputed values are estimates, not original observations. In an audit-grade workflow they should be flagged separately.

### 5. Privacy and geographic standardization

- Created `Customer Name Masked` from customer initials (for example, `Claire Gute` → `CG`).
- Removed the original `Customer Name` field from the processed dataset.
- Converted `Postal Code` to text and padded values to five characters; **449 rows** required a leading zero.
- Normalized state strings and mapped abbreviations to canonical state names where applicable.

### 6. Data type validation

- Parsed order and ship dates as datetime values.
- Converted `Quantity` to integer and `Sales Price` to float.
- Preserved postal codes as text to retain leading zeroes.

### 7. Feature engineering

| Feature | Purpose / submitted implementation |
|---|---|
| `Days to Ship` | Calendar-day difference between Ship Date and Order Date. |
| `Shipping Urgency` | Immediate = 0 days; Urgent = 1–3 days; Standard = more than 3 days. |
| `Original Price` | Estimated pre-discount line amount: Sales Price ÷ (1 − Discount), where applicable. |
| `Total Sales` | Notebook implementation: `Sales Price × Quantity`. This is not source-based sales because Sales Price is already a line amount. |
| `Total Profit` | Notebook implementation: `Profit × Quantity`. This is not source-based profit because Profit is already a line amount. |
| `Discount Price` | Estimated discount amount based on Original Price × Discount. |
| `Total Discount` | Notebook implementation: Discount Price × Quantity; quantity is applied again to a line-level derived amount. |
| `Days Since Last Order` | Difference between consecutive order dates after sorting by customer; same-day order lines can have zero-day gaps. |
| Customer totals | Aggregated sales, quantity, and discount fields using the notebook's engineered measures. |
| Customer quintiles | Five groups (Q1–Q5) based on customer sales and profit summaries. |

The feature descriptions above preserve the submitted notebook logic. The quantity-multiplied financial fields need correction before use as source-based KPIs.

### 8. Outlier detection

A reusable `remove_outliers()` function applies the **3 × IQR rule** to `Sales Price`.

| Statistic | Value |
|---|---:|
| Q1 | $17.235 |
| Q3 | $209.94 |
| IQR | $192.705 |
| Lower bound | -$560.88 |
| Upper bound | $788.055 |
| Flagged rows | 668 |
| Distinct orders affected | 617 |

The notebook removes flagged rows before exporting the processed workbook. The executive review states that these observations represent a material share of sales and profit and should be retained for financial reporting pending record-level validity review. Legitimate large orders should not be deleted solely because they are statistical outliers.

### 9. Customer segmentation

- Aggregated customer-level sales, profit, order count, quantity, and average discount.
- Assigned five sales quintiles and five profit quintiles.
- Created customer-count, percentage-share, and profit-contribution cross-tabulations.
- Used the matrix to examine high-sales/high-profit customers and high-sales/low-profit customers.

Customer-level results remain exploratory until customer financial fields and dataset versions are aligned.

## Business Findings

### Category profitability

| Category | Sales | Profit | Margin |
|---|---:|---:|---:|
| Technology | $836.4K | $145.5K | 17.39% |
| Office Supplies | $718.9K | $122.5K | 17.04% |
| Furniture | $741.7K | $18.5K | 2.49% |

Technology led both sales and profit. Furniture generated comparable sales but a much lower margin. The source-based aggregation identified negative profit in Tables (**-$17,725.48**), Bookcases (**-$3,472.56**), and Supplies (**-$1,189.10**).

### Product profitability

- **Highest profit contributor:** Canon imageCLASS 2200 Advanced Copier — **$25,199.93**.
- **Largest product loss:** Cubify CubeX 3D Printer Double Head Print — **-$8,879.97**.

Product decisions should consider realized price, discount, costs, and fulfillment—not sales rank alone.

### Regional performance

The West generated approximately **$725.7K sales**, **$108.4K profit**, and **14.94% margin** in the source-based summary. Central had the weakest regional margin at approximately **7.9%**.

The executive review identifies Texas, Ohio, Pennsylvania, and Illinois as state-level loss areas. Exact state amounts differ between the presentation and direct aggregation of the raw source, so they should be reconciled before use as final state KPIs.

### Discount and profitability

For lines with a discount of at least 30%:

- **1,392 lines**
- **$362,452.30 sales**
- **-$135,364.00 profit**
- Approximately **-37.35% aggregate margin**

The executive review reports Pearson correlations of approximately **-0.219** between discount and line profit and **-0.862** between discount and line margin. These are observational relationships, not causal estimates. Product mix, costs, and order characteristics can also affect profitability.

### Shipping and fulfillment

| Shipping urgency | Orders |
|---|---:|
| Standard | 3,391 |
| Urgent | 1,366 |
| Immediate | 252 |
| **Total** | **5,009** |

Average order-to-ship duration was **3.96 days**. Urgent and Immediate orders together represented approximately **32.3%** of orders. These figures provide an operational baseline; they do not show that faster shipping necessarily increases profit.

### Time trends and seasonality

Annual sales increased from approximately **$470.5K in 2015** to **$733.9K in 2017**, following a 2.83% decline in 2015, growth of 29.34% in 2016, and growth of 20.62% in 2017.

Q4 contributed **$878.1K**, or **38.23%**, of four-year sales. This is relevant to inventory, staffing, campaign, and fulfillment planning.

### Customer value segmentation

The submitted notebook/dashboard reports **82** customers in the Q5-sales/Q5-profit group and **66** in the combined Q4/Q5-sales and Q1-profit groups. The executive presentation reports **105** and **51** for the corresponding groups. Because the quintiles use quantity-multiplied financial fields and the files do not share one fully reconciled customer population, these results are exploratory rather than validated customer KPIs.

## Power BI Dashboard

The PBIX contains four report pages with slicers for dimensions including segment, region, category, date, and year.

### Page 1 — Executive Overview & Product Profitability

- Sales, profit, margin, order count, and active customer KPIs.
- Top profitable and loss-making products.
- Product revenue-versus-profit dispersion.
- Category and sub-category revenue/profitability breakdown.

![Executive overview](Assets/Dashboard/Executive%20Overview.webp.png)

### Page 2 — Customer Value Segmentation & Fulfillment Operations

- VIP Champion and Margin Eroding Whales counts.
- Average days to ship and expedited-order share.
- Order distribution by shipping urgency.
- Shipping lead time versus order volume and profit margin.
- Customer sales-quintile versus profit-quintile matrix.
- Category and customer-segment profitability table.

![Customer and fulfillment](Assets/Dashboard/Customer%20and%20fulfillment.webp.png)

### Page 3 — Regional Profitability & Discount Impact

- Total discount value, average discount, average order value, and average profit per order.
- State-level revenue and profitability map.
- Product revenue versus profit/discount dispersion.
- State profitability leaderboard.
- Original versus discounted price by sub-category.

![Regional and pricing](Assets/Dashboard/Regional%20and%20Pricing.webp.png)

### Page 4 — Temporal Trends, Seasonality & Year-over-Year Growth

- Latest-year sales and profit, with YoY growth.
- Monthly sales and profit trajectory.
- Monthly order volume and seasonal demand peaks.
- Annual sales/profit performance.
- Customer reorder cadence and active-customer trend by quarter.

![Growth and seasonality](Assets/Dashboard/Growth%20and%20Seasonality.webp.png)

## Data Model and DAX

### Model tables

| Table | Role |
|---|---|
| `Cleaned_Sales_Data` | Transaction-level fact table. |
| `Customer_Quintiles` | Customer-level aggregation and segmentation. |
| `Dim_Date` | Calendar table with Date, Month Name, Month Number, Quarter, and Year. |

The supplied model diagram shows one-to-many relationships from the customer summary to the sales fact table on Customer ID, and from the date dimension to the sales table on the date key.

### Model diagram

![Power BI data model](Assets/Dashboard/Power%20BI%20Data%20Model.webp.png)

### DAX measure groups

The accompanying [DAX Measures and KPIs document](Power%20BI/DAX_Measures_and_KPIs.md) groups measures into:

- **Financial and volume:** Total Sales, Total Profit, Profit Margin %, Order Count, Line Item Count, Total Quantity, Average Order Value, Average Profit per Order, Total Discount Value.
- **Product and pricing:** Average Discount %, average discounted/original price, average unit discount amount, product profit rank, and product loss rank.
- **Shipping and regional:** Average Days to Ship, Immediate/Urgent/Standard Orders, Expedited Order Share %, and % of Regional Orders.
- **Customer segmentation:** Active Customer Count, average sales/profit per customer, VIP Champions Count, Margin Eroding Whales Count, and average days between orders.
- **Time intelligence:** Latest Year Sales/Profit, prior-year measures, and YoY Sales/Profit/Order Growth.

The DAX measures that sum the quantity-multiplied `Total Sales` and `Total Profit` fields inherit the calculation issue described below.

## Recommendations

1. **Reconcile the financial model first.** Use source `Sales Price` and `Profit` once per order line, then rebuild margin, AOV, average profit per order, product rankings, category, and regional measures.
2. **Introduce discount guardrails.** Review discount tiers at and above 30%, check margin before approving exceptions, and monitor profitability by product and sub-category.
3. **Investigate loss-making products.** Review Tables, Bookcases, Supplies, and named loss-making products using realized price, discount, cost, and fulfillment data.
4. **Rebuild customer contribution.** Recalculate customer financial totals from a single deduplicated dataset version before rerunning quintiles.
5. **Investigate weaker geographies.** Examine Central-region margin and state-level loss patterns through product mix, promotion intensity, and local delivery economics.
6. **Plan for Q4.** Use the 38.23% Q4 sales share to inform inventory, staffing, campaigns, and fulfillment capacity.
7. **Monitor delivery in context.** Track shipping duration and urgency alongside order mix, customer expectations, and profitability.

## Data Quality and KPI Reconciliation

The notebook, processed workbook, Power BI report, and executive presentation do not all use the same financial logic and dataset version. These limitations are stated explicitly so that inconsistent metrics are not presented as directly comparable.

### 1. Source financial amounts vs. engineered totals

The source data defines `Sales Price` and `Profit` as order-line values. The notebook currently calculates:

```python
Total Sales = Sales Price * Quantity
Total Profit = Profit * Quantity
Total Discount = Discount Price * Quantity
```

These formulas multiply line-level financial amounts by quantity again. DAX then sums the engineered fields, which explains why the current dashboard displays approximately **$4.72M sales** and **$535K profit**.

The source-based totals after content de-duplication are **$2,297,015.26 sales** and **$286,431.36 profit**, with a **12.47% margin**. These sum source financial values once per line and form the basis of the executive financial summary in this README.

### 2. Outlier filtering changes the exported population

The notebook's 3×IQR function removes **668 rows**, producing the **9,328-row** Excel export. The executive review says the flagged values represent a material share of sales and profit and should be retained for financial reporting pending validity review.

- **9,328 rows:** notebook export after outlier removal.
- **9,996 rows:** content-deduplicated source with flagged observations retained.
- **Executive financial snapshot:** based on the 9,996-row population.

Legitimate large transactions should not be excluded from financial reporting solely because they are statistical outliers.

### 3. Customer summaries and quintiles are not aligned

The workbook's `Customer_Total_*` fields are created before outlier removal, while the separate `Customer_Quintiles` summary is created after outlier filtering. The quintile summary also uses quantity-multiplied financial fields.

The submitted dashboard shows **82 VIP Champions** and **66 Margin Eroding Whales**, while the executive presentation reports **105** and **51** for comparable groups. These should not be treated as final validated KPIs until the financial definitions and customer population are aligned.

### 4. Remaining source audit items

- Three repeated `Row ID` conflicts remain after content de-duplication.
- Imputed Ship Mode and Quantity values should be identifiable as estimates, not original observations.
- Some state-level figures differ between the executive presentation and direct aggregation of the raw CSV; exact state amounts require reconciliation.
- Discount correlations are observational and should not be interpreted as causal effects.
- The raw CSV includes original customer names. Confirm redistribution rights and privacy suitability before publishing it publicly.

**Interpretation:** The project demonstrates an end-to-end analytical workflow and a multi-page BI report. Source-based findings are kept separate from unreconciled dashboard values so readers can distinguish the financial basis from issues that still require alignment.

## Tools and Reproducibility

| Tool | Role |
|---|---|
| Python | Data preparation, validation, feature engineering, and EDA. |
| Pandas | DataFrame operations, cleaning, aggregation, and customer segmentation. |
| NumPy | Numerical and conditional operations. |
| Matplotlib | Analytical visualizations. |
| Seaborn | Distribution plots, boxplots, and quintile heatmaps. |
| Power BI | Interactive report and data model. |
| DAX | KPI, ranking, customer, and time-intelligence measures. |
| Excel | Cleaned data handoff workbook. |

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### Run the notebook

1. Clone or download this repository.
2. Open the notebook in Jupyter.
3. Ensure the raw CSV is available at the path expected by the notebook. The submitted notebook reads `superstore_eda.csv` from its working directory; when running it from `Notebook/`, update the path to `../Data/Raw/superstore_eda.csv`.
4. Run the notebook cells in order.
5. The notebook exports `superstore_cleaned_powerbi.xlsx` with `Cleaned_Sales_Data` and `Customer_Quintiles` worksheets.

Open the PBIX file in Power BI Desktop to explore the report. DAX definitions are documented in `Power BI/DAX_Measures_and_KPIs.md`.

## Repository Structure

```text
superstore-sales-analysis-python-power-bi/
├── README.md
├── Assets/
│   └── Dashboard/
│       ├── Executive Overview.webp.png
│       ├── Customer and fulfillment.webp.png
│       ├── Regional and Pricing.webp.png
│       ├── Growth and Seasonality.webp.png
│       └── Power BI Data Model.webp.png
├── Data/
│   ├── Raw/
│   │   └── superstore_eda.csv
│   └── Processed/
│       └── superstore_cleaned_powerbi.xlsx
├── Notebook/
│   └── EDA SuperStore Sales Analysis.ipynb
├── Power BI/
│   ├── SuperStore_Sales_Dashboard.pbix
│   └── DAX_Measures_and_KPIs.md
└── Presentation/
    └── Superstore_Sales_Executive_Review.pptx
```

**Privacy note:** The raw CSV contains original customer names. Publish it only if redistribution is permitted and the data is appropriate for public sharing. The processed workbook removes the original name and retains masked initials.

---

## Conclusion

This case study connects transaction-level data preparation with commercial analysis and interactive reporting. The strongest business signals are Technology's category leadership, Furniture's thin margin, loss-making deep-discount lines, and Q4's concentration of demand.

The next analytical priority is to align the notebook's financial feature engineering, cleaned workbook, customer summaries, DAX measures, dashboard KPIs, and executive presentation on one consistent source-level financial definition and one documented outlier policy.

**The objective is not simply to report what sold—it is to understand what created sustainable profit.**
