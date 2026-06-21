# Olist E-Commerce: Technical Documentation (Latest)

This file is optimized as context for Gemini-style report generation.

## 1) Project Scope

- Dataset: Brazilian Olist e-commerce public dataset.
- Workflow:
  1. EDA + feature engineering in `brazilian-e-commerce-olist-end-to-end-analysis.ipynb`
  2. Business dashboard in Power BI
  3. Simple supervised ML in `ml_late_prediction.ipynb`
- Final dashboard uses **state-level geography visuals only** (no map in final submission).

## 2) Repository Artifacts

- Raw data: `data/`
- BI/ML exports: `exports/`
- EDA notebook: `brazilian-e-commerce-olist-end-to-end-analysis.ipynb`
- ML notebook: `ml_late_prediction.ipynb`
- Power BI measures/model notes: `power_bi/RELATIONSHIPS_AND_MEASURES.md`
- Working slide context: `presentation.md`

## 3) Data Grain and Modeling Notes

- `exports/fact_order_items.csv` is **line-item grain**.
- `order_id` repeats across multiple rows.
- `delivery_delay` is order-level but repeated on each line.
- For order-level ML metrics, use deduplicated `order_id`.

### Leakage caution

- `review_score` is generally post-delivery and should not be used for strict real-time prediction of lateness.
- Keep target logic independent from future-known fields.

## 4) Latest KPI Snapshot (from current exports)

Source: `exports/fact_order_items.csv` and deduplicated order-level delay logic.

| Metric | Value |
|---|---:|
| GMV | **15,843,553.24** |
| Distinct orders | **98,666** |
| AOV | **160.58** |
| Orders with known `delivery_delay` | **96,476** |
| On-time orders (`delay <= 0`) | **89,941** |
| Late orders (`delay > 0`) | **6,535** |
| On-time rate | **0.9323** (93.23%) |
| Late rate | **0.0677** (6.77%) |
| Avg review score | **4.03** |

Top states by distinct order count:
- SP: 41,375
- RJ: 12,762
- MG: 11,544
- RS: 5,432
- PR: 4,998

## 5) Final Dashboard Context (Power BI)

Final dashboard (executive) contains:
- KPI cards: GMV, Order count, AOV, On-time rate, Avg review
- Order count by state
- Payment type distribution
- Delivery delay buckets + worst states table (avg delay and late %)
- Product category volume chart

Power BI logic and DAX source:
- `power_bi/RELATIONSHIPS_AND_MEASURES.md`

## 6) Supervised ML (Simple, current run)

Notebook: `ml_late_prediction.ipynb`

### Task
- Binary target: `is_late = 1 if delivery_delay > 0 else 0`

### Pipeline
- Numeric: `StandardScaler`
- Categorical: `OneHotEncoder`
- Feature selection: `SelectKBest(mutual_info_classif, k=20)`
- Model: `LogisticRegression(class_weight="balanced")`

### Latest results

| Item | Value |
|---|---:|
| Orders in ML set (known delay) | **96,476** |
| Test size | **24,119** |
| ROC-AUC | **0.6374** |
| Accuracy | **0.6123** |
| Confusion matrix | `[[13805, 8680], [672, 962]]` |
| Class 0 precision / recall | **0.954 / 0.614** |
| Class 1 precision / recall | **0.100 / 0.589** |

Interpretation:
- Class imbalance is strong (~6.77% late), so accuracy alone is not enough.
- Model improves late-order recall but with many false positives.
- Suitable for exploratory risk triage; not production-grade.

## 7) Screenshot Placeholders (fill before final doc generation)

### A) Final Power BI Screens

- Final dashboard:
  - `![Final Dashboard](power_bi/Dashboard%20Screenshot.png)`
- Final Power BI data model:
  - `![Power BI Data Model](power_bi/Data_model.png)`

### B) EDA Notebook Screens (`brazilian-e-commerce-olist-end-to-end-analysis.ipynb`)

Replace these with real captures from key output cells:

- `![EDA 01 - Dataset Overview](power_bi/screenshots/eda_01_dataset_overview.png)`
- `![EDA 02 - Null/Quality Audit](power_bi/screenshots/eda_02_quality_audit.png)`
- `![EDA 03 - Monthly Revenue Trend](power_bi/screenshots/eda_03_monthly_revenue.png)`
- `![EDA 04 - Delivery Delay Analysis](power_bi/screenshots/eda_04_delivery_delay.png)`
- `![EDA 05 - Payment & Review Distribution](power_bi/screenshots/eda_05_payment_review.png)`
- `![EDA 06 - Category Insights](power_bi/screenshots/eda_06_category_insights.png)`

### C) ML Notebook Screens (`ml_late_prediction.ipynb`)

- `![ML 01 - Class Distribution](power_bi/screenshots/ml_01_class_distribution.png)`
- `![ML 02 - Confusion Matrix](power_bi/screenshots/ml_02_confusion_matrix.png)`
- `![ML 03 - ROC Curve](power_bi/screenshots/ml_03_roc_curve.png)`
- `![ML 04 - Selected Features (MI)](power_bi/screenshots/ml_04_feature_scores.png)`

## 8) Reproducibility

- Python dependencies: `requirements.txt`
- Key exports expected:
  - `exports/fact_order_items.csv`
  - `exports/dim_date.csv`
  - `exports/fact_order_payments_raw.csv`
  - `exports/customer_rfm_segments.csv` (optional)
- Re-run notebooks when updating metrics:
  - EDA export notebook
  - ML notebook

---

