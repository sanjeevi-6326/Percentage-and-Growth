# Lesson 16: Percentages and Growth

## What I did
I analysed six months (Jan–Jun 2026) of made-up practice sales data: 72 orders, 4 regions, 3 products.

| Sheet | What it shows |
|---|---|
| Sales | Raw data with filters, VLOOKUP for price, revenue, an IF flag and highlighting |
| Pivot | Pivot table of revenue by month and region |
| Products | Price lookup table and the "High" order threshold |
| Growth | Monthly revenue (SUMIFS), month-on-month %, share of total, compound growth |
| Summary | Totals, averages and counts by region |
| Top 10 | Largest orders, ranked with LARGE and INDEX |

## What I found
- Revenue grew from ₹1,03,200 to ₹1,40,050, up **35.7%** from January to June.
- The compound average growth was **6.3% per month**.
- April had the biggest rise (**+16.5%**). May was the only fall (**-3.6%**).
- North had the highest revenue (**25.9%** of the total), though the regions were close.
- All of the 10 largest orders were backpacks.

## What I learned
- Growth % = (new − old) ÷ old.
- Average monthly growth is not total growth divided by 5, because growth compounds: (end ÷ start)^(1/5) − 1.
- A share of total uses the whole as the base, while growth uses the previous value.
- A pivot table summarises quickly, but it needs a refresh after the data changes. Formulas update by themselves.

## Files
- `percentages_growth_analysis.xlsx`: the workbook
- `sales_data.csv`: the raw practice data
- `linkedin_post.png`: summary graphic
