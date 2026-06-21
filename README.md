# Olist E-Commerce Analytics: End-to-End Pipeline

A comprehensive business analytics project using the Brazilian Olist e-commerce dataset. Combines exploratory data analysis (Jupyter), business intelligence (Power BI), and supervised ML (order delivery delay prediction).

##  Project Overview

**Scope & Deliverables:**
- End-to-end EDA and feature engineering in Jupyter
- Executive dashboard in Power BI (state-level geography, no external maps)
- Supervised ML pipeline for delivery delay prediction
- Data exports for reproducible BI and ML workflows

**Key Outputs:**
- EDA notebook: `brazilian-e-commerce-olist-end-to-end-analysis.ipynb`
- ML notebook: `ml_late_prediction.ipynb`
- Power BI configuration: `power_bi/RELATIONSHIPS_AND_MEASURES.md`
- Flat tables for BI/ML: `exports/`

##  Key Metrics Snapshot

| Metric | Value |
|---|---:|
| **GMV** | $15,843,553.24 |
| **Distinct Orders** | 98,666 |
| **AOV** | $160.58 |
| **On-time Rate** | 93.23% |
| **Late Rate** | 6.77% |
| **Avg Review Score** | 4.03 |

**Top States by Order Volume:**
- SP: 41,375 | RJ: 12,762 | MG: 11,544 | RS: 5,432 | PR: 4,998

##  Project Structure

```
olist-ecommerce-analytics/
├── data/                                   # Raw Olist CSVs (input)
├── exports/                                # Generated flat tables (EDA outputs)
│   ├── fact_order_items.csv               # Line-item grain fact table
│   ├── dim_date.csv                       # Date dimension
│   ├── fact_order_payments_raw.csv
│   ├── bridge_order_date.csv
│   └── customer_rfm_segments.csv
├── power_bi/
│   └── RELATIONSHIPS_AND_MEASURES.md      # DAX measures & model spec
├── brazilian-e-commerce-olist-end-to-end-analysis.ipynb
├── ml_late_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

##  Quick Start

### 1. Set Up Python Environment

```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Data

The Olist raw CSVs are already in `data/`:
- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_products_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_sellers_dataset.csv`
- `product_category_name_translation.csv`
- `olist_geolocation_dataset.csv`

### 3. Run Notebooks in Order

**Step A: EDA & Data Export**

1. Open `brazilian-e-commerce-olist-end-to-end-analysis.ipynb`
2. Run all cells
3. Outputs will be generated in `exports/`:
   - `fact_order_items.csv` (line-item grain)
   - `dim_date.csv`
   - `fact_order_payments_raw.csv`
   - `bridge_order_date.csv`
   - `customer_rfm_segments.csv` (optional)

**Step B: ML Pipeline**

1. Open `ml_late_prediction.ipynb`
2. Run all cells
3. Generates class distribution, confusion matrix, ROC curve, and feature importance charts

##  Data Grain & Modeling Notes

### `exports/fact_order_items.csv` (Line-Item Grain)
- **Grain:** One row per order-item combination
- **Keys:** `order_id` + `order_item_id`
- **Important:** `order_id` repeats across rows; `delivery_delay` is order-level but repeated on each line
- **For order-level metrics:** Deduplicate by `order_id`

### Data Leakage Caution
- `review_score` is post-delivery, should **not** be used for real-time lateness prediction
- Keep target (`is_late`) independent of future-known fields

##  Supervised ML Pipeline

**Task:** Binary classification — predict order delivery delay

| Component | Details |
|---|---|
| **Target** | `is_late = 1` if `delivery_delay > 0` else `0` |
| **Data Size** | 96,476 orders (with known delay) |
| **Test Size** | 24,119 orders |
| **Preprocessing** | `StandardScaler` (numeric) + `OneHotEncoder` (categorical) |
| **Feature Selection** | `SelectKBest(mutual_info_classif, k=20)` |
| **Model** | `LogisticRegression(class_weight="balanced")` |

### Performance (Current Run)

| Metric | Value |
|---|---:|
| **ROC-AUC** | 0.6374 |
| **Accuracy** | 0.6123 |
| **Class 0 Precision / Recall** | 0.954 / 0.614 |
| **Class 1 Precision / Recall** | 0.100 / 0.589 |

**Interpretation:**
- Severe class imbalance (6.77% late orders) — accuracy alone is misleading
- Model favors recall over precision for late orders (useful for risk triage)
- **Status:** Exploratory; not production-grade. Suitable for identifying risk patterns

##  Power BI Dashboard

**Dashboard Contents:**
- KPI cards: GMV, order count, AOV, on-time rate, avg review score
- Order count by state
- Payment type distribution
- Delivery delay buckets with worst-performing states
- Product category volume chart

**BI Model Spec:**
- **Main Fact:** `exports/fact_order_items.csv` (line-item grain)
- **Date Table:** `exports/dim_date.csv`
- **Relationship:** `dim_date[date]` → `fact_order_items[purchase_date]`
- **Optional Detail:** `exports/fact_order_payments_raw.csv`

**See detailed DAX measures & troubleshooting:** `power_bi/RELATIONSHIPS_AND_MEASURES.md`

##  Screenshots (Placeholders)

Add these after running notebooks:

**Power BI Dashboard:**
```markdown
![Final Dashboard](power_bi/Dashboard%20Screenshot.png)
![Power BI Data Model](power_bi/Data_model.png)
```

**EDA Notebook Outputs:**
```markdown
![EDA 01 - Dataset Overview](power_bi/screenshots/eda_01_dataset_overview.png)
![EDA 02 - Quality Audit](power_bi/screenshots/eda_02_quality_audit.png)
![EDA 03 - Monthly Revenue](power_bi/screenshots/eda_03_monthly_revenue.png)
![EDA 04 - Delivery Delay Analysis](power_bi/screenshots/eda_04_delivery_delay.png)
![EDA 05 - Payment & Review Distribution](power_bi/screenshots/eda_05_payment_review.png)
![EDA 06 - Category Insights](power_bi/screenshots/eda_06_category_insights.png)
```

**ML Notebook Outputs:**
```markdown
![ML 01 - Class Distribution](power_bi/screenshots/ml_01_class_distribution.png)
![ML 02 - Confusion Matrix](power_bi/screenshots/ml_02_confusion_matrix.png)
![ML 03 - ROC Curve](power_bi/screenshots/ml_03_roc_curve.png)
![ML 04 - Feature Importance (MI)](power_bi/screenshots/ml_04_feature_scores.png)
```

##  Definitions & Calculations

| Term | Definition |
|---|---|
| **GMV** | Sum of `line_revenue` (= `price` + `freight_value`) |
| **AOV** | Total GMV / Distinct order count |
| **Order Count** | Count of distinct `order_id` |
| **On-time** | Orders where `delivery_delay <= 0` (non-null delay only) |
| **Late** | Orders where `delivery_delay > 0` |
| **On-time Rate** | On-time orders / Total orders with known delay |

##  Reproducibility

To regenerate all outputs:

1. **Ensure** `data/` contains all original Olist CSVs
2. **Run** `brazilian-e-commerce-olist-end-to-end-analysis.ipynb` → generates `exports/`
3. **Run** `ml_late_prediction.ipynb` → generates ML visuals & metrics

**Dependencies:** See `requirements.txt`

##  License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

##  Contact & Attribution

- **Dataset:** Brazilian E-Commerce Public Dataset by Olist
- **Dataset Source:** [Kaggle](https://www.kaggle.com/olistbr/brazilian-ecommerce) or [Olist GitHub](https://github.com/olist)



