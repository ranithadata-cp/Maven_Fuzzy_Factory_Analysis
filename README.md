# 🧸 Maven Fuzzy Factory: E-Commerce Performance & Growth Analysis

**Internship Project – Week 2 | AnalystLab Africa**  
**Author:** Ranitha CP  
**Tools Used:** MySQL Workbench, Power BI Desktop, Power Query  

---

## 📌 Project Overview
This project presents an end-to-end data analysis of **Maven Fuzzy Factory**, an online toy retailer. The objective was to evaluate website traffic trends, marketing channel effectiveness, device conversion rates, and product-level profitability and refund patterns to support data-driven business decisions.

---

## 📂 Repository Contents & Project Links
* **SQL Queries:** [`maven_fuzzy_factory_analysis`](./maven_fuzzy_factory_analysis) – 10 core analytical queries covering traffic, revenue, conversion funnels, and product performance.
* **SQL Analysis Report:** [`SQL Analysis Report_compressed.pdf`](./SQL%20Analysis%20Report_compressed.pdf) – Detailed query outputs and visual breakdowns.
* **Data Preparation & Modeling:** [`Data Preparation and Documentation.pdf`](./Data%20Preparation%20and%20Documentation.pdf) – Steps for data cleaning, schema modeling, and relationship resolution.
* **Business Insights & Recommendations:** [`Business Insights and Recommendations.pdf`](./Business%20Insights%20and%20Recommendations.pdf) – Executive summary of findings and strategic actions.
* **Interactive Power BI Dashboard (`.pbix`):** [Download Power BI File via Google Drive](https://drive.google.com/file/d/1tDQ3iBmPUSNX_JxqmTdo5Hjk6-EGvbLt/view?usp=sharing)
* **Video Walkthrough Presentation:** [Watch 5–10 Min Project Demo via Google Drive](https://docs.google.com/presentation/d/1HekUR0wv7gdUPQvmQy4sAUP4pv9s7Ah6/edit?usp=sharing&ouid=115281068631709494498&rtpof=true&sd=true)


---

## 🛠️ Data Preparation & Modeling Highlights
* Analyzed **6 relational tables** (`website_sessions`, `website_pageviews`, `orders`, `order_items`, `order_item_refunds`, `products`) covering **472,871+ sessions**.
* Standardized date formats (`MM/DD/YYYY`) in Power Query for accurate time-series reporting.
* Handled missing values in `utm_source` and `utm_campaign` by categorizing them as **Direct / Unknown**.
* Resolved ambiguous relationship paths in Power BI by activating the `order_item_id` relationship for accurate refund rate calculations.

---

## 💡 Key Business Insights
1. **Strong YoY Growth & Seasonality:** Website traffic and revenue show consistent year-over-year expansion, with major seasonal spikes during **Q4 (November–December)**.
2. **Desktop vs. Mobile Conversion Gap:** While mobile generates significant traffic, **Desktop users convert at a much higher rate**, indicating potential friction in the mobile checkout flow.
3. **Paid Search Reliance:** `gsearch` drives the majority of website traffic and orders compared to `bsearch` and direct visits.
4. **Product Refund Patterns:** Certain flagship products generate high revenue but experience elevated refund rates that impact net margins.

---

## 🚀 Actionable Recommendations
* **Optimize Mobile UX:** Improve mobile page load speeds and streamline the mobile checkout process to boost conversion rates.
* **Audit High-Refund Products:** Investigate product quality, packaging, and product descriptions for items with the highest return rates.
* **Scale Q4 Paid Search Early:** Increase ad spend on top-performing `gsearch` campaigns ahead of the Q4 holiday rush.
* **Product Bundling:** Cross-sell newer catalog products with bestsellers to increase Average Order Value (AOV).

---

## 🔗 Connect With Me
* **GitHub:** [ranithadata-cp](https://github.com)
