# Retail Sales & Profit Dashboard

[Excel] [superstore.xlsx](https://github.com/user-attachments/files/36855778/superstore.xlsx)


**Interactive Excel dashboard showing where a retailer makes and loses money, and how discounts hurt profit.**

![Dashboard]<img width="1446" height="660" alt="dashboard 2" src="https://github.com/user-attachments/assets/171ff10f-439c-4f97-9e00-bb4f8a84b205" />


## Business problem
Regional sales manager at an office-supplies retailer: sales keep growing but profit isn’t keeping up. Leadership wants to know which products and regions lose money and whether discounting is to blame.

## Business questions
1. What are total sales, profit and margin, and how do they change by year?
2. Which categories and sub-categories make or lose money?
3. Do higher discounts reduce profit? Where is the break-even discount?
4. Which months are busiest (seasonality)?
5. Which regions are the most and least profitable?

## Dataset
- Source: [Superstore dataset (Kaggle)](https://www.kaggle.com/search?q=superstore+dataset)
- 9,994 order lines, 2014–2017: order date, region, category, sub-category, sales, quantity, discount, profit

## Tools
- Excel

## Process
1. **Set up the workbook** — kept an untouched raw sheet and a working copy.
2. **Clean and check the data** — converted to an Excel Table, removed duplicates, checked blanks and date types.
3. **Add helper columns** — added Year, Month, Margin and Discount Band columns with formulas.
4. **Answer the questions with PivotTables** — built PivotTables for profit by sub-category, region, month and discount band.
5. **Test the discount question** — showed every discount band above 20% loses money.
6. **Build the dashboard** — combined KPI cells, PivotCharts and slicers on one sheet.

## Key insights
- Total sales were $2.30M with $286K profit (12.5% margin).
- Tables (-$17.7K) and Bookcases (-$3.5K) lose money overall even though they sell well.
- Every discount band above 20% loses money; the 30%+ band alone lost about $125K.
- Sales peak from September to December, with November the biggest month.

## Recommendations
- Require manager approval for discounts above 20%.
- Review pricing and shipping costs for Tables; consider bundling with chairs instead of discounting.
- Plan Q4 inventory and staffing at least two months ahead.

## Repository structure
```
excel-superstore-sales-dashboard/
├── data/
│   └── superstore_raw.csv
├── excel/
│   └── superstore_dashboard.xlsx
├── images/
│   ├── dashboard.png
│   └── pivot_subcategory.png
└── README.md
```

## How to use
1. Download the dataset from the link above (or use the files in `data/`).
2. Open [superstore.xlsx](https://github.com/user-attachments/files/36855794/superstore.xlsx)
 and use the Region and Year slicers on the Dashboard sheet.

## Author
Phung Vu · [LinkedIn](https://www.linkedin.com/in/PhungVu) · chloevu1553@icloud.com
