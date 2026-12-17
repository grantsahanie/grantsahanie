**[Capstone Story](capstone.md)** | **[Technical Artifacts](artifacts.md)**

---
## About Me

I am a Business analytics student at Franklin University with a diverse background in luxury hospitality operations. I have worked in the Food and Beverage department at the resort's main restaurant, while also gaining experience in banquets and front desk. This hands-on experience taught me how seasonal demand swings, weekend wedding peaks and quiet winter months directly shape staffing, purchasing and maintenance decisions.
That operational insight inspired me to pursue analytics, focusing on time series forecasting and business intelligence. For my capstone, I am collabotating with a colleague whose background is primarily in front desk and banquets to forecast monthly hotel demand across 185 Swiss municipalities. Together, we are comparing statistical and machine learning models by destination type to see how cities and alpine resorts recover from shocks differently. I aim to bridge operational intuition with evidence based forecasting so hospitality leaders can plan capacity, staffing and marketing with measured confidence. 

***
## Capstone Project: Forecasting Hotel Demand in Swiss Communes

**Teammate:** Ian Swaby | **Data:** Swiss Federal Statistical Office (2013–2026) | **Tools:** Python, SARIMA, XGBoost, k-means, ETS

### The Question
How accurately can we forecast monthly hotel demand for a single Swiss commune — and which forecasting method works best for which type of destination?

### What We Did
We analyzed 179 communes across ~12,900 monthly forecasts, clustering them into four destination types (winter/summer resorts, lake and tourist towns, year-round cities, summer alpine villages). Every model was scored only on 24 months it had never seen, so no result comes from the model grading its own homework.

![Median WAPE by forecast horizon for each model](images/methods-by-horizon.png)

### Headline Results
- **8.56% median error** at 1 month ahead (SARIMA + XGBoost average) vs. **10.00%** for the naive "same month last year" benchmark — a 14% reduction.
- Beats the benchmark in **154 of 179 communes**.
- Size-weighted error drops from ~7% to ~6%, so models do even better in high-volume communes.
- In a typical 223-room commune, a 3-month forecast misses by **337 room nights/month** vs. 376 for the benchmark — about 11 vs. 12 rooms a night.
- 
![Translating forecast error into rooms and occupancy](images/errors-in-rooms.png)

![Best method by destination type and horizon](images/method-by-destination.png)

### Recommendations
- **Next month:** Average SARIMA and XGBoost — especially in cities and low-seasonality communes.
- **Next quarter:** Use XGBoost (alone or averaged) for staffing and opening plans.
- **Next year:** Start from last year's same month; treat model adjustments as a guide.
- **Highly seasonal places:** Last year's month is already hard to beat — spend effort elsewhere.

### Limitations & Next Steps
- Hotels only, monthly, no prices — results describe volume, not revenue.
- 24 test months; the 9-village alpine segment is too small for conclusions.
- Calendar and averaged models were added after early results, so their advantages are exploratory.
- Next: add visitor origin, weather, and exchange rates; rerun with lagged capacity; build forecast ranges; package the Colab notebook.

[View code on GitHub](https://github.com/grantsahanie/grantsahanie) | [FSO Data Source](https://statistik.admin.ch/en/asset/36997218)


---

## Contact
[gsahanie@yahoo.com](mailto:gsahanie@yahoo.com) | [LinkedIn](https://www.linkedin.com/in/sahanie-grant-220a06166) | [GitHub](https://github.com/grantsahanie)
