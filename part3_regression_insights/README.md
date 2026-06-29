# PART 3: Regression- Based Business Insights And Model Interpretation

---

## 1. Business Problem Summary

The leadership team of a retail chain wants to understand **what factors are driving monthly sales performance** across their stores. They are considering business actions such as:
- Increasing marketing spend
- Improving inventory availability
- Changing discounting strategy
- Reallocating staff
- Prioritising certain store formats or regions

This analysis uses **linear regression** to identify which factors are most strongly associated with monthly sales and provide an evidence-based business recommendation to leadership.

---

## 2. Dataset Description

| Property | Detail |
|----------|--------|
| **Source File** | `business_regression_data.xlsx` |
| **Records** | 320 (50 stores × 4 months: Jan–Apr 2025) |
| **Total Variables** | 14 |

### Data Cleaning (Cleaned Data sheet)
A separate **Cleaned Data** sheet was created from the original - the original was never modified. The following cleaning steps were applied:

| Issue | Column | Action |
|-------|--------|--------|
| 8 missing values | `customer_rating` | Imputed with column median (3.8) |
| 6 missing values | `competitor_distance_km` | Imputed with column median (~4.0 km) |
| Date formatting | `month` | Formatted as YYYY-MM-DD |
| Excluded from model | `monthly_profit` | Derived from sales - would cause data leakage |
| Excluded from model | `store_id`, `month` | Identifiers, not predictors |

---

## 3. Dependent and Independent Variables

### Dependent Variable (Y)
| Variable | Type | Description |
|----------|------|-------------|
| `monthly_sales` | Numerical (£) | Total monthly revenue per store ( what we are trying to predict and explain) |

### Independent Variables (Predictors Used)
| Variable | Type | Notes |
|----------|------|-------|
| `footfall` | Numerical | Number of customers visiting the store per month |
| `marketing_spend` | Numerical (£) | Monthly marketing expenditure per store |
| `inventory_availability_pct` | Numerical (%) | Percentage of inventory in stock and available |
| `avg_discount_pct` | Numerical (%) | Average discount offered - included but turned out not significant |
| `customer_rating` | Numerical (1–5) | Customer satisfaction rating |
| `store_type` | Categorical → dummy variables | Airport, High Street, Mall (reference: Residential) |
| `region` | Categorical → dummy variables | North, South, West (reference: East) |

### Variables Excluded
| Variable | Reason |
|----------|--------|
| `monthly_profit` | Data leakage : it is calculated from monthly_sales |
| `store_id` | Identifier only |
| `month` | Only 4 time points - insufficient for time modelling |
| `staff_count` | Correlated with store size; deprioritised |
| `holiday_flag` | Limited variation across 4-month window |
| `competitor_distance_km` | Not significant in full model context |

---

## 4. Regression Approach

Three models were built using Excel's Data Analysis ToolPak:

| Model | Type | Predictor(s) |
|-------|------|-------------|
| Model 1 | Simple Regression | `footfall` only |
| Model 2 | Simple Regression | `marketing_spend` only |
| Model 3 | Multiple Regression | All key numerical predictors + dummy variables |



Each model uses `monthly_sales` as the dependent variable. Models are evaluated on R-squared, adjusted R-squared, coefficient p-values, and business interpretability.

---

## 5. Dummy Variable Approach

Two categorical variables were converted into dummy variables for use in regression:

### Store Type (4 categories → 3 dummies)
**Reference Category: Residential** (omitted)

| Dummy Variable | Value = 1 when… |
|---------------|-----------------|
| `store_Airport` | Store is an Airport store |
| `store_High Street` | Store is a High Street store |
| `store_Mall` | Store is a Mall store |

### Region (4 categories → 3 dummies)
**Reference Category: East** (omitted)

| Dummy Variable | Value = 1 when… |
|---------------|-----------------|
| `region_North` | Store is in the North region |
| `region_South` | Store is in the South region |
| `region_West` | Store is in the West region |

Including all categories creates perfect multicollinearity (the "dummy variable trap"). The dropped (reference) category is represented by the intercept. All dummy coefficients express the *difference* from the reference category, holding all other variables constant.

---

## 6. Model Comparison Summary

| Model | Predictors | R-Squared | Adj R² | Significant Variables | Selected? |
|-------|-----------|-----------|--------|-----------------------|-----------|
| Model 1 (Simple) | footfall | 0.7363 | 0.7355 | footfall (p<0.001) | No |
| Model 2 (Simple) | marketing_spend | 0.1672 | 0.1645 | marketing_spend (p<0.001) | No |
| **Model 3 (Multiple)** | footfall, marketing_spend, inventory_avail, avg_discount, customer_rating + 6 dummies | **0.8321** | **0.8261** | 9 of 11 predictors | **Yes** |

**Not significant in Model 3:** `avg_discount_pct` (p=0.21) and `region_North` (p=0.38) - retained in the model but should not be over-interpreted.

---

## 7. Final Model Selected

**Model 4 — Multiple Regression**

```
Monthly Sales = £49,913
    + £34.00  × Footfall
    + £1.20   × Marketing Spend (£)
    + £3,002  × Inventory Availability (%)
    − £45,709 × Avg Discount (%)          [not significant]
    + £13,627 × Customer Rating
    + £41,880 × store_Airport
    + £18,093 × store_High Street
    + £29,086 × store_Mall
    + £6,185  × region_North              [not significant]
    + £18,685 × region_South
    + £18,111 × region_West
```

**R² = 0.8321 | Adjusted R² = 0.8261 | F-statistic = 138.6 (p < 0.001)**

**Why Model 3?**
- Highest explanatory power at 83.2% of sales variation
- 9 out of 11 predictors are statistically significant
- Captures footfall, marketing, inventory, customer experience, store format and region in one framework
- Each coefficient translates directly into a business action leadership can prioritise

---

## 8. Business Recommendation

| Priority | Action | Estimated Impact |
|----------|--------|-----------------|
| **1** | Drive footfall at low-traffic stores | ~£34,000 per +1,000 monthly visitors |
| **2** | Improve inventory availability to 90%+ | ~£3,002/month per 1% improvement |
| **3** | Expand Airport and Mall format stores | £29,000–£42,000 structural monthly advantage vs Residential |
| **4** | Improve customer ratings at stores below 3.5 stars | ~£13,627/month per 1-star improvement |
| **5** | Maintain (not dramatically increase) marketing spend | £1.20 return per £1 — positive but modest ROI |
| **6** | Do not rely on discounting as a primary growth lever | Statistically insignificant in this dataset |

**Key finding:** Footfall is the dominant driver of monthly sales by a significant margin. Leadership's highest-ROI investment is anything that drives more customers through the door - location strategy, local events, accessibility improvements, and loyalty programmes.

---

## 9. Assumptions and Limitations

### Regression Assumptions Made
- Relationships between predictors and sales are approximately **linear**
- Observations across stores and months are treated as **independent**
- Residuals are assumed to be approximately **normally distributed**
- **Constant variance** of residuals across the range of predicted values

### Key Limitations
| Limitation | Detail |
|------------|--------|
| Short time window | Only 4 months of data - full seasonality not captured |
| Sample size | 50 stores - adequate but a larger sample would improve reliability of dummy variable estimates |
| Missing variables | Staff quality, store age, local demographics, and competitor behaviour are not in the dataset |
| Correlation ≠ causation | All findings are associations - regression cannot prove that changing a variable *causes* a change in sales |
| Reverse causality risk | High-performing stores may receive larger marketing budgets, making the marketing coefficient upwardly biased |
| Outlier stores | Individual store predictions can be off by £90K–£160K for outlier stores - the model is better suited to portfolio-level insights than precise store-level forecasting |
| Insignificant variables | `avg_discount_pct` and `region_North` were not statistically significant — do not use these to draw business conclusions |

---

## File Structure

```

├── data/
│   └── business_regression_data.xlsx
├── README.md                                 ← This file
├── analysis/
│   ├── regression_workbook.xlsx             ← Full regression workbook (8 sheets)
│   ├── model_comparison.md                  ← Model comparison document
│   └── residual_analysis.md                 ← Residual analysis document
├── outputs/
│   ├── model_equations.md                   ← All regression equations with explanations
│   ├── final_recommendation.md              ← Final business recommendation
│   └── regression_summary.xlsx              ← Clean model comparison table
└── screenshots/
    ├── simple_regression_output.png         
    ├── multiple_regression_output.png      
    ├── model_comparison_preview.png        
    └── residuals_preview.png             
```
