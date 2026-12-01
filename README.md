# Superstore Sales Analytics: Power BI Dashboard

An interactive Power BI report that turns the **Sample Superstore** retail dataset into a clear view of sales, profit, products and customers across 2015 to 2018.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Report Pages](#report-pages)
- [Key Measures](#key-measures)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools Used](#tools-used)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Author](#author)

---

## Project Overview

**Goal:** give managers one place to see how the business is performing and where to act.

The dashboard answers questions such as:

- How much are we selling, and how much of it is profit?
- Which regions, categories and products drive results?
- Are sales growing over time?
- Who are our best customers?
- Does selling more units lead to more profit?

---

## Dataset

**Source:** `Sample-Superstore.xlsx` (the Sample Superstore dataset, US retail orders)

| Sheet | Description |
|-------|-------------|
| Orders | 9,994 order lines with dates, shipping, customer, location, product, sales, quantity, discount and profit |
| People | Regional managers |
| Returns | 800 returned order records |

**Dataset at a glance**

| Metric | Value |
|--------|-------|
| Order lines | 9,994 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Date range | 3 Jan 2015 to 30 Dec 2018 |

The report is built on the **Orders** table, using a date hierarchy (Year, Quarter, Month, Day) for time analysis.

---

## Report Pages

The Power BI file contains **11 pages**:

| # | Page | Visuals |
|---|------|---------|
| 1 | KPIs | Seven headline cards |
| 2 | Sales by Region | Column chart |
| 3 | Top 5 Products | Bar chart |
| 4 | Sales by Product Category | Donut chart |
| 5 | Slicers | Region, date hierarchy, segment and category filters |
| 6 | Profit Margin | Table of sales, profit and margin by category |
| 7 | Correlation | Scatter plot of quantity vs profit |
| 8 | Sales by Month | Line chart, one line per year |
| 9 | Product Performance | Cards, line chart, column chart and product table |
| 10 | Customer Insights | Customer rank cards, bar charts and detail table |
| 11 | Dashboard | Combined view with cards, slicers and five charts |

---

## Key Measures

Measures created in the Orders table:

| Measure | Purpose |
|---------|---------|
| Total Sales | Sum of sales |
| Total Profit | Sum of profit |
| Total Quantity | Units sold |
| Profit Margin | Profit divided by sales |
| Total Orders | Count of orders |
| Total Customers | Count of distinct customers |
| Average Sales | Average sales value |
| Customer Rank | Ranks customers by sales |

---

## Key Insights

| Metric | Result |
|--------|--------|
| Total sales | **$2.30M** |
| Total profit | **$286K** |
| Profit margin | **12.5%** |
| Units sold | **37,873** |

**By region**

| Region | Sales | Profit | Margin |
|--------|-------|--------|--------|
| West | $725K | $108K | 14.9% |
| East | $679K | $92K | 13.5% |
| Central | $501K | $40K | 7.9% |
| South | $392K | $47K | 11.9% |

**By category**

| Category | Sales | Profit | Margin |
|----------|-------|--------|--------|
| Technology | $836K | $145K | 17.4% |
| Furniture | $742K | $18K | 2.5% |
| Office Supplies | $719K | $122K | 17.0% |

**Highlights**

- **Growth:** yearly sales rose from $484K in 2015 to $733K in 2018 (+51%), and profit nearly doubled from $50K to $93K.
- **West** is the strongest region for both sales and margin. **Central** has the weakest margin.
- **Furniture** sells nearly as much as Technology but earns very little profit. Tables (-$17.7K) and Bookcases (-$3.5K) make a loss.
- **Top product:** Canon imageCLASS 2200 Advanced Copier with $61.6K in sales.
- **Top customer:** Sean Miller with $25.0K in sales.
- Quantity and profit are only weakly correlated per order (r = 0.12), so selling more units does not guarantee more profit.

---

## Recommendations

1. Review pricing and discounts on loss-making Furniture sub-categories (Tables, Bookcases).
2. Investigate why the Central region keeps a much lower margin than West.
3. Keep investing in Technology, which combines high sales with a strong margin.
4. Track profit margin, not just sales volume, when judging products.

---

## Tools Used

- **Power BI Desktop** for data modelling, DAX measures and report design
- **Microsoft Excel** as the data source
- **DAX** for calculated measures

---

## How to Use

1. Download or clone this repository.
2. Open `Live_project.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. If prompted, point the data source to `Sample-Superstore.xlsx` (**Home > Transform data > Data source settings**).
4. Use the slicers (Region, Date, Segment, Category) to filter every visual.

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

---

## Repository Structure

```
.
├── Live_project.pbix          # Power BI report
├── Sample-Superstore.xlsx     # Source data
├── Superstore_Live_Project.pptx  # Project presentation
└── README.md
```

---

## Author

**Your Name**
[LinkedIn](https://www.linkedin.com/) | [GitHub](https://github.com/)

> Add screenshots of your dashboard in a `/images` folder and embed them here with `![Dashboard](images/dashboard.png)` to make the repository stand out.
