# Interactive Excel Sales Dashboard

An interactive sales reporting dashboard built in Microsoft Excel. The workbook brings together sales performance views by order, date, product type, sales channel, region, and sales person.

## Project overview

The dashboard combines charts with slicers and a date timeline so users can explore the sales data across several dimensions from one interface.

## Workbook contents

The Excel workbook contains nine worksheets:

| Worksheet | Purpose evidenced in the workbook |
|---|---|
| Dashboard | Main interactive dashboard |
| Master Data | Order-level source data |
| Top Sales | Sales ranking by order ID |
| Sales Trendline | Monthly sales aggregation over time |
| Product | Sales aggregation by product type |
| Channel | Sales aggregation by sales channel |
| Region | Sales aggregation by region |
| Person | Sales aggregation by salesperson |
| Icons | Visual assets used in the workbook |

## Dataset snapshot

The supplied workbook contains **129 sales records**. The dates range from **5 January 2015 to 19 December 2018**.

- Total recorded sales: **3,304,230**
- Currency: not specified in the workbook
- Data dimensions: Order ID, Date, Sales Person, Region, Products Type, Sales Channel, and Sales

### Sales breakdowns

The following totals are calculated from the workbook's Master Data sheet.

| Dimension | Category | Sales |
|---|---|---:|
| Region | South | 1,135,060 |
| Region | North | 1,025,750 |
| Region | West | 614,100 |
| Region | East | 529,320 |
| Product type | Classic | 1,519,720 |
| Product type | Basic | 1,182,800 |
| Product type | Premium | 601,710 |
| Sales channel | Online | 1,694,080 |
| Sales channel | Retail | 1,067,290 |
| Sales channel | Direct | 542,860 |
| Sales person | John | 1,218,470 |
| Sales person | Paul | 972,300 |
| Sales person | Linda | 671,820 |
| Sales person | Victor | 441,640 |

*Values are shown in the workbook's numeric units. No currency symbol is assigned because the workbook does not identify a currency.*

## Dashboard features

- Top Sales horizontal bar chart
- Monthly Sales Trendline covering 2015–2018
- Product Comparison across Basic, Classic, and Premium
- Sales Channel comparison: Direct, Online, and Retail
- Regional sales distribution: East, North, South, and West
- Sales Person comparison: John, Linda, Paul, and Victor
- Slicers for Sales Person, Region, Products Type, and Sales Channel
- Date timeline for time-based filtering

## Excel techniques and components

The workbook visibly uses:

- Structured tabular source data
- PivotTables for sales aggregation
- PivotCharts for dashboard visualization
- Slicers for interactive category filtering
- A date timeline for period filtering
- Separate worksheets for dashboard presentation and supporting analysis

## Repository structure

```text
Interactive_Excel_Sales_Dashboard/
├── README.md
├── Dashboard/
│   └── Interactive_Sales_Dashboard.xlsx
├── Case_Study/
│   └── Interactive_Excel_Sales_Dashboard_Case_Study.pdf
└── Screenshots/
    ├── Interactive_Sales_Dashboard.png
    ├── Master_Data.png
    ├── Top_Sales.png
    └── Sales_Trendline.png
```

## Screenshots

### Main Dashboard
![Interactive Sales Dashboard](Screenshots/Interactive_Sales_Dashboard.png)

### Master Data
![Master Data worksheet](Screenshots/Master_Data.png)

### Top Sales
![Top Sales worksheet](Screenshots/Top_Sales.png)

### Sales Trendline
![Sales Trendline worksheet](Screenshots/Sales_Trendline.png)

## Case study

The screenshot-based case study report is available here:

[Interactive Excel Sales Dashboard — Case Study PDF](Case_Study/Interactive_Excel_Sales_Dashboard_Case_Study.pdf)

The PDF documents the dashboard structure and the four screenshots supplied for the case study. The dataset totals and category breakdowns in this README were additionally calculated from the uploaded workbook.

## How to use

1. Download `Dashboard/Interactive_Sales_Dashboard.xlsx`.
2. Open it in a desktop version of Microsoft Excel that supports the workbook's PivotTables, PivotCharts, slicers, and timeline.
3. Use the slicers and Date timeline to filter the dashboard.
4. If the workbook prompts for external content or refresh permissions, review those prompts before proceeding.

## Notes and limitations

- The workbook does not specify the currency or source of the sales data.
- The repository documentation reports the workbook's displayed data and structure; it does not claim that the figures represent audited business results.
- Keep the original `.xlsx` file intact. Re-saving it through tools that do not support Excel slicers and PivotTable extensions may remove interactive workbook features.

## Author

**Kazi Mahfujur Rahman**
