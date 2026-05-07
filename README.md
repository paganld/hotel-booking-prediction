# Hotel Booking Cancellation Prediction

**End-to-end ML project predicting hotel booking cancellations to reduce revenue loss**

Built by [Dwight Pagán-Lugo](https://github.com/paganld) · Machine Learning

---

## Overview

Hotel cancellations and no-shows are a major source of revenue loss in the hospitality industry. This project builds a predictive model to identify bookings at high risk of cancellation, enabling proactive overbooking strategies and targeted retention efforts.

The analysis follows the full data science workflow: business understanding, EDA, feature engineering, model training, and actionable recommendations.

## Context

A significant number of hotel bookings are called off due to cancellations or no-shows. Typical reasons include schedule changes, competing offers, and booking behavior patterns. Predicting these cancellations allows hotels to optimize inventory and reduce lost revenue.

## Approach

1. **Exploratory Data Analysis** — Booking patterns, seasonal trends, lead time analysis, cancellation rate by segment
2. **Feature Engineering** — Categorical encoding, date-based features, interaction terms
3. **Model Comparison** — Logistic Regression, Decision Tree, Random Forest, Gradient Boosting
4. **Evaluation** — ROC-AUC, precision-recall tradeoffs, business-impact framing
5. **Recommendations** — Actionable strategies based on model outputs

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3 |
| ML | Scikit-learn |
| Data | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |

## How to Run

```bash
pip install scikit-learn pandas numpy matplotlib seaborn
jupyter notebook Hotel_Booking_Prediction.ipynb
```

## License

MIT
