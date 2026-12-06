# Where Does the Superstore Lose Money?
**A Sales and Profitability Analysis** — YBS405 Big Data Management, Piri Reis University

**Team:** Yusuf Balcı, Uğurkan Akı, Efe Eren Altınok

## Dataset
[Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final): 9,994 order lines of a US retail chain (2014–2017), 21 columns.

## Tools
- Python (pandas, matplotlib) – data cleaning and analysis
- Power BI Desktop – interactive dashboard (`dashboard/Superstore_Dashboard.pbix`)

## Project Structure
```
data/superstore.csv          raw data (Kaggle)
data/superstore_clean.csv    cleaned data (used by Power BI)
superstore_analysis.ipynb    cleaning + analysis notebook
figures/                     charts produced by the notebook
dashboard/Superstore_Dashboard.pbix   Power BI dashboard
dashboard/Superstore_Dashboard.pdf    PDF export of the dashboard
```

## Progress
- [x] Data understanding and cleaning
- [x] Analysis 1 – Profit by category / sub-category
- [x] Analysis 2 – Discount vs. profit
- [x] Analysis 3 – Regions and states
- [x] Analysis 4 – Sales over time
- [x] Power BI dashboard
- [x] Business recommendations

## Key Findings
- Total sales $2.30M, total profit $286K (12.5% margin); 18.7% of order lines lose money.
- **Furniture** sells as much as other categories but earns very little profit.
- **Tables, Bookcases and Supplies** lose money overall; Tables loses about $17.7K.
- **Discounts above 20%** make more than 90% of orders unprofitable.
- **Central** region has the lowest margin (7.9%) and the highest average discount (24%).
- 10 of 49 states lose money; **Texas, Ohio, Pennsylvania, Illinois** give 32–39% average discount (state discount vs. margin: r ≈ -0.96).
- Sales grew 52% from 2014 to 2017 and are seasonal (Q4 = 38% of sales).

![Discount vs profit](figures/03_discount_profit.png)

## Power BI Dashboard
One-page interactive dashboard built in Power BI Desktop on `data/superstore_clean.csv`.

- **KPI cards:** Total Sales, Total Profit, Profit Margin %, Loss Order % (DAX measures)
- **Total Profit by Sub-Category:** shows the loss-making products (Tables, Bookcases, Supplies)
- **Profit Margin % and Loss Order % by Discount Band:** margin turns negative above 20% discount
- **Profit Margin % and Avg Discount by Region:** Central has the highest discount and the lowest margin
- **Total Sales and Total Profit by Month:** growth and Q4 seasonality
- **Category slicer:** every chart filters by Furniture / Office Supplies / Technology; charts also cross-filter on click

DAX measures:
```
Total Sales      = SUM(superstore_clean[Sales])
Total Profit     = SUM(superstore_clean[Profit])
Profit Margin %  = DIVIDE([Total Profit], [Total Sales])
Avg Discount     = AVERAGE(superstore_clean[Discount])
Loss Order %     = DIVIDE(CALCULATE(COUNTROWS(superstore_clean), superstore_clean[Profit] < 0), COUNTROWS(superstore_clean))
```
Note: the CSV uses "." as the decimal separator, so the Power Query type step uses the `en-US` locale.

![Power BI dashboard](figures/09_powerbi_dashboard.png)

## Business Recommendations
1. **Cap discounts at 20%.** Order lines with more than 20% discount are 13.9% of all lines but lose $135K in total. Without them the remaining lines earn a 21.8% margin.
2. **Review Tables and Bookcases.** Tables lose $17.7K (average discount 26%, 64% of lines unprofitable); Bookcases lose $3.5K. Raise prices, reduce discounts or drop the worst products.
3. **Fix the discount policy in the Central region and in TX, OH, PA, IL.** These areas give 24–39% average discounts and have the lowest margins.
4. **Plan for Q4.** Q4 brings 38% of yearly sales; stock and campaigns should be prepared in advance, but without deep discounts.
5. **Monitor with the dashboard.** Managers can track margin and loss-order share by category every month instead of looking only at sales growth.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook superstore_analysis.ipynb
```
