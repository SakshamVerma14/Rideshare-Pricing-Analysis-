# Ride-Share Pricing Optimisation — Business Recommendation

## Executive Summary

Analysis of 1,000 ride bookings reveals a pricing trade-off:

Higher surge multipliers increase per-ride revenue, but do not show a statistically significant impact on customer ratings (p > 0.05). However, when accounting for demand and ride volume, lower-to-mid surge levels generate higher total effective revenue.

Extreme surge pricing may still pose risks to customer experience and potential cancellations (proxied using ratings), suggesting the need for balanced pricing strategies.

## Key Findings

| Finding                                           | Evidence                               | Impact                              |
| ------------------------------------------------- | -------------------------------------- | ----------------------------------- |
| Evening/Night peak D/S ratio: ~1.6–1.9x           | Demand-supply analysis                 | Surge is justified in these windows |
| Rating trend shows slight drop at higher surge    | t-test (p > 0.05, not significant)     | Weak evidence of cancellation risk  |
| Low-to-mid surge (~1.0–1.5x) = revenue sweet spot | Revenue simulation with demand (count) | Maximizes total effective revenue   |
| 3 distinct customer segments                      | KMeans clustering                      | Enables targeted pricing strategies |

## Recommendation

1. Optimize surge pricing within the 1.0–1.5x range to maximize total revenue
2. Avoid excessive surge (>1.6–2.0x) unless demand-supply imbalance is critical
3. Introduce targeted pricing strategies for price-sensitive customer segments
4. Enhance the model by incorporating actual cancellation data instead of proxy metrics

## Expected Business Impact

* Estimated +8–12% improvement in effective monthly revenue
* More stable pricing experience with reduced extreme surge exposure
* Improved operational efficiency through better demand-supply balancing

## Methodology

* Dataset: 1,000 ride bookings (Kaggle Dynamic Pricing Dataset)
* Tools: Python, Pandas, Scikit-learn, Seaborn, SciPy
* Validation: t-test (p > 0.05, not statistically significant), 5-fold cross-validation (R² > 0.8)
