# Coffee Shop Sales Analysis

An Excel dashboard that analyzes retail sales data from a coffee shop with three store locations, to find actionable insights that can improve performance.

![Dashboard](dashboard.png)

[Business Questions](#business-questions) | [Data Preparation](#data-preparation) | [Key Metrics](#key-metrics) | [Dashboard Features](#dashboard-features) | [Insights](#insights) | [Recommendations](#recommendations) | [Tools](#tools) | [How to Use](#how-to-use)

## Business Questions

<details>
<summary>Click to view</summary>

- How do sales vary by day of the week and hour of the day?
- Are there any peak times for sales activity?
- What is the total sales revenue for each month?
- How do sales vary across store locations?
- What is the average bill and order size per person?
- Which products sell best by quantity and revenue?
- How do sales vary by product category and type?

</details>

## Data Preparation

<details>
<summary>Click to view</summary>

The data was cleaned and prepared in **Power Query** before analysis:

- Added new columns needed for the analysis
- Formatted the date and time columns
- Extracted the month name from the date
- Extracted the day of the week from the date

</details>

## Key Metrics

<details>
<summary>Click to view</summary>

| Metric | Value |
|---|---|
| Total sales | $698,812.33 |
| Total footfall (transactions) | 149,116 |
| Average bill per person | $4.69 |
| Average order per person | 1.44 items |

</details>

## Dashboard Features

<details>
<summary>Click to view</summary>

- **Slicers:** filter by month and day of the week
- **Hourly trend:** quantity ordered by hour
- **Category and size mix:** share of sales by category and of orders by size
- **Store comparison:** footfall and sales by location
- **Top 5 products:** ranked by sales
- **Weekday pattern:** orders by day of the week

</details>

## Insights

<details>
<summary>Click to view</summary>

- **Morning peak:** demand is highest from 8 to 10 AM, peaking at 10 AM, then falls by almost half at 11 AM.
- **Core categories:** Coffee (39%) and Tea (28%) make up about two thirds of sales, followed by Bakery (12%) and Drinking Chocolate (10%).
- **Balanced stores:**

| Store | Footfall | Sales |
|---|---|---|
| Hell's Kitchen | 50,735 | $236,511.17 |
| Astoria | 50,599 | $232,243.91 |
| Lower Manhattan | 47,782 | $230,057.25 |

- **Top products by sales:** Barista Espresso, Brewed Chai Tea, Hot Chocolate, Gourmet Brewed Coffee and Brewed Black Tea.
- **Weekdays:** Friday is the busiest day and Saturday the quietest, but the gap is only about 6%.
- **Sizes:** Regular (31%) and Large (30%) are far more common than Small (9%). Another 30% have no size defined.

</details>

## Recommendations

<details>
<summary>Click to view</summary>

- Schedule enough staff and stock for the 7 to 10 AM rush.
- Test offers from 11 AM onwards to lift slower hours.
- Pair bakery items with coffee and tea to raise the average bill.
- Keep the top-selling products consistently in stock.

</details>

## Tools

<details>
<summary>Click to view</summary>

- **Power Query:** data cleaning and preparation
- **Microsoft Excel:** pivot tables, pivot charts and slicers

</details>

## How to Use

<details>
<summary>Click to view</summary>

1. Open the Excel workbook.
2. Go to the dashboard sheet.
3. Use the **Month Name** and **Day Name** slicers to filter the charts.

</details>