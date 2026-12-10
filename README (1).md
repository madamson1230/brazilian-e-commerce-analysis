# Brazilian E-Commerce Analytics

SQL analysis of 99,441 orders from Olist, a Brazilian online marketplace, to answer five business questions about product performance, customer retention, regional logistics, seasonality, and payments. Built in Databricks with Spark SQL, Delta Lake, and an interactive dashboard.

*Group project, MSA 8040, Georgia State University (Fall 2025)*

## Business problem

Olist connects thousands of sellers with customers across Brazil. Leadership needs clearer visibility into which products drive value, why customers don't come back, and whether logistics costs hurt certain regions. The analysis answers five questions:

1. **Product portfolio:** Which categories drive revenue, and which underperform?
2. **Retention:** How many customers buy again, and does delivery speed affect it?
3. **Regional logistics:** How much of order value goes to freight in each state?
4. **Seasonality:** When does demand peak?
5. **Payments:** How do payment methods and installment plans relate to order value?

## Key findings

- **Revenue is concentrated.** The top 10 of 70+ categories bring in about 70% of revenue, led by Health & Beauty ($1.26M). The bottom 10 combined bring in under $20K.
- **Retention is the biggest problem.** 97% of customers never place a second order (3.1% repeat rate). Customers whose first delivery took 8–14 days came back slightly more often than those with very fast or very slow deliveries. Delivering when promised seems to matter more than delivering fast.
- **Delivery is mostly reliable.** 91.9% of orders arrive by the estimated date.
- **Freight hits remote states harder.** States far from the main distribution hubs (such as RR, AM, and RO) spend a larger share of each order on shipping than core markets like SP, RJ, and MG.
- **Demand peaks in Q4.** November 2017 was the top month (about $1M), and Q4 runs about 40% above mid-year months. Orders also peak on weekdays: Monday has 48% more orders than Saturday.
- **Credit cards dominate.** 75% of payments are by credit card and 19% by boleto. Orders paid in more installments tend to be larger.

## Recommendations

- Focus marketing on the top categories and review the lowest-revenue categories for exit.
- Build a post-purchase retention program (delivery updates, recommendations, second-purchase rewards), with a target of doubling repeat rate to about 6%.
- Test freight-adjusted pricing or regional fulfillment partners for remote states.
- Lock in Q4 carrier and warehouse capacity by late summer.
- Feature installment options on higher-priced items.

Full recommendations are in [Summary_of_Findings.ipynb](Summary_of_Findings.ipynb).

## What's in the analysis

- **20 SQL queries:** joins across 6 tables, CTEs, window functions (`RANK`, `ROW_NUMBER`), date functions, and conditional aggregation
- **Delta Lake operations:** converting tables to Delta, `UPDATE`, `DELETE`, `DESCRIBE HISTORY`, and time travel (`VERSION AS OF`) to compare data before and after cleaning
- **Dashboard:** five charts covering category performance, the customer retention funnel, regional freight burden, monthly revenue trends, and payment mix

## Dashboard

See [dashboard.pdf](dashboard.pdf).

## Files

| File | Contents |
|---|---|
| `E-Commerce_Analysis.ipynb` | All SQL queries, Delta Lake operations, and dashboard queries, with results |
| `Summary_of_Findings.ipynb` | Business problem, findings, recommendations, and limitations |
| `dashboard.pdf` | Exported Databricks dashboard |

## Notes on method

- **"Profit margin" in the notebook means `(price − freight) / price`.** The dataset has no product cost data and customers pay the freight, so this is the share of order value that is product rather than shipping, not true profit.
- **Known limitation:** the Delta Lake financial summary table joins order items to payments before summing, which counts some payments more than once. Summing each order's items and payments separately before joining would fix it.

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). About 100K orders from 2016–2018. The raw data is not included in this repository.

## Tools

Databricks · Spark SQL · Delta Lake · Databricks Dashboards
