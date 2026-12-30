# Superstore Sales Analysis | Python EDA & Power BI

> **Are Superstore's sales creating sustainable profit?** This project investigates where profit is earned, where it leaks, what may be driving the leakage, and what managers should review next.

![Python](https://img.shields.io/badge/Python-EDA-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Analysis-150458?logo=pandas&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-4%20Page%20Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-KPI%20Modeling-5A4FCF)

**Analysis period:** January 2014 – December 2017  
**Business domain:** United States retail / Superstore transactions  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI, DAX, Excel

---

## The Business Problem

Superstore has meaningful sales volume, but revenue alone does not explain whether the business is healthy. A product can sell well and still lose money. A large customer can generate high revenue but contribute weak or negative profit. A region can produce substantial sales while discounting erodes its margin.

**The business problem is to identify what drives sales and profit, locate the areas where profitability is being lost, and give managers evidence to decide where to protect, improve, investigate, or monitor performance.**

This analysis is designed to answer five connected management questions:

1. **Product economics:** Which products and categories create profit, and which products/sub-categories destroy it?
2. **Pricing discipline:** Are discounts associated with more demand, or are deep discounts leaving the business with negative profit?
3. **Customer value:** Are the highest-revenue customers also the most profitable customers?
4. **Market performance:** Which regions and states generate healthy margins, and where is profitability weaker?
5. **Operations and growth:** How do shipping urgency and seasonal demand affect the operating picture, and what should management plan for?

The analysis is descriptive and diagnostic. It identifies patterns and plausible drivers to investigate; it does not claim that a correlation proves causation or that every underlying cost is present in the dataset.

## Executive Snapshot

The source-based financial summary below uses the raw transaction file after removing **18 repeated content rows** while retaining observations flagged by the notebook's 3×IQR outlier rule. Source financial values are summed once per order line.

| Business KPI | Source-based result |
|---|---:|
| Original source rows | 10,014 |
| Rows after content de-duplication | 9,996 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Unique products | 1,862 |
| **Sales** | **$2,297,015** |
| **Profit** | **$286,431** |
| **Overall profit margin** | **12.47%** |
| Average order value | $458.58 |
| Q4 sales | $878,078 |
| Q4 share of annual-period sales | 38.2% |

### What management should take away

- **Technology is the strongest category contributor** in the source-based analysis, generating approximately $145.5K profit at a 17.39% margin.
- **Furniture is a margin problem, not a sales-volume problem.** It generated approximately $741.7K sales but only $18.5K profit, a 2.49% margin.
- **Deep-discount lines are loss-making in aggregate.** Lines discounted by 30% or more generated approximately $362.5K sales but -$135.4K profit.
- **The Central region has a much weaker margin than the West.** Its higher average discount exposure is a strong diagnostic signal to investigate.
- **High sales do not guarantee high customer profit.** The customer quintile analysis identifies a group of large-revenue accounts in the bottom profit quintile; those results need financial recalibration before account-level decisions.
- **Demand is concentrated in Q4.** Approximately 38.2% of sales occurred in the fourth quarter, which matters for inventory and fulfillment planning.

---

## Business Insights → Why It May Be Happening → What Management Should Do

The table below is the core of the project: it connects an observed result to a plausible explanation, a practical action, and a metric management can monitor. Explanations are framed as hypotheses where the dataset does not establish causality.

| Business issue | Evidence from the analysis | Why it may be happening | Recommended management action | What to monitor |
|---|---|---|---|---|
| **Furniture converts sales into very little profit** | Furniture: **$741.7K sales**, **$18.5K profit**, **2.49% margin**. Tables lost **$17.7K** and Bookcases lost **$3.5K**. | Tables and Bookcases are loss-making sub-categories. Furniture also has a higher average discount (about **17.4%**) than Technology (about **13.2%**). The combination of product mix and discount exposure is consistent with margin pressure. | Review pricing, discount levels, and product-level contribution for Tables and Bookcases. Set minimum margin thresholds for discretionary discounts. Review assortment and supplier costs before deciding to discontinue products. | Profit margin by sub-category, discount band, product, and order line. |
| **Deep discounting is associated with negative profit** | The executive analysis identifies **1,392 lines** with discounts ≥30%, generating **$362.5K sales** and **-$135.4K profit** (about **-37.3% margin**). The discount/profit correlation is negative. | At high discount levels, the remaining selling price may be insufficient to cover the economics of the product/order. Product mix and cost differences may also explain part of the relationship. | Introduce discount guardrails: require margin checks for discounts ≥30%, route exceptions for approval, and evaluate promotions on incremental profit rather than sales lift alone. | Profit and margin by discount tier; share of lines below zero profit; promotion-level incremental profit. |
| **Regional sales are not equally profitable** | West: about **$725.7K sales**, **$108.4K profit**, **14.94% margin**. Central: about **$501.2K sales**, **$39.7K profit**, **7.92% margin**. | Central's average discount is about **24.0%**, compared with **10.9%** in the West. About **27.7%** of Central lines have discounts ≥30%, versus **3.7%** in the West. This co-occurrence suggests discount exposure may be one contributor; category mix and local economics also need checking. | Compare discount policies and product mix across regions. Audit the most loss-making states—especially Texas, Ohio, Pennsylvania, and Illinois—and review local promotions before changing market investment. | Regional/state margin, discount mix, category mix, and profit per order. |
| **Some large-revenue customers may be low-profit accounts** | In the notebook's customer grid, **159 customers** are in the top sales quintile; **82** are also in the top profit quintile. **66** customers in the Q4/Q5 sales groups fall in the bottom profit quintile, with a combined notebook-calculated loss of approximately **$101.4K**. | High order value may be accompanied by high discounts, low-margin product mix, or costly order patterns. The submitted customer metrics use the notebook's quantity-multiplied financial features, so this is a **provisional signal**, not a validated customer loss figure. | Recalculate customer revenue and profit from source line-level values. Then conduct account-level reviews of high-sales/low-profit customers: inspect discounts, product mix, order frequency, and service requirements before renegotiating terms. | Customer contribution after corrected financial calculations, customer margin, discount rate, and repeat-order behavior. |
| **Some products create disproportionate profit or loss** | Canon imageCLASS 2200 Advanced Copier generated approximately **$25.2K profit**. Cubify CubeX 3D Printer Double Head Print generated approximately **-$8.9K**. Tables is the largest loss-making sub-category. | Product economics vary substantially. Discounting, sales price, product cost, and sub-category mix are possible drivers; the dataset does not include a separate full cost breakdown to isolate each cause. | Protect availability and visibility of strong contributors. Review the loss-making products' realized prices, discount rules, costs, and return/fulfillment context before making assortment decisions. | Product profit, product margin, discount rate, and sales contribution. |
| **Demand is seasonal and concentrated late in the year** | Q4 generated approximately **$878.1K**, or **38.2%** of four-year sales. Annual sales grew about **29.3% in 2016** and **20.6% in 2017**, following a small decline in 2015. | The data shows a recurring concentration in Q4. It does not identify the exact causes—such as promotions, holidays, or customer purchasing cycles—so those should be tested against campaign and inventory records. | Use historical Q4 demand to guide inventory, staffing, replenishment, and fulfillment capacity. Plan category-level forecasts rather than relying only on total sales. | Quarterly sales, monthly run rate, stock availability, lost sales, and fulfillment lead time. |
| **Expedited orders are a meaningful part of fulfillment** | Average order-to-ship duration is **3.96 days**. The urgency classification shows **1,366 Urgent** and **252 Immediate** orders out of 5,009 (about **32.3%** combined). | A material share of orders is classified as expedited, but this dataset does not contain a complete shipping-cost field or customer satisfaction measure to establish whether faster service is economically worthwhile. | Review expedited order patterns by customer, region, and product. Pair shipping speed with actual freight/fulfillment cost and service outcomes before changing shipping policies. | Days to ship, expedited share, shipping cost per order, on-time delivery, and customer service outcomes. |

### Important interpretation

The project does **not** conclude that discounts alone caused every loss, that expedited shipping caused low profit, or that a product should automatically be discontinued. It identifies where performance is weak and which additional operational or cost evidence management should inspect before acting.

---

## What Each Power BI Dashboard Answers

The report is organized around four management decisions. Each page has a distinct business question rather than being just a collection of charts.

### Page 1 — Executive Overview & Product Profitability

**Business question: Are we converting sales into profit, and which products create or destroy value?**

![Executive Overview](Assets/Dashboard/Executive%20Overview.webp.png)

**What this page examines**
- Overall sales, profit, profit margin, distinct orders, and active customers.
- Top profitable and loss-making products.
- Product-level sales versus profit dispersion.
- Category and sub-category revenue and margin contribution.

**Business insight**

Technology leads category profitability, while Furniture produces substantial sales with a much thinner margin. Product-level ranking highlights high contributors such as Canon imageCLASS 2200 Advanced Copier and loss-making products such as Cubify CubeX 3D Printer Double Head Print. Tables and Bookcases are important sub-category loss areas.

**Why this matters**

A revenue-only view can make a product or category look successful even when its contribution to profit is weak or negative. Profitability has to be examined alongside sales.

**Management action**

Protect profitable product demand, investigate negative-profit products, and review Furniture's sub-category mix, discounts, and pricing. Use product margin—not sales rank alone—to guide pricing and assortment discussions.

**Decision supported:** Where should the business protect contribution, and which products need a pricing or product-economics review?

> **KPI validation note:** The current PBIX executive cards use the notebook's quantity-multiplied Total Sales and Total Profit fields. Their displayed totals are not aligned with source-based financial totals; see [KPI and Data Quality Validation](#kpi-and-data-quality-validation).

### Page 2 — Customer Value Segmentation & Fulfillment Operations

**Business question: Which customers generate profitable value, and what does the fulfillment workload look like?**

![Customer and Fulfillment](Assets/Dashboard/Customer%20and%20fulfillment.webp.png)

**What this page examines**
- VIP Champions and Margin Eroding Whales.
- Customer sales-quintile versus profit-quintile matrix.
- Average days to ship and expedited-order share.
- Order volume by Immediate, Urgent, and Standard shipping urgency.
- Shipping lead time against order volume and profit margin.

**Business insight**

The customer quintile grid separates high-sales/high-profit customers from high-sales/low-profit customers. In the notebook output, 82 of 159 Q5 sales customers also fall in Q5 profit; 66 customers in Q4/Q5 sales fall in the bottom profit quintile. The page also shows that about 32.3% of orders are classified as Urgent or Immediate and average order-to-ship time is 3.96 days.

**Why this matters**

Customer revenue and customer contribution are different measures. At the same time, expedited shipping is an operational choice whose commercial value cannot be judged from delivery time alone.

**Management action**

After recalculating customer financials correctly, review high-sales/low-profit accounts for discounting, product mix, order cadence, and service requirements. For fulfillment, compare speed with actual shipping cost and service outcomes before changing the shipping offer.

**Decision supported:** Which customer relationships should be protected or reviewed, and where should operations investigate expedited fulfillment?

> Customer quintile counts and profit amounts are provisional because the current customer features use quantity-multiplied line financials and the submitted presentation contains different customer counts. Do not use these figures as final account-level targets until reconciled.

### Page 3 — Regional Profitability & Discount Impact

**Business question: Where are sales strong but margins weak, and how much discount exposure is associated with the losses?**

![Regional and Pricing](Assets/Dashboard/Regional%20and%20Pricing.webp.png)

**What this page examines**
- Total discount value and average discount rate.
- Average order value and average profit per order.
- State-level sales and profitability map.
- State profitability and discount-exposure leaderboard.
- Product revenue versus profit/discount dispersion.
- Original versus discounted price by sub-category.

**Business insight**

The West has a stronger source-based margin (about 14.94%) than Central (about 7.92%). Central also has higher average discount exposure (about 24.0% versus 10.9% in the West), and a larger share of its order lines receive discounts of 30% or more. At the overall level, the ≥30% discount group is loss-making in aggregate.

**Why this matters**

The regional comparison suggests that discounting and market/product mix deserve investigation together. A region's weak margin may not be fixed by increasing sales if the additional sales are generated through unprofitable discounts or a weaker product mix.

**Management action**

Review discount authorization by region, compare like-for-like products across regions, and investigate the loss-making state watchlist (Texas, Ohio, Pennsylvania, and Illinois). Set margin floors and require approval for exceptions rather than imposing a blanket discount reduction without segment-level review.

**Decision supported:** Which markets and discount practices need a profitability investigation before additional promotional investment?

### Page 4 — Temporal Trends, Seasonality & Year-over-Year Growth

**Business question: When does demand occur, how is the business changing year to year, and what should the business prepare for?**

![Growth and Seasonality](Assets/Dashboard/Growth%20and%20Seasonality.webp.png)

**What this page examines**
- Latest-year sales and profit and their year-over-year growth.
- Monthly sales and profit trajectory.
- Monthly order volume and seasonal demand peaks.
- Annual sales and profit performance.
- Customer reorder cadence and active-customer trend by quarter.

**Business insight**

Sales grew strongly in 2016 and 2017 after a modest decline in 2015. Q4 accounts for approximately 38.2% of sales across the period, indicating meaningful seasonal concentration.

**Why this matters**

A large portion of annual demand occurs in one quarter. If inventory, labor, and fulfillment capacity are not aligned with that pattern, the business may face stockouts, delays, or avoidable operational pressure. The dataset shows the seasonal pattern, but campaign and inventory data would be needed to explain its exact cause.

**Management action**

Build category-level Q4 forecasts, plan inventory replenishment and staffing ahead of the seasonal peak, and monitor monthly sales against plan. Compare future Q4 performance with the historical demand profile.

**Decision supported:** When should the business prepare capacity and inventory, and is sales growth translating into profit growth?

---

## Python EDA and Data Preparation

Python was used to prepare and investigate the source data before it was loaded into Power BI.

| Workstream | What was done | Why it matters to the business analysis |
|---|---|---|
| Initial profiling | Reviewed dimensions, types, summary statistics, unique values, and null counts. | Establishes what the source contains and where data-quality risks exist. |
| Duplicate audit | Compared order-line contents and removed repeated records. | Prevents duplicate transactions from overstating sales and profit. |
| Date validation | Compared the year in Order ID with Order Date; reviewed invalid order/ship chronology and year-end rollover. | Prevents incorrect annual trends and negative shipping durations. |
| Missing-value treatment | Inferred missing Ship Mode using Days to Ship and imputed missing Quantity using matching product/discount unit-price information with a sub-category fallback. | Preserves records while documenting where values are estimated. |
| Customer masking | Created Customer Name Masked and removed the original Customer Name from the processed workbook. | Reduces unnecessary exposure of customer-identifying information in the analytical output. |
| Postal/state standardization | Padded postal codes to five-character text and standardized state names. | Supports consistent geographic grouping and mapping. |
| Feature engineering | Created shipping urgency, days to ship, original/discount price features, customer aggregates, and days since last order. | Enables operational, pricing, and customer-level exploration. |
| Outlier review | Applied a reusable 3×IQR function to Sales Price. | Flags unusual values for investigation; statistical extremes are not automatically errors. |
| Customer segmentation | Calculated customer sales/profit quintiles and cross-tabulated the two dimensions. | Separates high-revenue customers from high-profit customers. |

### Key data preparation results

- **98** missing Ship Mode rows were imputed: 33 with 0 shipping days were assigned Same Day; 65 with 7 shipping days were assigned Standard Class.
- **18** missing Quantity values were estimated using product/discount unit-price matching, with a sub-category median fallback.
- **40** order-date year mismatches across **16** orders were identified and corrected using the year embedded in Order ID.
- **7** year-end ship-date rollover rows were corrected to avoid negative shipping durations.
- **449** postal-code values were padded to five characters.
- **668** Sales Price observations were flagged by the 3×IQR rule and removed from the processed Excel export.

The processed workbook contains **Cleaned_Sales_Data** (9,328 rows × 34 columns) and **Customer_Quintiles** (792 customer records × 8 columns). The outlier-filtered export is not the same population used for the source-based financial scorecard.

---

## Data Model and DAX

The Power BI model contains three tables:

| Table | Role |
|---|---|
| Cleaned_Sales_Data | Transaction-level sales fact table. |
| Customer_Quintiles | Customer-level aggregation and sales/profit segmentation. |
| Dim_Date | Calendar dimension with Date, Month Name, Month Number, Quarter, and Year. |

The model uses one-to-many relationships from the customer summary and date dimension into the transaction-level sales table.

The supporting [DAX Measures and KPIs documentation](Power%20BI/DAX_Measures_and_KPIs.md) groups measures into:

- **Financial and volume KPIs:** Total Sales, Total Profit, Profit Margin, Order Count, Total Quantity, AOV, and Average Profit per Order.
- **Product and pricing:** Product Profit Rank, Product Loss Rank, Average Discount, Average Discounted Price, and Average Original Price.
- **Shipping and regional:** Average Days to Ship, Immediate/Urgent/Standard Orders, Expedited Order Share, and Regional Order Share.
- **Customer analysis:** Active Customer Count, VIP Champions, Margin Eroding Whales, and average days between orders.
- **Time intelligence:** Latest Year Sales/Profit, prior-year measures, and YoY growth.

---

## Management Action Plan

The recommended sequence is based on the findings and the current data-quality limitations.

| Priority | Action | Reason | Success measure |
|---|---|---|---|
| **1 — Immediate** | Reconcile financial definitions across Python, Excel, DAX, and Power BI. | Current dashboard sales/profit are overstated because line-level values are multiplied by Quantity again. | Source-to-dashboard sales and profit reconciliation. |
| **2 — Short term** | Create discount approval guardrails and margin floors. | The ≥30% discount group is loss-making in aggregate; Central also has materially higher discount exposure than West. | Profit margin and loss-making line share by discount tier and region. |
| **3 — Short term** | Review Furniture, especially Tables and Bookcases. | Furniture has a 2.49% margin, while those two sub-categories are loss-making. | Sub-category margin, discount rate, and product contribution. |
| **4 — Medium term** | Rebuild customer quintiles using corrected source-level financials, then review high-sales/low-profit accounts. | Current customer segmentation is directionally useful but its financial totals are affected by the quantity-multiplication issue. | Corrected customer profit, margin, and discount exposure. |
| **5 — Medium term** | Investigate Central and state-level weak performance. | Central has a 7.92% margin and a much higher average discount than the West. | Regional/state margin and like-for-like discount comparison. |
| **6 — Seasonal planning** | Prepare category-level inventory and staffing plans for Q4. | Q4 represents about 38.2% of period sales. | Forecast accuracy, stock availability, and delivery performance during Q4. |
| **7 — Operational review** | Assess expedited shipping with cost and service data. | About 32.3% of orders are Immediate/Urgent, but the current dataset does not quantify shipping cost or satisfaction. | Shipping cost per order, on-time delivery, and customer service outcomes. |

---

## KPI and Data Quality Validation

The notebook, processed workbook, Power BI report, and executive presentation do not all use the same financial logic and dataset version. This section makes the main limitations visible rather than presenting inconsistent figures as if they were comparable.

### 1. Financial calculation issue

The source file's **Sales Price** and **Profit** are already order-line amounts. The notebook currently creates:

~~~python
Total Sales = Sales Price * Quantity
Total Profit = Profit * Quantity
Total Discount = Discount Price * Quantity
~~~

This multiplies line-level financial values by Quantity a second time. The current Power BI cards consequently show approximately **$4.72M sales** and **$535K profit**.

The source-based totals after content de-duplication are approximately **$2.297M sales** and **$286.4K profit**, with a **12.47% margin**. These sum Sales Price and Profit once per line. The source-based values are used for the executive financial findings in this README.

### 2. Outlier policy and exported row count

The notebook removes 668 rows flagged by the 3×IQR function, producing the 9,328-row workbook. The executive review states that these observations make up a material share of sales and profit and should be retained for financial reporting pending validity review.

- **9,328 rows:** notebook export after outlier removal.
- **9,996 rows:** source after content de-duplication, with outliers retained.
- **Financial snapshot in this README:** uses the 9,996-row source-based population.

For financial reporting, a legitimate large order should not be removed just because it is statistically unusual.

### 3. Customer segmentation inconsistency

The notebook's saved cross-tab reports 82 customers in Q5 Sales/Q5 Profit and 66 customers in Q4/Q5 Sales with Q1 Profit. The executive presentation contains different counts for comparable groups. In addition, the quintiles are based on the notebook's quantity-multiplied financial features.

Therefore, the customer matrix is a useful **diagnostic design**, but the reported customer counts and loss totals should be recalculated before being used as final customer KPIs or account actions.

### 4. Reproducibility and source audit

- The executive review reports 18 content duplicates removed (10,014 → 9,996). The raw-file content comparison excluding Row ID supports 18 repeated rows across 13 Order IDs. However, the saved duplicate-removal cell output in the notebook shows a pre-step row count of 9,996 and zero further rows removed, indicating that the saved execution output is not a clean, linear run from the raw file. Re-run the notebook from a fresh kernel before treating every intermediate output as reproducible.
- Three repeated Row ID conflicts remain for source-level investigation.
- Imputed Ship Mode and Quantity values should be flagged as estimates, not original observations.
- State-level figures and customer-segmentation totals should be recalculated on one consistent, documented population before being used as final targets.
- Discount/profit correlations are observational and are not proof of causation.
- The raw CSV contains original customer names. Confirm that the source data is suitable and permitted for public redistribution before keeping it in a public repository.

---

## Tools and Reproducibility

| Tool | Use |
|---|---|
| Python | Data inspection, cleaning, feature engineering, and EDA. |
| Pandas | Data preparation, transformations, grouping, and customer segmentation. |
| NumPy | Numerical and conditional operations. |
| Matplotlib / Seaborn | Statistical and business visualizations. |
| Power BI | Interactive business dashboards and data model. |
| DAX | KPI calculations, ranking, customer measures, and time intelligence. |
| Excel | Cleaned dataset handoff to Power BI. |

### Install Python dependencies

~~~bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
~~~

### Run the notebook

1. Clone this repository.
2. Open **Notebook/EDA SuperStore Sales Analysis.ipynb** in Jupyter.
3. Ensure the raw CSV is available at the path expected by the notebook. The submitted notebook reads **superstore_eda.csv** from its working directory; when running from the **Notebook/** directory, use **../Data/Raw/superstore_eda.csv**.
4. Run all cells from a fresh kernel to reproduce the cleaning sequence and intermediate outputs.
5. The notebook exports **superstore_cleaned_powerbi.xlsx** with **Cleaned_Sales_Data** and **Customer_Quintiles** worksheets.

Open **Power BI/SuperStore_Sales_Dashboard.pbix** in Power BI Desktop to explore the four report pages. The DAX definitions are in **Power BI/DAX_Measures_and_KPIs.md**.

## Repository Structure

~~~text
superstore-sales-analysis-python-power-bi/
├── README.md
├── Assets/
│   └── Dashboard/
│       ├── Executive Overview.webp.png
│       ├── Customer and fulfillment.webp.png
│       ├── Regional and Pricing.webp.png
│       └── Growth and Seasonality.webp.png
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
~~~

---

## Conclusion

The central finding is that **revenue growth and profitable growth are not the same thing**. Technology is a strong profit contributor, Furniture is a clear margin weakness, deep-discount lines are loss-making in aggregate, Central has substantially greater discount exposure than the West, and Q4 demand is concentrated enough to influence planning.

The dashboards translate those findings into four management views: product and overall profitability, customer value and fulfillment, regional pricing and discount exposure, and time/seasonal performance.

The most important next step is to reconcile the financial calculations and customer segmentation so that the Power BI report can be used as a dependable decision-monitoring tool.

**The goal of this analysis is to help management decide where to protect profit, where to stop margin leakage, what to investigate next, and how to plan for profitable growth.**
