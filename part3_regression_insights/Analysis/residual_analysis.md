# Task 7: Residual Analysis 
**Monthly Sales Regression (Model 4: Multiple Regression)**

---


## Predicted vs Actual: Summary Statistics

| Metric | Value |
|--------|-------|
| Mean Residual | ~£0 (by construction) |
| Std Dev of Residuals | ~£42,100 |
| Max Positive Residual | £112,751 (STR-1028, Mall, East) |
| Max Negative Residual | -£159,513 (STR-1017, High Street, West) |
| % of Records Within ±£50K | ~72% |

---

## Top 5 Positive Residuals (Over-Performing Stores)

These stores sold **significantly more** than the model predicted, given their footfall, marketing spend, inventory, store type, and region.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|------------|--------|--------------|-----------------|----------|
| 1 | STR-1028 | Mall | East | £713,611 | £600,860 | **+£112,751** |
| 2 | STR-1073 | Residential | East | £813,317 | £707,150 | **+£106,167** |
| 3 | STR-1019 | Residential | East | £788,088 | £695,490 | **+£92,597** |
| 4 | STR-1069 | High Street | West | £686,738 | £595,018 | **+£91,720** |
| 5 | STR-1050 | Residential | North | £735,787 | £646,314 | **+£89,472** |

### Business Interpretation

These stores are performing **better than their observable characteristics predict**. Possible explanations include:

- **Local competitive advantage**: Fewer direct competitors nearby than the dataset captures, giving the store a larger share of local wallet.
- **Strong store management**: Staff quality, service culture, and execution are not captured in the dataset but significantly impact performance.
- **Community anchoring**: Some stores may serve as community hubs, generating loyalty and repeat visits beyond what raw footfall numbers suggest.
- **Hidden demand drivers**: A nearby employer, school, or transit hub may drive structured daily visits not reflected in footfall counts alone.
- **Product mix advantages**: Stores may carry locally popular or exclusive product lines that lift sales per visit.

**Recommendation:** These stores are candidates for **best-practice analysis**. Visit these locations, interview store managers, and identify what practices can be replicated chain-wide.

---

## Top 5 Negative Residuals (Under-Performing Stores)

These stores sold **significantly less** than the model predicted, despite having relatively favourable observable characteristics.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|------------|--------|--------------|-----------------|----------|
| 1 | STR-1017 | High Street | West | £685,379 | £844,892 | **-£159,513** |
| 2 | STR-1023 | Mall | South | £627,172 | £773,115 | **-£145,943** |
| 3 | STR-1012 | Residential | West | £595,468 | £715,299 | **-£119,831** |
| 4 | STR-1007 | Mall | West | £800,452 | £913,151 | **-£112,699** |
| 5 | STR-1014 | High Street | West | £463,534 | £563,493 | **-£99,958** |

### Business Interpretation:

These stores have characteristics that suggest they *should* be selling more, but are not. Possible explanations include:

- **Strong local competition**: Competitor proximity data may be incomplete. A major competitor could be drawing away traffic that doesn't appear in the dataset.
- **Execution gaps**: Poor staff training, customer service quality issues, or operational problems (stock organisation, checkout queues) may suppress sales.
- **Localised economic weakness**: Some West and South regions may have pockets of lower consumer spending not reflected in the regional dummies.
- **Store layout or condition**: An older or less appealing store environment may suppress per-visit spending even when footfall appears adequate.
- **Seasonal mismatch**: A store that serves seasonal demand (e.g., tourism) may underperform during non-peak months captured in this 4-month window.
- **Noteworthy**: Three of the five under-performers are in the **West region**, despite West having a statistically positive region coefficient overall. This suggests West-region performance is more variable than the average effect indicates.

**Recommendation:** These stores require **targeted operational review**. Leadership should audit store-level execution, local competitive context, and whether current product assortment matches local demand.

---

## Model Under- vs Over-Prediction Patterns

### By Store Type
The model tends to slightly **over-predict** for some Mall stores (see STR-1007, STR-1023) and **under-predict** for some Residential stores (STR-1073, STR-1050). This suggests the store-type premium captured in the model may not apply uniformly ,some Residential stores punch above their weight, and some Mall stores underdeliver on their format's potential.

### By Region
Three of the five largest negative residuals are in the **West region**, despite West having a positive coefficient vs East. This heterogeneity suggests that within-region performance varies considerably and a single dummy variable cannot capture all regional nuance. A more granular geographic analysis (city-level or catchment-level) may be warranted.

---

## Conclusion

Residual analysis reveals that while Model 4 explains 83.2% of monthly sales variation, the remaining ~17% is attributable to factors not in the dataset:
- **Store management quality**
- **Hyper-local competitive dynamics**
- **Product assortment fit**
- **Store condition and experience quality**

The five over-performing stores represent a learning opportunity; the five under-performing stores represent an intervention priority.
