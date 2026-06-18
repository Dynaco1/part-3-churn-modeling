# Capstone Part 3: Churn Prediction Model & Model Card

This repository contains **Part 3** of the D2C Customer Churn Intelligence & Retention API project. In this phase, we build, evaluate, and interpret a machine-learning model to predict customer churn in the next 60 days.

## Repository Contents

*   `churn_model.ipynb`: Jupyter notebook showing feature preparation, train/validation/test split evaluation, baseline model, XGBoost classifier training, feature importance plotting, and model serialization.
*   `model.pkl`: Serialized Scikit-learn Pipeline wrapper containing preprocessing steps (imputer, scaler, one-hot encoder) and the trained XGBoost model.
*   `metrics.json`: Exported validation and test set classification metrics.
*   `error_analysis.md`: Detailed analysis of False Positive and False Negative predictions using 10 specific holdout test case customer profiles.
*   `model_card.md`: Structured model card describing the model's intended use, data, performance, limitations, ethical risks, and monitoring needs.
*   `requirements.txt`: Python package requirements.
*   `images/`: Pre-generated feature importance and ROC curve plots.

## Model Summary & Performance

*   **Final Model Architecture:** Preprocessing Pipeline + XGBoost Classifier.
*   **Evaluation Metrics (Holdout Test Set):**
    *   **Accuracy:** 80.65%
    *   **Precision:** 80.84%
    *   **Recall:** 80.36%
    *   **F1-Score:** 0.8060
    *   **ROC-AUC:** 0.8727
*   **Key Drivers:** Purchase recency and web activity (session frequency, days since last visit) are the strongest indicators of churn risk.

## Installation & Setup

1.  Make sure you have Python 3.11+ installed.
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Loading and Using the Model

You can load the saved Scikit-learn pipeline in Python using `pickle`:

```python
import pickle
import pandas as pd

# Load pipeline
with open('model.pkl', 'rb') as f:
    model = pickle.load(f)

# Sample customer payload
new_data = pd.DataFrame([{
    'city_tier': 'Tier 1',
    'age_group': '25-34',
    'acquisition_channel': 'Google Search',
    'loyalty_tier': 'Silver',
    'preferred_category': 'Skin Care',
    'marketing_consent': 'Yes',
    'recency_days': 45,
    'frequency_180d': 2,
    'monetary_180d': 1200.50,
    'return_rate_180d': 0.0,
    'avg_discount_pct_180d': 0.15,
    'avg_rating_180d': 4.0,
    'category_diversity_180d': 2,
    'ticket_count_90d': 1,
    'negative_ticket_rate_90d': 0.0,
    'avg_resolution_hours_90d': 4.5,
    'days_since_signup': 120,
    'sessions_30d': 8,
    'product_views_30d': 20,
    'cart_adds_30d': 2,
    'wishlist_adds_30d': 1,
    'abandoned_carts_30d': 1,
    'email_opens_30d': 5,
    'campaign_clicks_30d': 1,
    'last_visit_days_ago': 4
}])

# Get churn probability
probability = model.predict_proba(new_data)[0][1]
print(f"Churn Probability: {probability:.2%}")
```
To run the notebook:
```bash
jupyter notebook churn_model.ipynb
```
