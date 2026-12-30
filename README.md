# Sales Performance Dashboard

An Excel workbook that summarises sales orders by month, region and product.

## Files
- `Sales_Performance_Dashboard.xlsx`: workbook
- `sales_orders_dataset.csv`: copy of the order data

## Sheets
| Sheet | Contents |
|---|---|
| Dashboard | Total revenue, orders, units, average order value; four charts |
| Sales | 240 orders: ID, month, region, product, units, unit price, revenue |
| By Region | Orders, units, revenue and share for each region |
| By Month | The same measures for January to June |
| By Product | The same measures for each product |

## Excel features used
- `COUNTIF`, `SUMIF`, `SUM`, `IFERROR`
- Data validation, filters, freeze panes
- Line, bar and pie charts

## Calculations
- Revenue: units x unit price
- Share: group revenue / total revenue
- Average order value: total revenue / number of orders

## How to use
1. Open the workbook in Excel.
2. Edit order rows on the `Sales` sheet (rows 2 to 241).
3. View results on `Dashboard` and the summary sheets.

## Data
Randomly generated sample data. It does not represent real sales.

## Limitation
Formulas cover rows 2 to 241. Extend the ranges before adding more orders.
