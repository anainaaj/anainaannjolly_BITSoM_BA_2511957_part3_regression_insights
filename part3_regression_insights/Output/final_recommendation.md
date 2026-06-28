# Task 9:Final Recommendation
 Factors Driving Monthly Sales Performance**
---

## Executive Summary

Regression analysis of 50 stores across 4 months identifies **footfall (store visitor numbers)** as the single strongest driver of monthly sales, explaining 73.6% of variation on its own. When combined with marketing spend, inventory availability, customer ratings, store format, and regional location, the model explains **83.2% of monthly sales variation** - providing a robust and actionable framework for leadership decisions.

---

## Q1: Which Factors Are Most Strongly Associated with Monthly Sales?

Based on the multiple regression model (R² = 83.2%), the following factors are statistically significant and positively associated with monthly sales:

| Factor | Impact | Statistical Confidence |
|--------|--------|------------------------|
| **Footfall** | +£34 per additional visitor | p < 0.001 ✓✓✓ |
| **Store Type: Airport** | +£41,880 vs Residential | p < 0.001 ✓✓✓ |
| **Store Type: Mall** | +£29,086 vs Residential | p < 0.001 ✓✓✓ |
| **Inventory Availability %** | +£3,002 per 1% improvement | p < 0.001 ✓✓✓ |
| **Store Type: High Street** | +£18,093 vs Residential | p = 0.003 ✓✓ |
| **Region: South & West** | +£18,000–£18,700 vs East | p < 0.01 ✓✓ |
| **Customer Rating** | +£13,627 per 1-star improvement | p = 0.005 ✓✓ |
| **Marketing Spend** | +£1.20 per £1 invested | p < 0.001 ✓✓✓ |

---

## Q2: Which Variables Should Leadership Focus On?

### Priority 1: Footfall : Drive More Store Visits
Footfall is the **dominant driver** of sales. Every 1,000 additional monthly visitors translates into approximately **£34,000 in incremental monthly revenue**. Leadership should:

- **Invest in location accessibility**: Parking, public transport links, and proximity to high-traffic destinations matter enormously.
- **Drive traffic-generating initiatives**: Events, loyalty programmes, community partnerships, and seasonal activations.
- **Review store location strategy**: When opening new stores or renegotiating leases, prioritise high-footfall locations , the data strongly supports paying a premium for foot traffic.

### Priority 2: Inventory Availability : Ensure Shelves Are Stocked
Each **1% improvement in inventory availability is associated with ~£3,002 more in monthly sales**. At scale, bringing a store from 80% to 90% availability could yield approximately £30,000/month in additional sales. Leadership should:

- **Audit stores with chronic stockouts**: Identify which SKUs and stores have the worst availability performance.
- **Invest in replenishment systems**: Automated reorder triggers and supplier SLA improvements directly translate to revenue.
- **Prioritise during peak periods**: Inventory availability during holiday months (holiday_flag = 1) may amplify this effect.

### Priority 3: Store Format : Airport and Mall Stores Outperform
Airport stores earn approximately **£41,880 more per month** than Residential stores with similar characteristics. Mall stores earn **£29,086 more**. This structural advantage should inform:

- **Expansion strategy**: Prioritise Airport and Mall formats for new store openings where feasible.
- **Budgeting and benchmarking**: Do not compare Residential stores on the same absolute sales targets as Airport/Mall stores , the format premium is real.

### Priority 4: Customer Rating : Experience Drives Revenue
Each 1-star improvement in customer rating is associated with **+£13,627 in monthly sales**. While this may reflect a mix of causation and correlation, the direction is clear: better-rated stores sell more. Leadership should:

- **Investigate the lowest-rated stores**: A store rated 3.0 that improves to 4.0 could see estimated incremental sales of ~£13,600/month.
- **Invest in staff training and service standards**: Ratings are a proxy for customer experience quality.

### Priority 5: Marketing Spend : Maintain but Don't Over-Invest
Marketing spend is significant but has a modest coefficient (£1.20 return per £1 spent in the full model). Leadership should:

- **Maintain marketing investment** at current levels, pulling back entirely would likely reduce sales.
- **Focus marketing on footfall generation** : the highest-ROI application is driving store visits, not generic brand advertising.
- **Be cautious about marginal marketing spend increases** as the primary growth lever - footfall and inventory have larger per-unit impact.

---

## Q3: Which Variables Should NOT Be Over-Interpreted?

### Avg Discount Percentage (p = 0.21 - NOT significant)
Discounting was **not statistically significant** in the multiple regression model. This does not mean discounts have no effect - it means this dataset does not provide sufficient evidence that the *level* of discounting is a reliable predictor of monthly sales volume. Possible explanations:

- Discounts may boost units sold but reduce revenue per unit, creating a net-neutral effect on total sales.
- The effect may be highly non-linear (very high discounts matter; modest discounts do not).
- We should not use this analysis to justify aggressive discounting strategies as the evidence is inconclusive.

### Region: North (p = 0.38 - NOT significant)
The North region does not show a statistically significant difference from the East region in this dataset. Operational decisions should not be biased by a perceived "North premium" or "North disadvantage" as it doesn't appear in the data.

---

## Q4: What Business Actions Would You Recommend?

### Immediate Actions (0-3 months)
1. **Identify the 10 lowest-footfall stores** and develop a targeted footfall-driving programme for each - local events, community partnerships, improved signage.
2. **Audit inventory availability** across all stores. Any store below 85% availability represents a recoverable revenue opportunity of approximately £45,000/month (at 15% below full availability × £3,002 coefficient).
3. **Conduct service experience audits** at the 10 lowest-rated stores (customer_rating < 3.5).

### Medium-Term Actions (3-12 months)
4. **Review store format portfolio**: If capital is available for new stores or significant refits, Airport and Mall formats offer a structural £29,000–£42,000/month advantage over Residential formats.
5. **Reallocate marketing budget toward footfall-driving channels** (in-store events, hyperlocal digital advertising) rather than broad brand campaigns, given footfall's outsized impact.
6. **Conduct deep-dive analysis of the 5 over-performing stores** (STR-1028, STR-1073, STR-1019, STR-1069, STR-1050) to identify replicable best practices.
7. **Develop improvement plans for the 5 under-performing stores** (STR-1017, STR-1023, STR-1012, STR-1007, STR-1014) - particularly the three West-region underperformers.

---

## Q5: What Risks and Limitations Should Leadership Keep in Mind?

### Data Limitations
- **Only 4 months of data**: Seasonality effects beyond this window are not captured. A full 12-month dataset would produce more robust estimates.
- **50 stores**: Whilst statistically sufficient, more stores would increase confidence in dummy variable estimates.
- **Missing variables**: Staff quality, store age, car park capacity, and local economic indicators are not in the dataset but likely influence sales.

### Model Limitations
- **The model explains 83.2% of variation** - the remaining 16.8% involves factors we cannot observe in this data.
- **Residuals can be large**: Individual store predictions can be off by £90,000–£160,000 for outlier stores. The model is better for portfolio-level insights than precise store-level forecasting.
- **Multicollinearity**: Some predictors (footfall and store size, for instance) may be correlated in ways not fully disentangled here.

---

## Q6: Why Does Regression Show Association, Not Causation?

Regression analysis identifies **statistical associations** that is patterns in data but cannot prove that changing one variable will *cause* a change in another. Several reasons apply to this analysis:

1. **Reverse causation**: High-performing stores may receive more marketing budget meaning marketing spend and sales are correlated, but the direction of causation is ambiguous.
2. **Omitted variables**: Unobserved factors (local economic conditions, competitor behaviour, store manager tenure) may simultaneously drive both footfall and sales, creating a spurious association.
3. **Selection bias**: Stores in Airport or Mall formats may be located in inherently higher-demand areas, making the format appear to *cause* higher sales when it may simply *coincide* with higher demand.
4. **Non-linearity**: The model assumes linear relationships. The true effect of, say, very high vs moderate discounting may be non-linear and not captured here.

*"Stores with higher footfall tend to have higher monthly sales, and this relationship is statistically robust across our data."* Not: *"If we increase footfall, sales will definitely increase by exactly £34 per visitor."*

---

## Summary: Key Recommendations

| Priority | Action | Expected Impact |
|----------|--------|-----------------|
| 1 | Drive footfall at low-traffic stores | ~£34,000 per 1,000 additional monthly visitors |
| 2 | Improve inventory availability to 90%+ | ~£3,000/month per 1% improvement |
| 3 | Invest in Airport/Mall format expansion | £29,000–£42,000 structural monthly advantage |
| 4 | Improve customer ratings at sub-3.5 stores | ~£13,600/month per 1-star improvement |
| 5 | Conduct best-practice review of top 5 outlier stores | Potential chain-wide performance uplift |
| 6 | Do not rely on discounting as a primary growth lever | Statistically insignificant in this dataset |
