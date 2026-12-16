# Analytical Interpretation Guardrails

This note helps reviewers distinguish what the E-Commerce Intelligence Platform measures from what the available data cannot establish. It reflects the current project README and is intended as a reporting aid, not a replacement for the pipeline's validation or model evaluation.

## 1. Synthetic data versus real Olist data

The project runs out of the box on generated sample data that imitates the Olist file and column structure. Results from this mode are demonstrations of the analytical workflow, not empirical findings about Olist or an actual marketplace.

Before quoting business metrics as real-world findings:
1. Obtain the nine source CSV files from the Olist dataset.
2. Place them in `data/raw/`.
3. Run `python run_pipeline.py --real`.
4. Review the generated data-quality report and analytical outputs.
5. State clearly which dataset mode produced the figures being presented.

## 2. Revenue and warehouse grain

The warehouse keeps orders, order items, payments, and reviews in separate fact tables because each has a different row grain. Joining multiple fact tables directly can multiply rows and inflate revenue.

When reviewing revenue:
- Identify whether the measure is order-level, item-level, or payment-level.
- Use the project's tested analytical views/queries rather than an unqualified many-to-many join.
- Preserve the reconciliation check documented in the README: item revenue should agree with order revenue under the intended aggregation.

## 3. Forecasting

Forecast evaluation uses a hold-out period and compares candidate approaches with naive baselines using MAE, RMSE, and MAPE. The available history is approximately 20 months, so annual seasonal patterns are informed by only a limited number of cycles.

Report the hold-out window, baseline comparison, error metric, and the short-history limitation together. Do not present a forecast as a certainty or imply that one observed seasonal cycle establishes a stable long-term pattern.

## 4. Churn risk

The README describes an inactivity-based churn definition and a leak-free logistic-regression setup using a cutoff date and 120-day target. It also reports weak model discrimination (ROC-AUC approximately 0.54 on synthetic data), while rule-based risk segments drive the suggested actions.

Accordingly:
- Treat model scores as prioritisation signals, not certain predictions.
- Keep the target window and cutoff date explicit.
- Do not describe synthetic-data model performance as validated real-customer performance.
- Evaluate interventions before claiming that a segment-based action reduces churn.

## 5. Association is not causation

The project observes an association between late delivery and lower ratings. This alone does not prove that delivery delay caused a lower rating; other factors may influence both. Treat the pattern as a hypothesis for operational investigation and recommend controlled evaluation before attributing impact to a specific intervention.

## 6. Claims the source data does not support

The README notes that the Olist data has no product cost, inventory, web-session, or cart data. Therefore, the project deliberately does not calculate:
- Profit or contribution margin.
- Stock-out risk.
- Cart abandonment.

Do not infer these measures from revenue, order, or review fields alone.

## 7. Reviewer checklist

Before publishing a chart, report, or interview claim, confirm:

- [ ] The dataset mode (synthetic or real Olist) is stated.
- [ ] The metric's business definition and fact-table grain are clear.
- [ ] Revenue aggregations avoid row multiplication across fact tables.
- [ ] Forecast metrics are compared with baselines and the hold-out is identified.
- [ ] Churn model limitations and target horizon are disclosed.
- [ ] Associations are not described as causal effects.
- [ ] Unsupported measures (profit, inventory, cart abandonment) are not claimed.

---

*Documentation-only guidance based on the repository README. It does not change source code, datasets, model artifacts, SQL logic, reports, or dashboard behaviour.*
