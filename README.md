Overview
An interactive Power BI dashboard analyzing 9,360 sales transactions from 2020-2021, with $8.6M in total sales (gross; the dataset records no discounts).

## Key Insights
- Online sales revenue increased from $45K in 2020 to $2.4M in 2021, reaching approximately 53 times its 2020 level and raising its share of total sales from 2.5% to 36%.
- The West region drives 27% of total sales ($2.3M), while the Midwest lags behind.
- Men's products account for 54% of total sales revenue, while women buy more apparel units than men (42K vs 30K).

## Dashboard Features
- Interactive map of sales by state and region.
- Quarterly and yearly trend analysis by retailer.
- KPI cards for max, min, and average unit prices.
- Dynamic slicers: Region, Retailer, Product, Gender.

## Dashboard Preview

![Dashboard Screenshot 1](images/Screenshot%202026-12-01%20024536.png)

![Dashboard Screenshot 2](images/Screenshot%202026-12-01%20024603.png)

![Dashboard Screenshot 3](images/Screenshot%202026-12-01%20024616.png)


## Tools & Techniques
- Power BI: report design, interactive slicers, custom theme.
- Power Query: data loading and preparation.
- Data modeling: a daily summary table (Day Sales) aggregated from the main sales table by invoice date.

## Dataset
9,360 records covering 2020-2021: product, retailer, region, state, sales method, gender, units sold, price per unit, and total sales.
