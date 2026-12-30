# Superstore Sales Analysis | DAX Measures & KPIs

> Power BI measure reference for the Superstore Sales Analysis project.

This document organizes the DAX measures used in the four-page Power BI report. Measure names and calculation logic are transcribed from the supplied project documentation; whitespace and indentation have been standardized for readability.

**Model tables referenced:** `Cleaned_Sales_Data`, `Customer_Quintiles`, and `Dim_Date`.

**Measure inventory:** 35 measures across five analytical groups.

## Contents

- [Core Financial and Volume KPIs](#core-financial-and-volume-kpis)
- [Product Ranking and Pricing](#product-ranking-and-pricing)
- [Shipping Delivery and Regional](#shipping-delivery-and-regional)
- [Customer Segmentation and Quintile Analysis](#customer-segmentation-and-quintile-analysis)
- [Temporal and Year-over-Year Growth](#temporal-and-year-over-year-growth)

---

## Core Financial and Volume KPIs

Measures for revenue, profit, order volume and average order economics.

### `Avg Order Value (AOV)`

Average sales value per distinct order.

```DAX
Avg Order Value (AOV) = DIVIDE([Total Sales], [Order Count], 0)
```

### `Avg Profit per Order`

Average profit generated per distinct order.

```DAX
Avg Profit per Order = DIVIDE([Total Profit], [Order Count], 0)
```

### `Line Item Count`

Number of transaction rows in the cleaned sales table.

```DAX
Line Item Count = COUNTROWS(Cleaned_Sales_Data)
```

### `Order Count`

Number of distinct orders.

```DAX
Order Count = DISTINCTCOUNT(Cleaned_Sales_Data[Order ID])
```

### `Profit Margin %`

Profit as a proportion of total sales.

```DAX
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

### `Total Discount Value`

Total discount amount across transaction rows.

```DAX
Total Discount Value = SUM(Cleaned_Sales_Data[Total Discount])
```

### `Total Profit`

Sum of the Total Profit column.

```DAX
Total Profit = SUM(Cleaned_Sales_Data[Total Profit])
```

### `Total Quantity`

Total units recorded in the Quantity column.

```DAX
Total Quantity = SUM(Cleaned_Sales_Data[Quantity])
```

### `Total Sales`

Sum of the Total Sales column.

```DAX
Total Sales = SUM(Cleaned_Sales_Data[Total Sales])
```

## Product Ranking and Pricing

Measures for pricing, discount exposure and product-level profit ranking.

### `Avg Discount %`

Average discount rate across transaction rows.

```DAX
Avg Discount % = AVERAGE(Cleaned_Sales_Data[Discount])
```

### `Avg Discounted Price`

Average recorded sales price.

```DAX
Avg Discounted Price = AVERAGE(Cleaned_Sales_Data[Sales Price])
```

### `Avg Original Price`

Average original price before discount.

```DAX
Avg Original Price = AVERAGE(Cleaned_Sales_Data[Original Price])
```

### `Avg Unit Discount Amount`

Average per-unit discount amount.

```DAX
Avg Unit Discount Amount = AVERAGE(Cleaned_Sales_Data[Discount Price])
```

### `Product Loss Rank`

Ranks products from lowest to highest total profit.

```DAX
Product Loss Rank = RANKX(ALL(Cleaned_Sales_Data[Product Name]), [Total Profit], , ASC, Dense)
```

### `Product Profit Rank`

Ranks products from highest to lowest total profit.

```DAX
Product Profit Rank = RANKX(ALL(Cleaned_Sales_Data[Product Name]), [Total Profit], , DESC, Dense)
```

## Shipping Delivery and Regional

Measures for delivery duration, shipping urgency and regional order contribution.

### `% of Regional Orders`

Share of orders within the current region context.

```DAX
% of Regional Orders = DIVIDE(
    [Order Count],
    CALCULATE(
        [Order Count],
        ALLEXCEPT(Cleaned_Sales_Data, Cleaned_Sales_Data[Region])
    ),
    0
)
```

### `Avg Days to Ship`

Average elapsed days between order and ship dates.

```DAX
Avg Days to Ship = AVERAGE(Cleaned_Sales_Data[Days to Ship])
```

### `Expedited Order Share %`

Share of orders classified as Immediate or Urgent.

```DAX
Expedited Order Share % = DIVIDE([Immediate Orders] + [Urgent Orders], [Order Count], 0)
```

### `Immediate Orders`

Distinct orders with Immediate shipping urgency.

```DAX
Immediate Orders = CALCULATE([Order Count], Cleaned_Sales_Data[Shipping Urgency] = "Immediate")
```

### `Standard Orders`

Distinct orders with Standard shipping urgency.

```DAX
Standard Orders = CALCULATE([Order Count], Cleaned_Sales_Data[Shipping Urgency] = "Standard")
```

### `Urgent Orders`

Distinct orders with Urgent shipping urgency.

```DAX
Urgent Orders = CALCULATE([Order Count], Cleaned_Sales_Data[Shipping Urgency] = "Urgent")
```

## Customer Segmentation and Quintile Analysis

Measures for customer activity, customer economics and the sales-versus-profit quintile matrix.

### `Active Customer Count`

Counts customer rows while applying bidirectional filter propagation for the customer relationship.

```DAX
Active Customer Count = CALCULATE(
    COUNTROWS(Customer_Quintiles),
    CROSSFILTER(
        Cleaned_Sales_Data[Customer ID],
        Customer_Quintiles[Customer ID],
        Both
    )
)
```

### `Avg Days Between Orders`

Average recorded days since a customer's previous order.

```DAX
Avg Days Between Orders = AVERAGE(Cleaned_Sales_Data[Days Since Last Order])
```

### `Avg Profit per Customer`

Average profit per active customer.

```DAX
Avg Profit per Customer = DIVIDE([Total Profit], [Active Customer Count], 0)
```

### `Avg Sales per Customer`

Average sales per active customer.

```DAX
Avg Sales per Customer = DIVIDE([Total Sales], [Active Customer Count], 0)
```

### `Margin Eroding Whales Count`

Counts customers in the top two sales quintiles and the bottom profit quintile.

```DAX
Margin Eroding Whales Count = CALCULATE(
    [Active Customer Count],
    Customer_Quintiles[Customer Sales Quintile] IN {"Q4", "Q5 (Top 20%)"},
    Customer_Quintiles[Customer Profit Quintile] = "Q1 (Bottom 20%)"
)
```

### `VIP Champions Count`

Counts customers in both the top sales and top profit quintiles.

```DAX
VIP Champions Count = CALCULATE(
    [Active Customer Count],
    Customer_Quintiles[Customer Sales Quintile] = "Q5 (Top 20%)",
    Customer_Quintiles[Customer Profit Quintile] = "Q5 (Top 20%)"
)
```

## Temporal and Year-over-Year Growth

Measures for latest-year performance and prior-year comparisons using the date dimension.

### `Latest Year Profit`

Total profit for the latest year in the current date context.

```DAX
Latest Year Profit = CALCULATE([Total Profit], Dim_Date[Year] = MAX(Dim_Date[Year]))
```

### `Latest Year Sales`

Total sales for the latest year in the current date context.

```DAX
Latest Year Sales = CALCULATE([Total Sales], Dim_Date[Year] = MAX(Dim_Date[Year]))
```

### `Orders PY`

Distinct orders in the comparable prior-year period.

```DAX
Orders PY = CALCULATE([Order Count], SAMEPERIODLASTYEAR(Dim_Date[Date]))
```

### `Profit PY`

Profit in the comparable prior-year period.

```DAX
Profit PY = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(Dim_Date[Date]))
```

### `Sales PY`

Sales in the comparable prior-year period.

```DAX
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))
```

### `YoY Order Growth %`

Year-over-year percentage change in distinct orders.

```DAX
YoY Order Growth % = DIVIDE([Order Count] - [Orders PY], [Orders PY], 0)
```

### `YoY Profit Growth %`

Year-over-year percentage change in profit.

```DAX
YoY Profit Growth % = DIVIDE([Total Profit] - [Profit PY], [Profit PY], 0)
```

### `YoY Sales Growth %`

Year-over-year percentage change in sales.

```DAX
YoY Sales Growth % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)
```

---

## Model dependencies

| Table | Role in the measures |
|---|---|
| `Cleaned_Sales_Data` | Transaction-level sales, profit, quantity, discount, shipping, product, region and customer fields. |
| `Customer_Quintiles` | Customer-level totals and sales/profit quintile classifications. |
| `Dim_Date` | Calendar attributes used for latest-year and prior-year calculations. |

## DAX functions used

| Function | Purpose in this model |
|---|---|
| `SUM`, `AVERAGE` | Aggregate sales, profit, quantity, discount and shipping fields. |
| `COUNTROWS`, `DISTINCTCOUNT` | Count transaction rows and unique orders. |
| `CALCULATE`, `ALL`, `ALLEXCEPT`, `CROSSFILTER` | Modify filter context for ranking, regional and customer calculations. |
| `RANKX` | Rank products by total profit. |
| `SAMEPERIODLASTYEAR`, `MAX` | Support prior-year and latest-year calculations. |
| `DIVIDE` | Perform division with a defined alternate result for zero or blank denominators. |

## Notes

- `DIVIDE(..., ..., 0)` returns 0 when the denominator is zero or blank, according to DAX `DIVIDE` behavior.
- The customer segmentation measures rely on the `Customer_Quintiles` table and the customer relationship used by the model.
- Time-intelligence measures rely on `Dim_Date[Date]` being used as the report date dimension.
- These definitions document the submitted model logic. Validate the underlying base measures and financial field definitions before using the dashboard for business reporting.
