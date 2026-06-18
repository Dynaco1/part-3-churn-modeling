# Model Card — D2C Customer Churn Prediction Model

This model card documents the specifications, performance, and responsible deployment guidelines for the D2C Customer Churn Classifier.

---

## 1. Model Details
*   **Model Name:** D2C Churn Risk Scorer
*   **Model Type:** Gradient Boosted Decision Trees (XGBoost Classifier)
*   **Version:** 1.0.0
*   **Release Date:** June 16, 2026
*   **Framework:** Scikit-learn Pipeline wrapper around XGBoost (version 3.2.0)
*   **Artifacts:** Serialized Pipeline (`model.pkl`) combining imputers, scalers, encoders, and the classifier.

---

## 2. Intended Use
*   **Intended User:** Internal D2C marketing and customer retention teams.
*   **Intended Application:** Scoring customers to determine their probability of churn (no purchases in the next 60 days) to trigger retention interventions.
*   **Out of Scope:** Predicting long-term brand affinity (beyond 60 days) or predicting product-level recommendations. Should not be used for automatic account suspension or user-facing pricing changes.

---

## 3. Training & Validation Data
*   **Source:** Merged customer profiles, historical orders (pre-snapshot only), support ticket logs (90-day window), and web app sessions (30-day window).
*   **Reference Snapshot Date:** `2025-09-30`
*   **Data Splits:**
    *   *Train Set:* 1,728 customers (72%)
    *   *Validation Set:* 336 customers (14%)
    *   *Test Set:* 336 customers (14%)
*   **Class Balance:** Retained (53%), Churned (47%). Highly balanced.

---

## 4. Performance Metrics (Holdout Test Set)

Evaluated at a default classification threshold of **0.50**:

| Metric | Score | Detail |
|---|---|---|
| **Accuracy** | 80.65% | Proportions of correct risk assessments. |
| **Precision** | 80.84% | Of those predicted to churn, 80.8% actually do. |
| **Recall (Sensitivity)** | 80.36% | Captures 80.4% of all churning customers. |
| **F1-Score** | 0.8060 | Harmonic mean of precision and recall. |
| **ROC-AUC** | 0.8727 | Overall classification power across thresholds. |

---

## 5. Factors & Feature Importance

The top features driving predictions are:
1.  **`recency_days` (25.1%):** Days since last purchase.
2.  **`last_visit_days_ago` (17.7%):** Days since last digital platform session.
3.  **`monetary_180d` (8.8%):** Total gross spend in the last 180 days.
4.  **`frequency_180d` (5.7%):** Number of orders in the last 180 days.
5.  **`days_since_signup` (4.8%):** Account age.

---

## 6. Limitations & Caveats
*   **Silent Churn:** The model struggle with "silent churners" (e.g. `CUST00184` who had very recent purchases but churned due to unlogged physical order issues).
*   **Discount Dependency:** The model relies on `avg_discount_pct_180d`, which may cause it to overestimate risk for bargain hunters who are simply waiting for a sale rather than leaving the brand.
*   **Temporal Stability:** Trained on data up to September 2025. Seasonal trends (e.g. Diwali/black Friday sales) may temporarily skew predictions.

---

## 7. Ethical Considerations & Responsible Use
*   **Bias Check:** We must monitor if the model disproportionately targets certain demographics (like age groups or tier categories) with aggressive discount coupon spam.
*   **Privacy:** No personal identifiable information (PII) like names, phone numbers, or exact addresses are used as features.
*   **Responsible Intervention:** The retention team should use the probability scores to provide positive re-engagement (helpful routines, apology calls) rather than restricting services or raising prices for at-risk users.

---

## 8. Monitoring & Maintenance Plan
*   **Drift Detection:** Monitor feature distribution (specifically `recency_days` and `sessions_30d`) every 30 days to detect shift in baseline customer activity.
*   **Prediction Distribution:** Track the proportion of high-risk users over time. A sudden surge indicates a macro-level shipping or product issue.
*   **Retraining Trigger:** Retrain the model every 90 days with fresh rolling snapshots to maintain temporal accuracy.
