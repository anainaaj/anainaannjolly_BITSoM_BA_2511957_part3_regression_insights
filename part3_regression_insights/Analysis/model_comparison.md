# Model Comparison Report
**Retail Chain — Monthly Sales Regression Analysis**

---

## Overview

Four regression models were built to explain variation in `monthly_sales` across 50 stores over 4 months (320 observations). This document compares their performance, statistical validity, and business usefulness.

---

## Model Summaries

### Model 1 — Simple Regression: Footfall
| Item | Detail |
|------|--------|
| **Model Name** | Model 1 — Simple Regression (Footfall) |
| **Dependent Variable** | monthly_sales |
| **Independent Variable** | footfall |
| **R-Squared** | 0.7363 |
| **Adjusted R-Squared** | 0.7355 |
| **Coefficient** | £35.68 per visitor |
| **P-Value (footfall)** | < 0.001 |
| **Significant?** | Yes |

**Business Usefulness:** Footfall alone explains **73.6%** of the variation in monthly sales — the strongest single predictor found. Every additional visitor to a store is associated with approximately £35.68 more in monthly revenue. This makes footfall a powerful operational lever: investments in driving store traffic (events, location strategy, accessibility) are likely to yield measurable sales benefits.

**Limitations:** The model ignores store type, marketing investment, inventory levels, and regional differences. A store with high footfall but poor inventory availability may underperform this model's prediction.

---

### Model 2 — Simple Regression: Marketing Spend
| Item | Detail |
|------|--------|
| **Model Name** | Model 2 — Simple Regression (Marketing Spend) |
| **Dependent Variable** | monthly_sales |
| **Independent Variable** | marketing_spend |
| **R-Squared** | 0.1672 |
| **Adjusted R-Squared** | 0.1645 |
| **Coefficient** | £2.13 per £1 of spend |
| **P-Value (marketing_spend)** | < 0.001 |
| **Significant?** | Yes |

**Business Usefulness:** Marketing spend is statistically significant but explains only **16.7%** of sales variation. Each £1 invested in marketing is associated with approximately £2.13 in additional sales — a positive but modest return when viewed in isolation. This model is useful for understanding marketing ROI, but is insufficient on its own for sales forecasting.

**Limitations:** Does not control for store size, footfall, or store type. High-performing stores may receive larger marketing budgets, introducing reverse causality into this relationship.

---

### Model 3 — Simple Regression: Customer Rating
| Item | Detail |
|------|--------|
| **Model Name** | Model 3 — Simple Regression (Customer Rating) |
| **Dependent Variable** | monthly_sales |
| **Independent Variable** | customer_rating |
| **R-Squared** | 0.0007 |
| **Adjusted R-Squared** | -0.0024 |
| **Coefficient** | -£5,285 per 1-star increase |
| **P-Value (customer_rating)** | 0.6376 |
| **Significant?** | No |

**Business Usefulness:** On its own, customer rating is **not a statistically significant predictor** of monthly sales. The R-squared of just 0.07% suggests it has virtually no explanatory power in isolation. However, when combined with other variables in the multiple regression model, customer rating does become significant — suggesting it captures nuance that is only visible in a richer model.

**Limitations:** Rating alone is too noisy to drive sales predictions. Its weak simple-regression performance should not be used to dismiss customer experience investments.

---

### Model 4 — Multiple Regression (Selected Final Model) ★
| Item | Detail |
|------|--------|
| **Model Name** | Model 4 — Multiple Regression (Full Model) |
| **Dependent Variable** | monthly_sales |
| **Independent Variables** | footfall, marketing_spend, inventory_availability_pct, avg_discount_pct, customer_rating, store_Airport, store_High Street, store_Mall, region_North, region_South, region_West |
| **Reference Categories** | Store Type = Residential; Region = East |
| **R-Squared** | 0.8321 |
| **Adjusted R-Squared** | 0.8261 |
| **F-Statistic** | 138.6 (p < 0.001) |
| **Significant Variables** | footfall, marketing_spend, inventory_availability_pct, customer_rating, store_Airport, store_High Street, store_Mall, region_South, region_West |
| **Insignificant Variables** | avg_discount_pct (p=0.21), region_North (p=0.38) |

**Business Usefulness:** This is the **best-performing model**, explaining **83.2%** of monthly sales variation. It combines operational metrics, customer experience, store format, and regional context into a single framework. Leadership can use this to benchmark stores, identify underperformers, and prioritise investments across footfall, inventory, and marketing simultaneously.

**Limitations:** Does not capture external competition, economic conditions, or seasonality beyond the 4-month window. Discount policy was statistically insignificant, suggesting the impact of discounts on sales is more complex than a linear relationship captures.

---

## Comparative Performance Table

| Model | Type | R-Squared | Adj R² | Key Predictors | Business Use |
|-------|------|-----------|---------|----------------|--------------|
| Model 1 | Simple | 0.7363 | 0.7355 | footfall | Footfall benchmarking |
| Model 2 | Simple | 0.1672 | 0.1645 | marketing_spend | Marketing ROI |
| Model 3 | Simple | 0.0007 | -0.0024 | customer_rating | Not useful alone |
| **Model 4** | **Multiple** | **0.8321** | **0.8261** | All key drivers | **Primary forecasting model** |

---

## Final Model Selected: **Model 4 (Multiple Regression)**

**Reason for Selection:**
- Highest R-squared (83.2%) and adjusted R-squared (82.6%)
- Statistically significant at p < 0.001
- Captures the most complete picture of what drives sales
- Includes both numerical drivers (footfall, marketing, inventory, rating) and structural factors (store type, region)
- Provides actionable coefficients for multiple business levers simultaneously
