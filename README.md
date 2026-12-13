# Amazon Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses Amazon.in apparel sales from **31 March to 29 June 2022** (128,943 order lines). It answers where revenue comes from, where orders are lost, and what the business should do next.

![Overview](Dashboard%20Screenshots/01_overview.png)

## Business problem

An e-commerce company faces operational challenges that hold back growth and customer satisfaction. The dashboard covers five areas:

| Challenge area | Question answered | Dashboard view |
|---|---|---|
| Financial performance | How do revenue and average order value trend over time? | Financial |
| Customer insights | Which locations sell most, and how do cancellations and B2B vs B2C compare? | Customers |
| Logistics and fulfilment | How do Amazon and Merchant orders compare? | Logistics |
| Product management | Which categories and sizes are in high demand? | Products |
| Customer satisfaction and returns | Where are returns and cancellations highest? | Returns |

The **Overview** page gives the big picture, and **Findings** pulls the conclusions together.

## Headline numbers

| Total revenue | Total orders | Average order value | Cancellation rate |
|---|---|---|---|
| ₹71.65M (₹71,646,419) | 1,03,033 | ₹695 | 14.2% |

## Key findings

- **Trend:** Revenue fell about 18.5% and orders about 22.8% from April to June, while average order value rose about 6%. Cancellations stayed near 14%, so the fall comes from fewer orders.
- **Concentration:** Set and kurta bring in about 77% of revenue. Maharashtra and Karnataka bring in about 31%, and Bengaluru is the top city (10.5%).
- **Fulfilment:** Merchant orders cancel 17.5% of the time, against 12.8% for Amazon.
- **B2B vs B2C:** B2B is only about 0.8% of revenue, but its average order value is higher (₹768 vs ₹695).
- **Returns:** Only about 1.6% of order lines are returned. Western Dress is highest at 2.2%, and XS has the highest cancellation rate (16.7%).

## Recommendations

1. Win back order volume with promotions, and test bulk-purchase offers for B2B.
2. Keep Set and kurta well stocked, mid sizes (M, L, XL) first, and focus on top states and cities.
3. Improve merchant order processing: stock accuracy and faster dispatch.
4. Review Western Dress quality and size guide, and check XS availability.

## Dashboard views

| Financial | Customers |
|---|---|
| ![Financial](Dashboard%20Screenshots/02_financial.png) | ![Customers](Dashboard%20Screenshots/03_customers.png) |

| Logistics | Products |
|---|---|
| ![Logistics](Dashboard%20Screenshots/04_logistics.png) | ![Products](Dashboard%20Screenshots/05_products.png) |

| Returns | Findings |
|---|---|
| ![Returns](Dashboard%20Screenshots/06_returns.png) | ![Findings](Dashboard%20Screenshots/07_findings.png) |

| Limitations and notes |
|---|
| ![Limitations and notes](Dashboard%20Screenshots/08_Limitation%20%26%20Notes.png) |

## Data and method

- **Rows:** 128,949 raw rows, 6 exact duplicates removed, 128,943 rows analysed.
- **Missing values:** 7,794 missing Amounts (7,563 on cancelled orders and 231 on non-cancelled orders) were filled with the median (₹605).
- **Revenue logic:** Revenue, orders, average order value and units exclude all cancelled orders and those 231 filled rows, so they reflect only actual recorded sales. Revenue still includes orders that were later returned (about 1.6% of order lines).
- **Rates and counts:** Cancellation and return rates use all order lines (rows). Orders count each Order ID once.
- **Cleaning:** State and city names were standardised (for example New Delhi vs Delhi), and 118 non-cancelled rows with Qty = 0 were kept (about 0.1% of the data). A few rare spelling variants may remain in city names.
- **Interactivity:** Month, Fulfilment and Category slicers apply consistently across all pages.

## Limitations

- **No customer ID:** repeat purchases and customer retention cannot be measured.
- **No ship or delivery dates:** average shipping time and delays cannot be measured.
- **Partial month:** the data starts on 31 March, so March has only 1 day and is not comparable with full months. Trends are compared from April to June.

## Tools

Power BI Desktop, and a Python (Jupyter) notebook for data cleaning and exploration.

## Repository contents

| File or folder | What it is |
|---|---|
| `Amazon_Sales_Dashboard.pbix` | The Power BI dashboard (open in Power BI Desktop) |
| `Amazon_Sales_Analysis.ipynb` | Python notebook for data cleaning and exploration |
| `Dashboard Screenshots/` | Images of every dashboard page |
| `PPT files/` | Project presentation ([PDF](PPT%20files/Amazon_Sales_Dashboard_Presentation.pdf) and PPTX) |
| `Amazon_Sales_Dashboard_Documentation.pdf` | Full project documentation (design, data preparation, findings) |

The dataset is not included in this repository.

## Author

**Md Ziaul Haque**, aspiring Data Analyst (Power BI, SQL, Excel, Tableau, Python)
