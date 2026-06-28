# Regression Model Equations
**Retail Chain — Monthly Sales Analysis**

---


## Simple Regression Equations

### Model 1: Footfall → Monthly Sales

**Equation:**
```
Monthly Sales = £446,410.58 + £35.6780 × Footfall
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | £446,410.58 | Predicted baseline sales with zero footfall (theoretical) |
| Footfall Coefficient | £35.68 | Each additional store visitor → +£35.68 in monthly sales |
| R-Squared | 0.7363 | 73.6% of sales variation explained |
| P-Value | < 0.001 | Highly significant |

If a store currently receives 8,000 visitors per month and that increases to 9,000, we would expect monthly sales to rise by approximately £35,678 (≈+4.4%). This is the most powerful single lever in the dataset.

---

### Model 2: Marketing Spend → Monthly Sales

**Equation:**
```
Monthly Sales = £560,777.35 + £2.1296 × Marketing Spend (£)
```

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | £560,777.35 | Predicted baseline sales with zero marketing spend |
| Marketing Coefficient | £2.13 | Each £1 of marketing spend → +£2.13 in monthly sales |
| R-Squared | 0.1672 | 16.7% of sales variation explained |
| P-Value | < 0.001 | Significant but limited explanatory power |

Spending an additional £10,000 on marketing is associated with roughly £21,296 more in monthly sales - a 2.1x gross return. However, this model ignores footfall, store type, and inventory, so the true ROI of marketing is better assessed in the full model (where the coefficient is £1.20 per £1 spent, controlling for other factors).

---

## Multiple Regression Equation (Final Model)

**Full Equation:**
```
Monthly Sales = £49,912.80
    + £34.0032  × Footfall
    + £1.2004   × Marketing Spend (£)
    + £3,001.99 × Inventory Availability (%)
    − £45,708.55× Avg Discount (%)          [NOT significant — p=0.21]
    + £13,627.39× Customer Rating (1-5)
    + £41,880.25× store_Airport
    + £18,092.55× store_High Street
    + £29,086.17× store_Mall
    + £6,184.51 × region_North              [NOT significant — p=0.38]
    + £18,685.41× region_South
    + £18,110.86× region_West
```

**R-Squared:** 0.8321 (83.2% of monthly sales variation explained)
**Adjusted R-Squared:** 0.8261

---

### Coefficient Explanations

| Variable | Coefficient | Interpretation  |
|----------|-------------|----------------------------------|
| **Intercept** | £49,912.80 | Theoretical baseline when all predictors = 0 (not directly meaningful) |
| **Footfall** | +£34.00 | Each additional visitor → +£34 in monthly sales - most powerful lever |
| **Marketing Spend** | +£1.20 | Each £1 of marketing spend → +£1.20 in sales (positive but modest) |
| **Inventory Availability %** | +£3,002 | Each 1% improvement in inventory availability → +£3,002 in monthly sales |
| **Avg Discount %** | -£45,709 | Higher discounts associated with *lower* sales - but **NOT significant** (p=0.21); do not over-interpret |
| **Customer Rating** | +£13,627 | Each 1-point improvement in ratings → +£13,627 in monthly sales |
| **store_Airport** | +£41,880 | Airport stores earn ~£41,880 MORE per month than Residential stores, all else equal |
| **store_High Street** | +£18,093 | High Street stores earn ~£18,093 MORE than Residential stores |
| **store_Mall** | +£29,086 | Mall stores earn ~£29,086 MORE than Residential stores |
| **region_North** | +£6,185 | North vs East: **NOT significant** (p=0.38) - no meaningful difference |
| **region_South** | +£18,685 | South stores earn ~£18,685 MORE than East stores |
| **region_West** | +£18,111 | West stores earn ~£18,111 MORE than East stores |

---
## Dummy Variable Approach

### What Are Dummy Variables?
Categorical variables like `store_type` and `region` cannot be used directly in regression (which requires numbers). **Dummy variables** convert each category into a binary 0/1 indicator.

For a categorical variable with *k* categories, we create *k-1* dummy variables, omitting one category as the **reference category**. The reference category is absorbed into the intercept, all other coefficients represent the *difference* from the reference.

### Store Type Dummies
| Category | Dummy Variable | Reference? |
|----------|---------------|------------|
| Residential | *Omitted* |  Yes |
| Airport | `store_Airport` (1=Airport, 0=otherwise) | No |
| High Street | `store_High Street` (1=High Street, 0=otherwise) | No |
| Mall | `store_Mall` (1=Mall, 0=otherwise) | No |

**Reference Category: Residential**
All store_type coefficients represent the average sales difference *relative to a Residential store*, holding all other variables constant.

### Region Dummies
| Category | Dummy Variable | Reference? |
|----------|---------------|------------|
| East | *Omitted* |  Yes |
| North | `region_North` (1=North, 0=otherwise) | No |
| South | `region_South` (1=South, 0=otherwise) | No |
| West | `region_West` (1=West, 0=otherwise) | No |

**Reference Category: East**
All region coefficients represent the average sales difference *relative to an East-region store*.

---


## Final Model Selected: Model 4 (Multiple Regression)

**Why Model 4?**
1. **Highest R-squared**: Explains 83.2% of sales variation vs 73.6% for the best simple model.
2. **Comprehensive**: Captures footfall, marketing, inventory, customer experience, store format, and location in one framework.
3. **Actionable**: Each coefficient translates directly into a business lever leadership can prioritise.
4. **Statistically robust**: F-statistic is highly significant; 9 of 11 predictors are statistically significant.

**Variables NOT to over-interpret:**
- `avg_discount_pct` : statistically insignificant; the relationship between discounting and sales is likely non-linear or context-dependent
- `region_North` : no statistically significant difference from the East region in this dataset
