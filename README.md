# 📊 Regional Sales Analysis – EDA & Interactive Dashboard

## 🚀 Project Overview
This project delivers an **end-to-end data analytics workflow**:  
- Cleaned and transformed raw sales data covering **5 years across U.S. regions**.  
- Conducted **Exploratory Data Analysis (EDA)** to uncover sales, profit, and margin patterns.  
- Designed an **interactive Power BI dashboard** for business leaders to self-serve insights and make data-driven decisions.  

**Business Problem:**  
Sales performance across regions lacked consistency, with unclear seasonality, SKU concentration, and channel profitability. This project bridges that gap with a data-backed strategy.  

---

## 🔑 Key Contributions
- **Data Pre-processing & Feature Engineering**  
  - Standardized tables (Sales, Customers, Products, Regions, Budgets).  
  - Built new features: `profit`, `profit_margin_pct`, `order_month`, and geographic mappings.  
  - Ensured **zero missing values** and no duplicates.  

- **Exploratory Data Analysis (EDA)**  
  - Seasonal revenue patterns (high in May–June, dip in January).  
  - Product performance: Products 26 & 25 drive ~25% of total sales.  
  - Channel mix: Wholesale dominates (54%), but Export yields highest margins.  
  - Geographic split: California leads ($230M revenue), Northeast underperforms.  
  - Customer segmentation: Identified high-revenue but low-margin clients for renegotiation.  

- **Power BI Dashboard**  
  - **Page 1 – Performance Summary:** KPIs (Revenue, Profit, Margin %), Seasonal Trends, Regional Map.  
  - **Page 2 – Customer Segmentation:** Revenue vs. Margin scatter, Top/Bottom 10 customers.  
  - **Page 3 – Revenue Scenarios:** What-if analysis for channels, product mix, and regional growth.  

---

## 📈 Key Insights
- 📌 **Seasonality:** January dips ($95M) vs. strong spring peaks.  
- 📌 **SKU Concentration:** Top 2 products = 25% of sales.  
- 📌 **Channel Trade-off:** Wholesale high volume, Export high margins (~38%).  
- 📌 **Geographic Dominance:** California + West region = largest sales swings.  
- 📌 **Customer Risk:** Some $10M+ clients run on <36% margin → discounting concerns.  

---

## 💡 Recommendations
- **Seasonal Promotions:** Boost January sales with targeted campaigns.  
- **Product Strategy:** Scale Products 26 & 25, phase out unprofitable SKUs.  
- **Channel Focus:** Incentivize Export for margin, expand Wholesale with volume deals.  
- **Regional Growth:** Replicate California’s playbook in Northeast & Midwest.  
- **Margin Controls:** Monitor and flag low-margin orders for intervention.  

---

## 🛠️ Tech Stack
- **Python (EDA):** Pandas, NumPy, Matplotlib, Seaborn for cleaning & visualization.  
- **Power BI:** Data modeling, DAX measures, interactive dashboards.  
- **Data:** 5 years of sales transactions (products, customers, regions, channels, budgets).  

---

## 📂 Folder Structure
```
.
├── data/
│   └── Sales_data(EDA Exported).csv
├── dashboard/
│   └── SALES REPORT.pbix
├── docs/
│   └── PPT --- Regional Sales Analysis.pptx
├── notebooks/
│   └── Sales_EDA.ipynb  # optional Python workflow
└── README.md
```

---

## 🎯 Why This Project Stands Out
- Combines **business impact + analytics rigor**.  
- Showcases both **technical skill (EDA, feature engineering, dashboarding)** and **strategic thinking (recommendations)**.  
- Demonstrates **end-to-end ownership** — from raw CSV → insights → Power BI delivery.  

---

## 📎 Author
**Rupesh Gavli**  
Aspiring Data Analyst | Skilled in Python, SQL, and Power BI  

**Linkedin :** www.linkedin.com/in/rupesh-gavli

**E-mail :** rupeshgavli2003@gmail.com