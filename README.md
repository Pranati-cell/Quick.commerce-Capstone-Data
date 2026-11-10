# Quick Commerce Analytics Capstone Project

**FAST. THEN WHAT? — Exploring the Relationship Between Delivery Performance, Customer Loyalty, and Business Sustainability**

This project analyses order-level quick-commerce data for **2024 and 2025** to study service reliability, cancellations, delivery performance, customer ratings, and recorded engagement indicators. It aims to support operational recommendations for the platforms represented in the data.

Customer loyalty and business sustainability provide the strategic context. The available fields support engagement proxies and order-value analysis; they do not directly measure customer retention or business profitability.

## Contents

- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset directory and access](#dataset-directory-and-access)
- [Data dictionary](#data-dictionary)
- [System architecture](#system-architecture)
- [Folder architecture](#folder-architecture)
- [Tools and technologies](#tools-and-technologies)
- [Team members](#team-members)

## Problem statement

Using 2024 and 2025 order-level data, this project will enable Heads of Operations and Customer Experience in quick-commerce firms to prioritise service-reliability improvements by identifying factors associated with cancellations, delivery performance and customer ratings, assessing changes in recorded engagement indicators, and developing a cancellation-risk model that targets at least twice the random-selection precision within the highest-risk 20% of 2025 orders.

The predictive target and evaluation criteria are project goals, not achieved results. The 20% review capacity is an academic evaluation assumption.

## Objectives

1. Compare monthly and annual cancellation, return, delivery-duration and rating indicators across 2024 and 2025.
2. Examine associations between order characteristics, discounts, delivery conditions and service outcomes.
3. Describe recorded customer engagement indicators without interpreting them as observed retention or churn.
4. Develop a cancellation-risk model using 2024 data and evaluate its performance on 2025 orders.
5. Produce a Power BI dashboard and prioritised recommendations supported by the analysis.

## Dataset directory and access

**Unit of analysis:** one order record. Raw rows must be checked for duplicates before they are treated as distinct orders.

**Shared dataset location:** [Google Drive dataset folder](https://drive.google.com/drive/folders/1yh9XNqFlLSAstHjn4ds3_lHArONSw6d6).

The repository's [Datasets](./Datasets) file points to an external archive described as covering 2015–2025. The current analytical scope uses only the 2024 and 2025 files. `Datasets` is a text file, not a directory.

| Dataset | Period | Raw rows | Source fields | Role in this project |
| --- | --- | ---: | ---: | --- |
| `qcommerce_orders_2024.csv` | January–December 2024 | 1,900,000 | 34 | Historical analysis, model training and validation |
| `qcommerce_orders_2025.csv` | January–December 2025 | 2,500,000 | 34 | Year-on-year comparison and final model evaluation |
| Other annual files described in `Datasets` | 2015–2023 | Not profiled for this scope | Not verified | Outside the current analysis |

The revised charter's inspection of the local source copies on **10 November 2026** records 4,400,000 raw rows in total. The 2025 file contains 1,250,000 repeated copies of orders; removing exact duplicates leaves **3,150,000 candidate orders across both years**, before other audit exclusions. These are source-inspection counts, not the size of a completed combined cleaned release.

Both annual files share the 34-column schema documented below. Platform labels observed in both include Blinkit, Zepto, Swiggy Instamart, BigBasket BB Now and Flipkart Minutes. These labels do not establish that the data were supplied or verified by those companies.

### Access and provenance notes

- Raw CSV files are stored externally and are not committed to this repository.
- The shared Drive folder could not be verified through the connected account during this documentation update. The schema was checked against the project's local 2024 and 2025 copies; equivalence with the shared copies still needs confirmation.
- Publisher, original source URL, licence, collection or generation method, and whether the records are real or synthetic remain unverified.
- Use the data for the stated academic purpose. Confirm source permissions before redistributing row-level records; publish aggregated findings where appropriate.
- There is no persistent customer identifier or cost/margin data. Do not infer customer-level churn, retention, lifetime value, profitability, market share, or causal promotion effects from these fields alone.

## Data dictionary

The following dictionary covers **all 34 source columns**, using the exact CSV headers. Types and validation rules describe the intended analytical representation after parsing; raw CSV values can be blank or malformed. Examples are illustrative observed labels, not an exhaustive list of permitted values. Currency fields use Indian rupees (INR).

### Identifiers and calendar fields

| Field | Analytical type | Definition / units | Validation and use |
| --- | --- | --- | --- |
| `order_id` | String | Identifier assigned to an order | Required analysis key; check uniqueness across files after exact deduplication. Not a customer ID or model input. |
| `datetime` | Datetime | Order timestamp, formatted `YYYY-MM-DD HH:MM:SS` | Must parse and fall within the source year. Timezone is unspecified. |
| `date` | Date | Order date, formatted `YYYY-MM-DD` | Must agree with the date portion of `datetime`. |
| `year` | Integer | Calendar year | 2024 or 2025 in the current scope; reconcile with `datetime`. |
| `month` | Integer | Calendar month | 1–12; reconcile with `datetime`. |
| `month_name` | String | English month name | Must agree with `month` and `datetime`. |
| `day` | Integer | Day of the month | Valid day for the recorded month and year. |
| `day_of_week` | String | English weekday name | Recompute from a valid timestamp where inconsistent. |
| `hour` | Integer | Hour of order placement | 0–23; timezone is unspecified. |
| `is_weekend` | Binary integer | Weekend indicator | Analytical convention: 1 for Saturday/Sunday, otherwise 0; reconcile with timestamp. |
| `is_festive_season` | Binary integer | Publisher-defined festive-season indicator | Expected 0/1; the publisher's festival calendar is unverified. |

### Platform, location and order-value fields

| Field | Analytical type | Definition / units | Validation and use |
| --- | --- | --- | --- |
| `app` | Categorical string | Recorded quick-commerce platform | Examples: Blinkit, Zepto, Swiggy Instamart. Candidate predictor and reporting segment. |
| `city` | Categorical string | City associated with the order | Standardise labels; candidate predictor and reporting segment. |
| `city_tier` | Categorical string | Publisher's city-tier classification | Observed labels: Tier 1, Tier 2, Tier 3. No authoritative mapping supplied. |
| `category` | Categorical string | Product category assigned to the order | Examples: Dairy & Eggs, Household, Groceries & Staples. A single order-level label does not supply item-level basket contents. |
| `items_ordered` | Integer | Number of items in the order | At least 1; reject or flag non-integer and invalid values. |
| `order_amount_rs` | Decimal | Recorded basket amount before discount, INR | Nonnegative; basket value is not platform revenue or profit. |
| `discount_rs` | Decimal | Recorded discount amount, INR | Nonnegative; flag discounts above basket value. Funding party is unknown. |
| `final_amount_rs` | Decimal | Recorded amount after discount, INR | Check against `order_amount_rs - discount_rs`; delivery fee appears separately. Do not assume this is total customer spend. |
| `delivery_fee_rs` | Decimal | Recorded delivery charge, INR | Nonnegative; a fee is not a delivery-cost measure. |
| `payment_mode` | Categorical string | Payment method | Examples: UPI, Credit Card, Cash on Delivery, Wallet. Candidate predictor if known when scoring. |
| `promo_code_used` | Categorical string | Recorded promotion type | Examples: Bank Offer, Referral, No Promo. This is a category, not a Boolean; blank does not mean No Promo. |

### Delivery and outcome fields

| Field | Analytical type | Definition / units | Validation and use |
| --- | --- | --- | --- |
| `delivery_slot` | Categorical string | Recorded delivery interval | Examples: Under 10 min, 10-20 min, 60+ min. Use as a predictor only after confirming availability at order placement; not a verified SLA. |
| `delivery_time_min` | Decimal | Realised delivery duration, minutes | Positive when valid. Post-outcome diagnostic; exclude from cancellation predictors. |
| `dark_store_id` | String | Recorded dark-store identifier | Do not assume global uniqueness or verified physical identity. Use platform and city when forming aggregation keys. |
| `order_status` | Categorical string | Recorded order outcome | Delivered, Cancelled or Returned. Source of the cancellation target; exclude from predictors. |
| `cancel_return_reason` | Categorical string | Recorded cancellation or return reason | Missingness may be structural for delivered orders. Post-outcome; exclude from predictors. |
| `customer_rating` | Decimal | Recorded customer rating | Expected range 1–5; missing is not zero. Post-outcome; exclude from cancellation predictors. |
| `estimated_delivery_distance_km` | Decimal | Recorded estimated delivery distance, kilometres | Nonnegative; predictor eligibility depends on when the estimate became available. |

### Customer and engagement fields

| Field | Analytical type | Definition / units | Validation and use |
| --- | --- | --- | --- |
| `age_group` | Categorical string | Recorded age band | Examples: 18-24, 25-34, 55+. Reserve for descriptive/bias checks, not the default prediction model. |
| `gender` | Categorical string | Recorded gender category | Observed labels include Female, Male, Other. Reserve for descriptive/bias checks. |
| `user_type` | Categorical string | Publisher-defined customer segment | New User, Returning User, Premium User. Definition and as-of timing require verification before predictive use. |
| `customer_lifetime_orders` | Integer | Recorded cumulative-order indicator | Nonnegative integer. Engagement proxy; exclude from predictors until as-of timing is verified. |
| `days_since_last_order` | Integer | Recorded recency indicator, days | Nonnegative integer. No persistent customer ID or as-of definition; not a measured retention outcome. |

### Planned derived variables

These are proposed analytical fields, **not additional columns in the original source CSVs**.

| Derived field | Definition | Purpose / leakage control |
| --- | --- | --- |
| `is_cancelled` | 1 if status is Cancelled; 0 if Delivered or Returned | Primary target. Unknown statuses must be resolved or excluded; Returned is non-cancelled, not successful fulfilment. |
| `is_returned` | 1 if status is Returned; 0 for the other valid statuses | Separate outcome diagnostic; never a cancellation predictor. |
| `discount_rate` | Discount divided by basket amount, only when basket amount > 0 and 0 ≤ discount ≤ basket amount | Candidate predictor; otherwise missing. |
| `has_recorded_discount` | 1 if valid discount > 0, 0 if zero, missing if unknown | Candidate predictor; does not establish promotional effectiveness. |
| `has_promo_label` | 0 for No Promo, 1 for another observed promotion label, missing if unknown | Keeps promotion labels distinct from recorded discount amounts. |
| `year_month` | Year and month extracted from a valid timestamp | Reporting dimension for monthly comparisons. |
| `store_key` | Platform + city + dark-store identifier, only when all are present | Aggregation key; not a default predictor. |
| `source_year`, `source_file`, `source_row_number` | Source-file year, filename, and original one-based data-row position | Provenance and traceability; exclude from predictors. |
| `split_period` | Train: Jan–Sep 2024; validation: Oct–Dec 2024; test: 2025 | Partition metadata; exclude from predictors. |

### Data-quality and modelling rules

- Align the annual schemas and append rows. Do not join the years as a customer panel.
- Remove exact duplicate rows before aggregation and partitioning. Investigate conflicting records with the same order ID rather than retaining one arbitrarily.
- Standardise missing-value markers and category labels; retain a log of exclusions and corrections. Do not replace structural missing values with zero.
- Validate dates, numeric domains, order status and amount arithmetic. Flag unusual values and document the treatment instead of automatically deleting every outlier.
- Fit learned imputation, encoding and other preprocessing on development data only.
- Only information available at order placement is eligible for cancellation prediction. Exclude realised delivery time, ratings, cancellation reasons, outcomes and outcome-related missingness indicators.
- Report cancellation and return rates separately over eligible orders. Report delivery-duration and rating summaries for Delivered orders with valid observations, disclosing denominators and missingness.

## System architecture

This is the **planned offline analytical workflow**, aligned with the revised two-year charter. The repository currently holds documentation and placeholder folders; it does not yet contain the implemented pipeline, trained models or dashboard. No live application or production scoring service is implied.

```mermaid
flowchart TD
    A["2024 and 2025 source CSVs"] --> B["Schema and quality audit"]
    B --> C["Deduplication and cleaning"]
    B --> Q["Audit log and exclusions"]
    C --> D["Versioned analytical data"]
    D --> E["Monthly and annual analysis"]
    D --> F["2024 model development"]
    F --> G["Frozen model and preprocessing"]
    D --> H["2025 evaluation data"]
    G --> I["Final evaluation"]
    H --> I
    E --> J["Power BI dashboard and reports"]
    I --> J
    Q --> J
```

| Layer | Responsibility | Expected output |
| --- | --- | --- |
| Source and ingestion | Read both annual CSVs, record file hashes and provenance, align fields | Traceable source register and common schema |
| Quality and preparation | Audit missingness, duplicates, invalid values and coverage; retain exclusion reasons | Versioned cleaned data, audit tables and feature log |
| Exploratory analysis | Compare months, years, platforms, cities and order segments with consistent denominators | Descriptive tables, visualisations and association findings |
| Model development | Train on Jan–Sep 2024; validate on Oct–Dec 2024; compare logistic regression, decision tree and random forest | Selected model specification and documented preprocessing |
| Final evaluation | Freeze choices, refit on all 2024 data, then evaluate once on 2025 | Average precision, Lift@20%, precision/recall at review capacity, calibration and subgroup/monthly errors |
| Communication | Reconcile dashboard measures to analytical tables and explain evidence and limitations | Power BI dashboard, final report and operational recommendations |

**Evaluation target:** Lift@20% ≥ 2.0, where Lift@20% is the cancellation precision among the highest-risk 20% of test orders divided by cancellation prevalence in the same test population. The proposed candidate-model average precision target is at least 1.10 times the logistic-regression baseline. Report unmet targets honestly; no model performance is claimed in this README.

**Technology flow:** Python, Pandas and NumPy support preparation and analysis; scikit-learn is proposed for modelling; Power BI supports the dashboard; Excel supports inspection; GitHub records code and documentation changes.

## Folder architecture

### Current repository directory

The following inventory reflects `main` at the time of this README update. Only the two folders shown below currently exist.

| Location | Type | Current purpose / contents |
| --- | --- | --- |
| [README.md](./README.md) | File | Project overview, dataset directory, data dictionary and architecture |
| [Datasets](./Datasets) | File | External dataset-location note covering the wider 2015–2025 archive |
| [.gitignore](./.gitignore) | File | Git exclusion rules |
| [notebooks/](./notebooks/) | Folder | Notebook workspace; currently contains only `README.md` |
| [notebooks/README.md](./notebooks/README.md) | File | Description of the intended notebook contents |
| [reports/](./reports/) | Folder | Report workspace; currently contains only `README.md` |
| [reports/README.md](./reports/README.md) | File | Description of intended reports, presentations and supporting documentation |

### Proposed folder architecture for implementation

The paths below are a plan for organising future work. They have **not** been created by this documentation update. The existing `notebooks/` and `reports/` folders remain the starting points.

| Planned path | Contents | Relationship to the workflow |
| --- | --- | --- |
| `data/README.md` | Access instructions, source register and version references | Explains how authorised team members obtain data |
| `data/raw/` | Unmodified local copies of the annual CSVs | Ingestion input; exclude row-level data from Git unless redistribution is authorised |
| `data/processed/` | Versioned cleaned files and approved analytical extracts | Preparation output and analysis/model input |
| `data/dictionaries/` | Machine-readable source dictionary and feature-engineering log | Definitions kept consistent with this README |
| `notebooks/` | Ordered notebooks for audit, EDA, model development and evaluation | Records exploratory work and analytical decisions |
| `src/` | Reusable preparation, feature, training and evaluation scripts | Reproducible pipeline logic |
| `config/` | Paths, split dates and model settings | Central configuration without credentials |
| `models/` | Versioned fitted preprocessing and model artifacts | Links an evaluated model to its training configuration |
| `reports/audit/` | Quality tables, exclusions, datasheet and audit report | Evidence for data-quality decisions |
| `reports/figures/` | Figures and approved aggregated tables | Inputs to reports and presentations |
| `reports/final/` | Charter, final report, model card and slides | Academic deliverables |
| `dashboards/` | Power BI file and measure definitions | Management-facing presentation of results |
| `tests/` | Schema, key-uniqueness, split-boundary and reconciliation checks | Verification of the implemented pipeline |
| `requirements.txt` | Pinned Python package versions | Reproducible software environment |

## Tools and technologies

| Tool | Intended role |
| --- | --- |
| Python | Data preparation, analysis and modelling |
| Pandas / NumPy | Tabular processing and numerical calculations |
| Jupyter Notebook | Exploratory analysis and documented experiments |
| scikit-learn (proposed) | Preprocessing, classification and model evaluation |
| Power BI | Interactive dashboard and reporting |
| Excel | Data inspection and supporting review |
| GitHub | Version control, documentation and collaboration |

## Team members

- M. L. Pranati
- Manav Chopra
- Mitali Lackhwani

---

**Documentation updated:** 10 November 2026. Scope and model design follow the revised 2024–2025 project charter. Source headers and example categories were checked against local annual CSV copies. Current repository paths were verified against `main`; planned components and results are explicitly identified above.
