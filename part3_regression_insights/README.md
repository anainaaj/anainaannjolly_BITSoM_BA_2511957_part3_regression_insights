# PART 3: Regression- Based Business Insights And Model Interpretation
---

## Business Problem Summary

The leadership team of a retail chain wants to understand **what factors are driving monthly sales performance** across stores. They are considering:
- Increasing marketing spend
- Improving inventory availability
- Changing discounting strategy
- Reallocating staff
- Prioritising certain store formats or regions

This analysis uses **linear regression** to identify which factors are most strongly associated with monthly sales and provide evidence-based business recommendations.

---

## Dataset Description

| Property | Detail |
|----------|--------|
| **File** | `business_regression_data.xlsx` |
| **Sheet** | `store_performance` |
| **Rows** | 320 records (50 stores × 4 months: Jan–Apr 2025) |
| **Columns** | 14 variables |

### Variables

| Variable | Type | Role |
|----------|------|------|
| `store_id` | Categorical (ID) | Identifier — not used in regression |
| `month` | Date | Identifier — not used in regression |
| `region` | Categorical (4 levels: East, North, South, West) | Independent — converted to dummies |
| `store_type` | Categorical (4 levels: Airport, High Street, Mall, Residential) | Independent — converted to dummies |
| `marketing_spend` | Numerical (£) | Independent variable |
| `footfall` | Numerical (count) | Independent variable |
| `avg_discount_pct` | Numerical (%) | Independent variable |
| `staff_count` | Numerical (count) | Available but not selected as primary predictor |
| `inventory_availability_pct` | Numerical (%) | Independent variable |
| `competitor_distance_km` | Numerical (km) | Available; 6 missing values imputed |
| `holiday_flag` | Binary (0/1) | Available but not selected as primary predictor |
| `customer_rating` | Numerical (1–5) | Independent variable; 8 missing values imputed |
| **`monthly_sales`** | **Numerical (£)** | **Dependent variable (Y)** |
| `monthly_profit` | Numerical (£) | Not used (outcome of sales; would cause data leakage) |

### Data Quality Issues Addressed
- `customer_rating`: 8 missing values → imputed with column median (3.8)
- `competitor_distance_km`: 6 missing values → imputed with column median (~4.0 km)
- `monthly_profit`: Excluded (it is a *result* of sales, not a driver)
- `store_id` and `month`: Excluded (identifiers, not predictors)

---

## Dependent Variable

**`monthly_sales`** — Total monthly revenue (£) for each store-month combination.

Range: £400,832 – £946,834 | Mean: £680,629 | Std Dev: £103,772

---

## Independent Variables (Predictors Used)

| Variable | Type | Justification |
|----------|------|---------------|
| `footfall` | Numerical | Strongest single predictor (R²=0.74 alone) |
| `marketing_spend` | Numerical | Positive, significant; relevant for investment decisions |
| `inventory_availability_pct` | Numerical | Significant; directly actionable |
| `avg_discount_pct` | Numerical | Included; turned out NOT statistically significant |
| `customer_rating` | Numerical | Significant in full model; relevant for experience strategy |
| `store_type` (dummies) | Categorical → 3 dummies | Airport, High Street, Mall vs reference: Residential |
| `region` (dummies) | Categorical → 3 dummies | North, South, West vs reference: East |

### Variables Excluded
| Variable | Reason |
|----------|--------|
| `monthly_profit` | Data leakage — it is derived from monthly_sales |
| `store_id` | Identifier, not a feature |
| `month` | Only 4 time points; limited time series relevance |
| `staff_count` | Correlated with store size/footfall; deprioritised to avoid multicollinearity |
| `holiday_flag` | Binary with limited range across 4 months; modest impact |
| `competitor_distance_km` | Moderate predictor but not statistically significant in full model context |

---

## Regression Approach

### Models Built
1. **Model 1 (Simple)**: `monthly_sales ~ footfall`
2. **Model 2 (Simple)**: `monthly_sales ~ marketing_spend`
3. **Model 3 (Simple)**: `monthly_sales ~ customer_rating`
4. **Model 4 (Multiple)**: `monthly_sales ~ footfall + marketing_spend + inventory_availability_pct + avg_discount_pct + customer_rating + store_type dummies + region dummies`

All models use **Ordinary Least Squares (OLS)** linear regression.

---

## Dummy Variable Approach

Two categorical variables were converted to dummy variables:

### Store Type (Reference: Residential)
Three dummies created: `store_Airport`, `store_High Street`, `store_Mall`
Residential is the **reference category** (omitted). All coefficients represent the difference from a Residential store.

### Region (Reference: East)
Three dummies created: `region_North`, `region_South`, `region_West`
East is the **reference category** (omitted). All coefficients represent the difference from an East-region store.

**Why these reference categories?** Residential is the most common store format; East is alphabetically first. Both are reasonable reference points for comparison.

---

## Model Comparison Summary

| Model | Predictors | R-Squared | Adj R² | Final Selection? |
|-------|-----------|-----------|---------|------------------|
| Model 1 (Simple) | footfall | 0.7363 | 0.7355 | No |
| Model 2 (Simple) | marketing_spend | 0.1672 | 0.1645 | No |
| Model 3 (Simple) | customer_rating | 0.0007 | -0.0024 | No |
| **Model 4 (Multiple)** | All key predictors + dummies | **0.8321** | **0.8261** | **✓ YES** |

---

## Final Model Selected

**Model 4: Multiple Regression**

```
Monthly Sales = £49,913 + £34.00×Footfall + £1.20×Marketing Spend
              + £3,002×Inventory Availability% − £45,709×Avg Discount%
              + £13,627×Customer Rating
              + £41,880×(Airport) + £18,093×(High Street) + £29,086×(Mall)
              + £6,185×(North) + £18,685×(South) + £18,111×(West)
```

R² = 0.8321 | Adj R² = 0.8261 | F-stat = 138.6 (p < 0.001)

Statistically insignificant variables (p > 0.05): `avg_discount_pct`, `region_North`

---

## Business Recommendation

| Priority | Action | Estimated Impact |
|----------|--------|-----------------|
| 1 | Increase footfall at low-traffic stores | ~£34,000 per +1,000 monthly visitors |
| 2 | Improve inventory availability to 90%+ | ~£3,002/month per 1% improvement |
| 3 | Expand Airport/Mall format stores | £29K–£42K structural monthly advantage |
| 4 | Raise customer ratings at sub-3.5 stores | ~£13,627/month per 1-star improvement |
| 5 | Maintain (not maximise) marketing spend | £1.20 return per £1 — modest ROI |
| 6 | Do not rely on discounting as growth lever | Not statistically significant in this data |

---

## Assumptions and Limitations

### OLS Regression Assumptions
- **Linearity**: Relationships assumed to be linear — may not hold for discounting or ratings at extremes
- **Independence**: Store observations across months assumed to be independent (time effects not modelled)
- **Homoscedasticity**: Variance of residuals assumed to be constant across predicted values
- **Normality of residuals**: Assumed approximately normal

### Key Limitations
1. **4-month window**: Seasonal patterns beyond Q1 2025 are not captured
2. **50 stores**: A larger sample would increase confidence in dummy variable estimates
3. **Missing variables**: Staff quality, store age, car park, local demographics not included
4. **Correlation ≠ Causation**: All findings represent associations, not proven causal effects
5. **Large residuals for outliers**: Individual store predictions can be off by £90K–£160K for unusual stores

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
