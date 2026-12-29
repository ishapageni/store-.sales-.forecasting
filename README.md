# Store Sales Forecasting

Forecasting daily grocery sales in Ecuador to support stock planning.

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/isha.pageni/viz/StoreSalesForecasting_17985468691500/Dashboard1)**

![Dashboard](dashboard.png)

## Question

How well can total daily sales be forecast 16 days ahead, and which product families and weekdays matter most for stock planning?

## Data

[Kaggle: Store Sales - Time Series Forecasting](https://www.kaggle.com/c/store-sales-time-series-forecasting). About 3 million sales rows from 54 stores and 33 product families, 2013 to August 2017. The data is not included in this repository.

## Tools

Python (pandas, LightGBM, Prophet), SQL (SQLite), Tableau.

## Approach

1. Loaded the CSV files into SQLite and explored them with SQL.
2. Cleaned oil prices and holidays, and checked for missing dates.
3. Held out the last 16 days as the test period.
4. Compared three forecasts of total daily sales: repeating the last week (baseline), Prophet and LightGBM.
5. Built a Tableau dashboard of the results.

## Results

| Model | RMSLE (lower is better) |
|---|---|
| **LightGBM** | **0.0668** |
| Baseline | 0.1479 |
| Prophet | 0.1591 |

LightGBM had about 55% lower RMSLE than the baseline. Prophet did not beat the baseline.

## Findings

- Grocery I (about 343 million units or weight sold), Beverages (217 million) and Produce (123 million) are the largest product families.
- Average sales on Sunday (about 825,000) are roughly 63% higher than on Thursday (about 505,000).

## Recommendation

Plan more stock and staff for weekends, and give priority to availability in the three largest product families.

## Limitations

- The models were compared on a single 16-day period.
- The forecast is for total sales, not for each store or product family.
- LightGBM and Prophet used the number of items on promotion, so promotion plans must be known in advance.
- Oil prices were cleaned but not used in the models.
- These scores are not comparable with the Kaggle leaderboard.
