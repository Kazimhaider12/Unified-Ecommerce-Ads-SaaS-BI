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

<img width="763" height="534" alt="image" src="https://github.com/user-attachments/assets/af09e2cb-435d-4509-b8e9-937292cf0c04" />


* **Modular Star Schema Design:** Rather than forcing artificial joins between unrelated domains (e.g., physical shipping vs. B2B SaaS), the Power BI model maintains **4 clean, independent mini Star Schemas** inside one `.pbix` file.
* **Unified Timeline Alignment (Power Query):** Historical date ranges across the four Kaggle sources are shifted in Power Query (`Date.AddYears`) to a common modern reporting window (**2025–2026**) connected to a standardized `Dim_Date` table.
* **Data Cleaning & Quality Handling:**
  * Standardized inconsistent SKU casing and platform naming conventions.
  * Handled missing values in `category_code`, `brand`, `Amount`, and expected nulls in active subscription `end_date` fields.
  * Protected division metrics (CTR, ROAS, Conversion Rate) using `DIVIDE()` in DAX to prevent zero-division errors.

---

## 🧭 Power BI Report()

1. **🏠 Executive Home:** High-level KPI overview with interactive module navigation.
2. **🛒 Shopify & E-Commerce:** Store sales executive view (GMV, Net Revenue, AOV) and True SKU-Level Net Profit breakdown.
<img width="1336" height="747" alt="Screenshot 2026-12-23 110033" src="https://github.com/user-attachments/assets/438ca00b-7cca-468b-ab2d-1ad437080d1c" />

3. **📈 SaaS Growth:** MRR/ARR trends, Trial-to-Paid conversion, Logo/Revenue Churn %, and Net Revenue Retention (NRR).
<img width="1334" height="750" alt="Screenshot 2026-12-23 111212" src="https://github.com/user-attachments/assets/8eba5b6b-5640-42d1-9a99-f408f55bf53d" />

4. **🔄 Retention & Funnel:** Checkout conversion funnel, Cart Abandonment analysis, Customer LTV, and Monthly Cohort Retention.
<img width="1145" height="638" alt="Screenshot 2026-12-23 101109" src="https://github.com/user-attachments/assets/ab2c9950-7dda-4354-ae17-7eeee6605876" />

5. **📢 Paid Ads & Marketing:** Cross-channel performance (Meta, Google, TikTok), ROAS vs. Spend, CTR, and CPC.
<img width="1334" height="753" alt="Screenshot 2026-12-23 082944" src="https://github.com/user-attachments/assets/6ea8e12e-3626-42e0-ac9a-13977cd629e1" />

---

## 🧭 Key Finding Report()
Ecommerce: 

<img width="521" height="439" alt="image" src="https://github.com/user-attachments/assets/5fc176d4-994e-4f52-b060-202deda408d7" />
<img width="509" height="431" alt="image" src="https://github.com/user-attachments/assets/0e2e7537-81c5-4b74-9cad-c74bde244605" />

SaaS: 

<img width="459" height="381" alt="image" src="https://github.com/user-attachments/assets/ebbaf717-808f-4cb8-a28d-96d3190a3c3e" />
<img width="495" height="413" alt="image" src="https://github.com/user-attachments/assets/efed9387-0cb4-41f2-b9de-7d468486b935" />

Retention & funnel:

<img width="524" height="425" alt="image" src="https://github.com/user-attachments/assets/1ec3a4e1-6ebe-498f-a88f-1c09f17da2e4" />

Paid Ads:

<img width="516" height="338" alt="image" src="https://github.com/user-attachments/assets/79565052-df9c-41d2-8adf-fbd4dbb63de4" />
<img width="519" height="424" alt="image" src="https://github.com/user-attachments/assets/6f1057bc-cc72-491c-bed7-24386b2cc973" />






## 🛠️ Tech Stack
* **BI & Visualization:** Microsoft Power BI (DAX, Power Query / M, Bookmarks & Navigation)
* **Data Profiling & Cleaning:** Power BI
* **Data Modeling:** Star Schema & Dimensional Modeling

---

## 👤 Author
**Kazim Haider Syed**  
*Data Engineering • Business Intelligence • Data Science & AI Automation*
