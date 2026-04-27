# Ride-Share Dynamic Pricing Intelligence

> **Business Question:**  
Is surge pricing truly maximizing total revenue, or leading to inefficient pricing due to demand drop and customer behavior?

---

## Key Finding
Low-to-mid surge levels (~1.0–1.5x) generate the highest **total effective revenue** when accounting for demand (ride volume) and completion rates.

While higher surge increases price per ride, it reduces overall demand, making extreme surge (>2x) less optimal in real-world scenarios.

---

## Final Dashboard
![Dashboard](outputs/charts/00_FINAL_DASHBOARD.png)

---

## Project Structure
rideshare_pricing/
├── data/ # dataset
├── outputs/charts/ # generated charts & dashboard
├── models/ # trained ML model
├── pricing_analysis.ipynb
└── README.md

---

## Methodology
1. Demand-supply analysis across time windows  
2. Feature engineering: surge multiplier, demand-supply ratio  
3. Revenue simulation incorporating:
   - Completion rate (proxy using ratings)
   - Demand (ride volume)
4. Statistical validation:
   - Independent t-test (p > 0.05 → not statistically significant)
5. Customer segmentation using KMeans (3 clusters)  
6. Price prediction model:
   - Gradient Boosting Regressor (R² > 0.80)

---

## Tech Stack
Python · Pandas · NumPy · Scikit-learn · Seaborn · Matplotlib · SciPy

---

## Business Insights
- Demand-supply imbalance is the primary driver of surge pricing  
- Higher surge increases price but may reduce total revenue due to demand drop  
- Customer rating differences across surge levels are **not statistically significant**  
- Distinct customer segments enable targeted pricing strategies  

---

## Business Recommendations
- Optimize surge pricing in the **1.0–1.5x range** for maximum revenue  
- Avoid extreme surge (>1.6–2.0x) unless demand-supply imbalance is critical  
- Implement **segment-based pricing** for price-sensitive users  
- Improve model by incorporating actual cancellation data instead of proxy metrics  

---

## Expected Impact
- Estimated **+8–12% improvement in total effective revenue**  
- More balanced pricing strategy with stable customer experience  
- Better demand-supply management during peak hours  

---

## Note
Customer satisfaction impact is inferred using ratings as a proxy.  
Future improvements can include actual cancellation data for more accurate modeling.
