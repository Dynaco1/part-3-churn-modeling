# Error Analysis & Classification Trade-offs

This document presents a detailed audit of the errors made by our churn-prediction model on the holdout Test set, along with a business analysis of error trade-offs.

---

## 1. Business Trade-offs: False Positives vs. False Negatives

When classifying customer churn risk, different errors carry different operational costs:

*   **False Negatives (FN) — Model predicts "Will Stay", but the customer Churns:**
    *   *Business Risk:* **High.** The customer leaves the brand silently. We miss the window of opportunity to intervene. Replacing them requires customer acquisition costs (CAC) which are 5x more expensive than retention.
    *   *Operational Cost:* Loss of future Customer Lifetime Value (LTV).
*   **False Positives (FP) — Model predicts "Will Churn", but the customer Stays:**
    *   *Business Risk:* **Moderate.** The customer receives retention attention (e.g., re-engagement emails or discount coupons) when they would have purchased anyway.
    *   *Operational Cost:* Margin dilution due to unnecessary discounting, and potential marketing fatigue.

### Operational Threshold Calibration:
By default, the decision threshold is set to **0.50**. If our retention campaigns are low-cost (e.g., automated email nudges), we should lower the threshold to **0.40** to increase recall (capturing more False Negatives). If our campaign involves high-cost interventions (e.g., free shipping or physical gifts), we should raise the threshold to **0.60** to increase precision (avoiding False Positives).

---

## 2. In-Depth Case Studies of Classification Errors (Test Split)

We analyze 10 specific customer IDs from our holdout Test dataset where our XGBoost model failed.

### A. False Positives (Model predicted Churn, but they remained Active)

These are dormant customers whom the model expected to leave, but who reactivated and purchased in the target window.

1.  **CUST01246 (Predicted Probability: 93.03% Churn | Actual: Retained/0)**
    *   *Behavioral Metrics:* Recency: 262 days, Frequency: 0, Spend: ₹0.0, Sessions: 1, Last Visit: 60 days ago.
    *   *Why the Model Failed:* With a 262-day order gap and only 1 website session in 30 days, the model was mathematically certain of churn.
    *   *Why They Stayed:* This customer likely reactivated due to a seasonal campaign, holiday promotion, or transactional need (buying once a year).
2.  **CUST01017 (Predicted Probability: 92.22% Churn | Actual: Retained/0)**
    *   *Behavioral Metrics:* Recency: 133 days, Frequency: 2, Spend: ₹1,167.28, Sessions: 3, Last Visit: 13 days ago.
    *   *Why the Model Failed:* A 133-day order gap and low session frequency (3) triggered high risk.
    *   *Why They Stayed:* They visited 13 days prior to the snapshot, showing late-stage reactivation intent, and purchased shortly after the snapshot.
3.  **CUST01370 (Predicted Probability: 91.71% Churn | Actual: Retained/0)**
    *   *Behavioral Metrics:* Recency: 161 days, Frequency: 2, Spend: ₹1,246.04, Sessions: 2.
    *   *Why the Model Failed:* Inactive for 161 days with very low digital engagement.
    *   *Why They Stayed:* Seasonal or campaign-driven reactivation.
4.  **CUST00437 (Predicted Probability: 91.61% Churn | Actual: Retained/0)**
    *   *Behavioral Metrics:* Recency: 151 days, Spend: ₹729.22, Sessions: 0.
    *   *Why the Model Failed:* 151 days order recency and absolute zero digital activity.
    *   *Why They Stayed:* Spontaneous reactivation.
5.  **CUST01325 (Predicted Probability: 90.59% Churn | Actual: Retained/0)**
    *   *Behavioral Metrics:* Recency: 186 days, Sessions: 1.
    *   *Why the Model Failed:* 186-day order gap and 1 session.
    *   *Why They Stayed:* Reactivated in the next 60 days.

---

### B. False Negatives (Model predicted Retained, but they Churned)

These are active, high-spend customers whom the model expected to stay, but who suddenly churned.

6.  **CUST00184 (Predicted Probability: 3.68% Churn | Actual: Churned/1)**
    *   *Behavioral Metrics:* Recency: 14 days, Frequency: 3, Spend: ₹2,456.91, Sessions: 6, Last Visit: 6 days ago.
    *   *Why the Model Failed:* They ordered 14 days ago, spent heavily (₹2,456.91), and were digitally active. The model assigned an extremely low churn risk of 3.68%.
    *   *Why They Left:* This is a classic "silent churner". They likely had a poor product experience or packaging damage on their last order but did not file a support ticket, choosing to switch to a competitor instead.
7.  **CUST01655 (Predicted Probability: 5.91% Churn | Actual: Churned/1)**
    *   *Behavioral Metrics:* Recency: 13 days, Frequency: 2, Spend: ₹1,358.99, Sessions: 2.
    *   *Why the Model Failed:* Extremely recent purchase (13 days) and solid spend.
    *   *Why They Left:* They may have only needed products for a one-off occasion, or experienced immediate post-purchase dissatisfaction.
8.  **CUST01990 (Predicted Probability: 7.94% Churn | Actual: Churned/1)**
    *   *Behavioral Metrics:* Recency: 59 days, Frequency: 4, Spend: ₹3,877.77, Sessions: 11, Last Visit: 7 days ago.
    *   *Why the Model Failed:* Very frequent buyer (4 orders) with high spend and active digital browsing.
    *   *Why They Left:* They might have stockpiled products (slower replenishment cycle) or had an unlogged delivery delay.
9.  **CUST02060 (Predicted Probability: 9.13% Churn | Actual: Churned/1)**
    *   *Behavioral Metrics:* Recency: 23 days, Frequency: 2, Spend: ₹1,331.01.
    *   *Why the Model Failed:* Active purchaser within 30 days.
    *   *Why They Left:* Competitor switching or sudden disengagement.
10. **CUST01253 (Predicted Probability: 9.64% Churn | Actual: Churned/1)**
    *   *Behavioral Metrics:* Recency: 99 days, Frequency: 2, Spend: ₹2,035.62, Sessions: 13, Last Visit: 27 days ago.
    *   *Why the Model Failed:* High spend and high digital engagement (13 sessions).
    *   *Why They Left:* They were browsing (13 sessions) but did not find what they wanted, leading to cart abandonment and eventual churn.
