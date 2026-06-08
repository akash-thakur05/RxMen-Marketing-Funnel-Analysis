# 📊 RxMen — Marketing Funnel Analysis

> **Data Analyst Assignment** | Python + Power BI | UTM Extraction | Funnel Analytics | CPL & ROAS

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=flat&logo=powerbi)
![pandas](https://img.shields.io/badge/pandas-Data%20Cleaning-lightblue?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)

---

## 🧠 Problem Statement

RxMen is a health-tech company running paid marketing campaigns on **Google Ads** and **Meta Ads**. The goal of this assignment was to:

- Extract campaign & ad-level data from raw lead URLs (UTM parameters)
- Build a complete **marketing funnel**: Lead → Consultation Booked → Consultation Completed → Payment
- Merge ad spend data to compute **CPL** and **ROAS** at campaign and ad level
- Visualise the funnel in an interactive **Power BI Dashboard**

---

## 🗂️ Dataset Overview

| File | Description | Rows |
|------|-------------|------|
| `leads.xlsx` | All leads with landing page URLs containing UTM params | 10,000 |
| `consultations.csv` | Consultation bookings and statuses | ~3,500 |
| `payments.csv` | Successful payment records | 1,507 |
| `google_ads.csv` | Google Ads campaign-level spend data | 10 campaigns |
| `meta_ads.csv` | Meta Ads campaign + ad + ad-set spend data | ~20 rows |

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data loading, cleaning, aggregation |
| urllib.parse | UTM parameter extraction from URLs |
| Power BI Desktop | Interactive funnel dashboard |
| DAX | KPI measures (CPL, ROAS, Conversion Rate) |
| openpyxl | Excel output generation |

---

## 🚀 Approach

### Phase 1 — Python (Data Cleaning & Preparation)

```
leads.xlsx
    │
    ▼
Extract UTM params from URL
(utm_source → Channel, utm_campaign → Campaign,
 utm_content → Ad Name, utm_category → Ad Set)
    │
    ▼
Classify Channel (Meta / Google / Unknown)
    │
    ▼
Flag Funnel Stages per user_id
(consult_booked, consult_completed, paid, revenue)
    │
    ▼
Merge Ad Spend (google_ads + meta_ads)
    │
    ▼
Compute CPL & ROAS
    │
    ▼
Save Clean CSVs → outputs/
```

### Phase 2 — Power BI (Dashboard)

- Loaded 5 clean CSVs into Power BI
- Built relationships between tables on `user_id`
- Created DAX measures: `Total Leads`, `Booked Rate`, `Completion Rate`, `Conversion Rate`, `Total Revenue`, `ROAS`, `CPL`
- Built 4 report pages with slicers, bar charts, funnel chart, donut chart, and tables

---

## 📈 Key Findings

### Overall Funnel
| Stage | Count | End-to-End % |
|-------|-------|-------------|
| Leads | 10,000 | 100% |
| Consultation Booked | 3,424 | 34.2% |
| Consultation Completed | 831 | 8.3% |
| Payment Success | 1,507 | 15.1% |

### Channel Performance
| Channel | Leads | Payments | Revenue (INR) | Conv % | Rev Share |
|---------|-------|----------|--------------|--------|-----------|
| Google | 4,485 | 683 | ₹64,97,050 | 15.2% | 56.1% |
| Meta | 5,515 | 824 | ₹82,99,650 | 14.9% | 43.9% |

### 🏆 Best Google Campaign
> **[Acme]_Generic_Search_All_Regions_15th Oct'25**
> ROAS: **491x** | Spend: ₹1,335 | Revenue: ₹6,56,350

### 🏆 Best Meta Ad (by Conversion Rate)
> **02_Display_Creative_B_Jan26**
> Conversion Rate: **30.8%** | Payments: 8 out of 26 leads

### 🏆 Best Meta Ad (by Volume)
> **06_gym_video_ad_27th_oct'2025**
> Leads: 271 | Payments: 43 | Revenue: ₹4,28,100

---

## ⚠️ Data Quality Flags

- **Payments (1,507) > Completed Consultations (831):** Users are paying without a recorded completed consultation. May indicate payment-first flow or under-logging of consultations.
- **Meta spend data incomplete:** Only 20 rows in meta_ads.csv vs 100+ unique ad combinations in leads. CPL/ROAS computed only for matched rows.
- **Google ad-level attribution not possible:** Google URLs do not carry `utm_content`, so only campaign-level analysis is available for Google.
- **[Portal Build]_Search_RegionA ROAS = 1,172x:** Spend recorded as ₹1 — likely incomplete spend data.

---

## 📁 Repository Structure

```
RxMen-Marketing-Funnel-Analysis/
│
├── 📓 RxMen_Analysis_Akash.ipynb      # Python notebook — full analysis
│
├── 📄 RxMen_Documentation.docx        # Metric definitions, cleaning rules,
│                                      # findings & improvement suggestions
│
├── 📂 outputs/
│   ├── leads_clean.csv                # Cleaned leads with UTM + funnel flags
│   ├── google_funnel.csv              # Google campaign funnel + spend + ROAS
│   ├── meta_funnel.csv                # Meta ad-level funnel + spend + ROAS
│   ├── payments_clean.csv             # Clean payments data
│   └── consultations_clean.csv        # Clean consultations data
│
└── 📄 README.md                       # This file
```

> ⚠️ Raw data files (`data/` folder) and `.pbix` file are not included in this repo.
> Power BI dashboard available on request or via Google Drive submission link.

---

## 📊 Power BI Dashboard Pages

| Page | Content |
|------|---------|
| 📊 Overall Funnel | KPI cards, funnel chart, channel slicer |
| 🔵 Google Campaign Funnel | Campaign table with CPL, ROAS, revenue bar charts |
| 🟠 Meta Ad Funnel | Ad-level table, conversion rate chart, revenue by ad |
| 💰 Revenue Analysis | Monthly revenue trend, revenue by channel (donut) |

---

## 🧹 Data Cleaning Highlights

- Extracted UTM params using `urllib.parse.urlparse()` + `parse_qs()` + `unquote()`
- URL-decoded campaign names (e.g. `%27` → `'`, `%20` → space) before joining to ads tables
- `google_ads.csv` loaded with `skiprows=2` to skip metadata header rows
- Users with multiple consultations: flagged as Completed if any record = Completed
- Revenue aggregated as `SUM(amount)` per `user_id` to handle multiple payments

---

## 👤 Author

**Akash Kumar**
MCA Graduate | Data Analyst
Noida, Uttar Pradesh

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/aakash-thakur-90a81b161)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/akash-thakur05)

---

*This project was completed as part of a Data Analyst take-home assignment.*
