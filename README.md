# Bui Phi Long — Analytics Engineer & Data Analyst | Portfolio & Interactive BI Showcase

**Executive Portfolio, Cloud Data Warehouse Case Studies & Interactive BI Showcase** built with a standalone **Dark Glassmorphism** design system (`#060607`, `#D6D7E6`, `#08CFFE`, `#9B5CFF`, `#E648B5`).

---

## 👤 Candidate Profile

- **Full Name:** Bui Phi Long (`10/09/2001`)
- **Role:** Analytics Engineer & Data Analyst (`AE & DA`)
- **Experience:** 3 Years in Automated ELT Pipelines, Cloud Data Warehouses (BigQuery), Kimball Star Schema & Executive Power BI Ecosystems
- **Address:** 225 Tran Cung, Cau Giay, Ha Noi, Vietnam
- **Phone:** `037.584.3765`
- **Email:** [longb238@gmail.com](mailto:longb238@gmail.com)
- **LinkedIn:** [linkedin.com/in/bui-philong-7178b1210](https://www.linkedin.com/in/bui-philong-7178b1210/)
- **GitHub:** [github.com/longb238](https://github.com/longb238)
- **Live Portfolio:** [portfolioda-jet.vercel.app](https://portfolioda-jet.vercel.app)
- **Primary Live Power BI Suite (Highlands Coffee):** [Open Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiYmVmYmJmMWQtZGUxNS00M2ZjLWI3ZTMtNWY3NmExMjhhNjMwIiwidCI6IjVlOGIzMjY5LTc2Y2EtNDU3Yy04NDdmLTQ0NGUzZGI5ODZhNyIsImMiOjl9)
- **2-Page CV (PDF):** [`assets/Bui_Phi_Long_Analytics_Engineer_Data_Analyst_CV.pdf`](assets/Bui_Phi_Long_Analytics_Engineer_Data_Analyst_CV.pdf)

---

## 🚀 Key Highlights & Architecture Impact

- **Vincons – Vingroup (`08/2026 – 01/2027` | Analytics Engineer & Data Analyst):**
  - Automated **200,000+ daily HR records** via 4 Power Query Master Workbooks + Task Scheduler and migrated to **Python (`google-cloud-bigquery` SDK, `SchemaField`, `WRITE_TRUNCATE`) → BigQuery Staging → SQL Data Marts → Power BI Scheduled Refresh**, cutting nationwide daily consolidation from **3 hours to 5 minutes** and reducing source input errors by **>90%** via Locked Validation Templates & multi-center UAT.
- **Nippon Express Vietnam (`01/2024 – 07/2026` | Logistics Operations & Data Analyst):**
  - Engineered multi-source ETL & Fact/Dimension models across **7 warehouses**, reconciling 3PL billing & tracking KPIs across **6,800+ annual delivery trips** (**UNIQLO 5,300+** & **MUJI 1,536+** trips, **180+ delivery staff**) while sustaining **>99% SLA**.
- **1. Highlands Coffee Cloud DWH & 8-Screen BI Suite ([Live Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiYmVmYmJmMWQtZGUxNS00M2ZjLWI3ZTMtNWY3NmExMjhhNjMwIiwidCI6IjVlOGIzMjY5LTc2Y2EtNDU3Yy04NDdmLTQ0NGUzZGI5ODZhNyIsImMiOjl9) · [GitHub Repo](https://github.com/longb238/highlands-coffee-cloud-dwh-bi)):**
  - Loaded **1,464,312 rows** (10 CSV tables) into Google BigQuery, modeled an 11-table Kimball Star Schema + `mart_store_day` pre-aggregation across **39.59B VND Net Sales** (+11.4% SSSG YoY, 26.7% Store Contribution), and quantified **>528.8M VND/quarter** profit recovery via 24 governed DAX measures.
- **2. Shopee Warehouse Operations & SLA Performance Dashboard ([Live Shopee Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiZDhiOWE3YTMtYzMwMi00NDNiLWJiMzUtOWQxNjgyYTg2MzhkIiwidCI6IjVlOGIzMjY5LTc2Y2EtNDU3Yy04NDdmLTQ0NGUzZGI5ODZhNyIsImMiOjl9)):**
  - 1-to-many Kimball Star Schema & DAX bottleneck diagnostics tracking On-Time SLA %, Late Rate %, and Average Lead Time.

---

## 📂 Repository Structure

| Path | Description |
| :--- | :--- |
| `index.html` / `test.html` | Standalone production portfolio & multi-tab interactive BI showcase (Desktop + Mobile-First, Bilingual EN/VI) |
| `assets/Bui_Phi_Long_Analytics_Engineer_Data_Analyst_CV.pdf` | Latest 2-page Analytics Engineer & Data Analyst CV (PDF) |
| `assets/highlands/*.png` | 8 4K Power BI report screens (`01_home_cover.png` – `08_business_glossary.png`) + `star_schema_model.png` |
| `profile-long-portrait.jpg` | Executive portrait (`760×856`) + `portrait-fallback.js` Base64 standalone fallback |
| `Bui_Phi_Long_Data_Analyst.vcf` | Smart Digital Business Card (`vCard 3.0`) |
| `portfolio-bi-dataset.json` | Structured JSON metadata & Kimball Star Schema catalog |
| `manifest.json` | Mobile PWA home-screen configuration |
