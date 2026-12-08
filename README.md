# 📊 Spaiza — End-to-End Business & Supply Chain Analytics Dashboard


## 📌 Project Overview
An interactive, 6-page executive **Power BI** dashboard developed for **Spaiza** to monitor and optimize commercial and operational performance across **B2B Sales, Customer Segmentation, Order Fulfillment, Procurement, and Manufacturing**.

The solution transforms multi-table operational data into actionable business insights, supported by a bilingual (English/Arabic) executive recommendations report.

---

## 🗂️ Dashboard Architecture (6 Pages)
1. **Overview:** Executive summary of Net Sales, Net Profit, Margin %, Total Orders, and monthly performance trends.
2. **Sales & Customer Analysis – 1 (Product & Pricing):** SKU performance, category contribution, discount impact, and Average Order Value (AOV) analysis.
3. **Sales & Customer Analysis – 2 (Customer Segments & Geography):** Revenue breakdown by customer tier, geographic distribution, and repeat purchase behavior.
4. **Sales & Customer Analysis – 3 (Payments & Fulfillment):** Delivery success rates, cancellation/return tracking, delivery cost efficiency, and payment method mix.
5. **Production – 1 (Procurement & Supplier Performance):** Total purchase spend, supplier reliability, and full vs. partial delivery tracking.
6. **Production – 2 (Manufacturing Efficiency & Waste):** Production yield %, batch status monitoring, and SKU-level waste analysis.

---

## 🛠️ Tools & Technical Methodology
* **Data Modeling:** Star-schema relational model connecting fact tables (`Sales_Transactions`, `Purchases`, `Production`) with dimension tables (`Products`, `Customers`, `Suppliers`, and a dynamic `Date` table).
* **Custom DAX Measures:** Engineered dynamic KPIs including `Net Profit Margin %`, `Average Order Value (AOV)`, `Delivery Success Rate %`, `Full vs. Partial Delivery Rate %`, `Production Yield %`, and `Waste Rate %`.
* **UI/UX Design:** Custom navigation sidebar, consistent corporate color palette, conditional formatting, and dynamic month filtering.

---

## 💡 Key Insights & Business Recommendations
* **Pricing & Promotion Restructuring:** Flat promotions eroded profit margins by **5.1%** and reduced AOV by **42%**. *Recommendation:* Transition to tiered, volume-based discounts with minimum order thresholds.
* **Procurement & Vendor SLAs:** **32.2%** of purchase orders experienced partial deliveries (peaking at **40.5%** for a key vendor). *Recommendation:* Enforce stricter vendor SLAs and onboard backup suppliers ahead of peak demand.
* **Production Waste Reduction:** Overall plant waste averaged **3.27%**, but specific spice blends reached **5.37%**. *Recommendation:* Conduct targeted quality and packaging audits on high-waste SKUs.
* **Cash Flow Optimization:** High reliance on cash transactions (**51.1%**). *Recommendation:* Introduce early-settlement incentives to accelerate bank-transfer collections.

---

