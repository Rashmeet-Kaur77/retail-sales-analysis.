# Retail Sales Analysis and Forecasting

Analysis of 541,909 retail transaction rows using Python (pandas, matplotlib, scikit-learn).

## Findings
- Removed 3,072 sales that matched cancellations. Two huge cancelled orders had distorted the top products.
- Regency Cakestand 3 Tier earns the most revenue, but World War 2 Gliders sell the most units.
- The United Kingdom brings in far more revenue than any other country.
- November 2011 was the strongest month.

## Weekly forecast (tested on the last 8 weeks)
| Method | Average error |
|---|---|
| 4-week average | 12.9% |
| Linear regression | 16.2% |
| Same as last week | 16.7% |

The simple average did better than the model.

## Limitations
About one year of data, a short test period, and only exactly matching cancellations removed.

## Data
Chen, D. (2015). Online Retail. UCI Machine Learning Repository. CC BY 4.0.
https://archive.ics.uci.edu/dataset/352/online+retail
