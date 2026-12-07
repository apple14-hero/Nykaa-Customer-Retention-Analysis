# Nykaa Customer Retention & Repeat Order Analysis (Power BI)

![Overview Dashboard](Page1_Overview.jpg)

## Business Problem
Nykaa acquired 2,000 new customers between June 1 and August 31, 2026, generating ₹2.18M in net sales across 3,028 orders through October 31. However, only 603 customers returned to place a second order—resulting in an overall **30.15% repeat rate**. 

The goal of this project was to diagnose why new customers were dropping off after their first purchase, validate three internal business hypotheses, and build a data-backed **Jan–March marketing budget allocation plan**.

## Data Model & Tools
* **Tools:** Power BI Desktop, DAX, Power Query, MS Excel
* **Data Architecture:** Built a 4-table Star Schema connecting `Orders` (Fact) with `Customers`, `Products`, and `Channels` (Dimensions), alongside a dedicated `all_measures` table for core KPIs (`Total Sales`, `Total Orders`, `New Customers`, `Repeat Customers`, `Repeat Rate %`, and `CAC`).

## Hypothesis Validation
1. **"Influencers only create temporary hype and do not bring repeat buyers" — Rejected (False)**
   * **Finding:** Instagram Influencers delivered the highest volume of repeat buyers (**217 repeat customers**) with a **30.65% repeat rate**, outperforming the company average (30.15%).
   * **Real Leak:** **Google Ads** had the lowest repeat rate at **21.03%** and the highest cost per repeat customer (**₹1,820** vs. **₹376** for Referral).

2. **"The 40% welcome offer only attracts one-time deal hunters" — Confirmed (True)**
   * **Finding:** While the **40% Off** coupon brought in the highest number of first-time buyers (**743 customers**), their repeat rate dropped to **15.48%**. In contrast, buyers acquired with **No Offer** retained at **45.62%** and **20% Off** buyers retained at **33.57%**.

3. **"Skincare drives significantly higher repeat purchases than Makeup" — Confirmed (True)**
   * **Finding:** Customers whose first purchase was **Skincare** had a **40.40% repeat rate**, nearly double that of **Makeup (22.85%)**. Out of 1,028 total repeat orders, **Skincare (519 orders, 50.5%)** and **Haircare (252 orders, 24.5%)** accounted for **75% of all repeat order volume**.

## Strategic Recommendations (Jan–March Budget Plan)

![Strategy & Budget Plan](Page2_Budget_Plan.jpg)

* **Reallocate Channel Spend:** Reduce Google Ads spend by **50%** (shifting ~₹1.11 Lakhs) into **Referral campaigns** (39.93% repeat rate, ₹150 CAC) and high-performing **Instagram Influencers**.
* **Revise Welcome Offer Structure:** Phase out the **40% welcome discount** and standardize **20% Off** as the primary first-order incentive to balance customer acquisition with healthy retention and also give some loyalty points.
* **Prioritize Replenishment Categories:** Direct **65–70%** of Q1 acquisition and retargeting budgets toward **Skincare and Haircare** (daily-use replenishment items), while using targeted cross-sell campaigns to convert first-time Makeup buyers into Skincare shoppers.
* **Target High-Retention Geographies:** Increase ad focus in **Tier 2 (31.77% repeat rate)** and **Tier 3 (30.45%)** cities, which outperformed Metro cities (29.01%).
