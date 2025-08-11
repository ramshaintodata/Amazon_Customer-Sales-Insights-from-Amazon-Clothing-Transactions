Top business insights and actions

Core category revenue concentration
What the chart shows: Revenue is heavily driven by Baby, Women, Kids, and Men; they are relatively close, with a slight edge in Baby/Women. Action: Double‑down on top subcategories and hero SKUs in these categories with targeted bundles and replenishment ads. Pilot dynamic pricing on long‑tail SKUs to lift the trailing categories within each segment.

Discounts are modest and do not strongly differentiate revenue by category What the chart shows: Average discount rates are clustered around 12–13% across categories with minimal spread; revenue is not clearly explained by higher discounting. Action: Test segmented promotions rather than blanket discounts. Run A/B price elasticity tests by category to find optimal thresholds; shift from flat percent‑off to value‑add offers (free shipping, bundles).

Delivery speed and returns are comparable What the chart shows: Return rates are similar between fast and slow delivery. Action: If fast shipping has higher cost without return-rate benefit, shift some SKUs to economical shipping while preserving 2‑day for high‑margin or time‑sensitive items. Message delivery date certainty over pure speed.

App monetizes best; mobile web lags on satisfaction What the chart shows: App leads revenue; Desktop is strong; Mobile shows slightly lower ratings. Action: Prioritize app acquisition/retention and deepen in‑app merchandising. For mobile web, streamline checkout and reduce friction (auto‑fill, guest checkout, lighter pages). Bring best‑performing app modules (personalized carousels) to mobile web.

Payment mix opportunity What the chart shows: One or two payment methods dominate revenue. Action: Promote high-authorization, low-fee methods at checkout ordering. Add wallets/BNPL where missing; A/B test default payment ordering and incentives (e.g., 5% back with store card) to grow conversion and AOV.

Regional allocation: revenue and logistics What the chart shows: Revenue varies by region; average delivery days differ. Action: Rebalance inventory to top regions and regions with higher delivery days to reduce lead times. Use regionalized promos tied to availability SLAs; route ads to regions with best margin after shipping.

Age cohorts: revenue concentration with manageable return rates What the chart shows: Certain age groups drive more revenue with similar return rates. Action: Tailor creative by cohort: for 25–34 and 35–44 push convenience and quality; for 45–54 emphasize trust and easy returns. Expand loyalty perks for highest‑value cohorts.

Temporal patterns: weekday and month demand What the chart shows: Clear differences by weekday and a seasonal/ monthly pattern. Action: Schedule promo launches and push notifications on peak weekdays; shift ad budgets to peak months and pre-peak weeks. Use price‑laddering to smooth demand in trough days.

Key KPIs Total Revenue: 6781802.31

Orders: 25000

AOV: 271.27


Data Quality report

Summary:

Missingness: About 5% missing across several categorical columns (device_type, payment_method, customer_age_group, region, brand). Small missingness in price and delivery_days.
Anomalies: No nonpositive prices/quantities, discounts within range, ratings within 1–5, delivery days nonnegative, no duplicate order_id. 
Inconsistencies: main_category shows casing/whitespace inconsistencies (e.g., Baby vs baby).
Cleaning steps: trimming strings, standardizing categorical casing, imputing missing categoricals using (mean, mode), clipping discount and rating to valid ranges, recompute final_price from components, and handling any negative or invalid numeric values.
