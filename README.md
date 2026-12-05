# 📊 Unified Multi-Channel E-Commerce, Paid Ads & SaaS Analytics Suite

An end-to-end **Executive Business Intelligence (Power BI)** showcase that unifies fragmented marketing, e-commerce, customer behavior, and subscription data into a single, interactive command center.

---

## 🎯 Business Problem
Growing digital brands and agencies struggle with data scattered across disconnected platforms—ad managers (Meta, Google, TikTok), storefronts (Shopify/Marketplaces), web analytics, and subscription billing. Relying on manual spreadsheets hides **true SKU-level net profitability**, **blended CAC/ROAS**, **checkout drop-offs**, and **churn drivers**.

This project demonstrates how to consolidate **4 multi-domain datasets** into a single modular Power BI reporting suite with unified timeline alignment and app-style left-sidebar navigation.

---

## 📂 Data Sources (4 Core Kaggle Datasets)

| Module | Dataset Title | Domain | Direct Kaggle Link | Key Metrics & KPIs |
| :--- | :--- | :--- | :--- | :--- |
| **1. Paid Ads & Marketing ROI** | Global Ads Performance (Google, Meta, TikTok) | Digital Marketing | [Download on Kaggle](https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok) | ROAS, ROI, Ad Spend, CTR, CPC, CPA, Ad-wise Revenue |
| **2. E-Commerce & SKU Profit** | E-Commerce Sales Dataset (Unlock Profits) | E-Commerce / Retail | [Download on Kaggle](https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data) | GMV, Net Revenue, AOV, 3PL/Fulfillment Costs, True SKU-Level Net Profit |
| **2b. Returns *(Optional)*** | Synthetic E-Commerce Returns Management | E-Commerce Returns | [Download on Kaggle](https://www.kaggle.com/datasets/sowmihari/returns-management) | Return Rate %, Return Reasons, Return Cost, Margin Leaks |
| **3. Retention & Funnel** | eCommerce Events History in Electronics Store | Customer Behavior | [Download on Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store) | View → Cart → Purchase Funnel, Cart Abandonment %, Repeat Rate, LTV, Cohort Retention |
| **4. SaaS Growth & Health** | SaaS Subscription & Churn Analytics Dataset | SaaS / B2B Tech | [Download on Kaggle](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) | MRR / ARR, Trial-to-Paid %, Churn Rate %, CAC vs. LTV, NRR |

---

## 🏗️ Data Architecture & Modeling Approach

* **Modular Star Schema Design:** Rather than forcing artificial joins between unrelated domains (e.g., physical shipping vs. B2B SaaS), the Power BI model maintains **4 clean, independent mini Star Schemas** inside one `.pbix` file.
* **Unified Timeline Alignment (Power Query):** Historical date ranges across the four Kaggle sources are shifted in Power Query (`Date.AddYears`) to a common modern reporting window (**2025–2026**) connected to a standardized `Dim_Date` table.
* **Data Cleaning & Quality Handling:**
  * Standardized inconsistent SKU casing and platform naming conventions.
  * Handled missing values in `category_code`, `brand`, `Amount`, and expected nulls in active subscription `end_date` fields.
  * Protected division metrics (CTR, ROAS, Conversion Rate) using `DIVIDE()` in DAX to prevent zero-division errors.

---

## 🧭 Power BI Report Structure (Left-Sidebar Navigation)

1. **🏠 Executive Home:** High-level KPI overview with interactive module navigation.
2. **📢 Paid Ads & Marketing:** Cross-channel performance (Meta, Google, TikTok), ROAS vs. Spend, CTR, and CPC.
3. **🛒 Shopify & E-Commerce:** Store sales executive view (GMV, Net Revenue, AOV) and True SKU-Level Net Profit breakdown.
4. **🔄 Retention & Funnel:** Checkout conversion funnel, Cart Abandonment analysis, Customer LTV, and Monthly Cohort Retention.
5. **📈 SaaS Growth:** MRR/ARR trends, Trial-to-Paid conversion, Logo/Revenue Churn %, and Net Revenue Retention (NRR).

---

## 🛠️ Tech Stack
* **BI & Visualization:** Microsoft Power BI (DAX, Power Query / M, Bookmarks & Navigation)
* **Data Profiling & Cleaning:** Python (Pandas), SQL
* **Data Modeling:** Star Schema & Dimensional Modeling

---

## 👤 Author
**Kazim Haider Syed**  
*Data Engineering • Business Intelligence • Data Science & AI Automation*
