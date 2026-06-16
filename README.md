## Overview

With the mass adoption of AI, small businesses face a growing question: should they invest in AI-generated ads or continue producing human-generated content?

This project answers that question with data — analysing 697 ad campaigns across 5 platforms and 5 industries to compare performance, cost efficiency, and platform suitability of AI vs human-generated advertisements.

> **Data source:** Synthetic dataset modelled on [Sprout Social Q1 2024 Pulse Survey](https://sproutsocial.com/insights/post-performance-report-april-2024) findings

---

## Dataset Summary

- **Raw Rows:** 745 | **After Cleaning:** 697
- **Columns:** 19

| Category | Columns |
|---|---|
| Campaign Information | Campaign ID, Date, Platform, Ad Type |
| Target Audience | Age Group, Gender |
| Campaign Details | Industry, Objective, Voice Over |
| Performance Metrics | Impressions, Clicks, CTR (%), Conversions, Conversion Rate (%), Engagement Rate (%) |
| Financial Metrics | Ad Spend (USD), Revenue (USD), ROAS |
| Production | Production Hours |

**Missing Values Handled:**

| Column | Missing Count |
|---|---|
| Engagement Rate | 27 |
| Revenue USD | 24 |
| Industry | 23 |
| Ad Spend USD | 20 |
| Target Age | 19 |
| Conversions | 18 |
| Production Hours | 15 |
| Objective | 14 |
| Target Gender | 11 |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial dataset construction |
| Power BI (Power Query) | Data cleaning and transformation |
| DAX | Custom measures and calculated columns |
| Power BI Desktop | Dashboard and visualisation |

---

## Steps

### 1. Data Cleaning in Power Query
- Changed data types across all 19 columns
- Removed 12 duplicate records
- Standardised inconsistent platform names — `"FB"`, `"facebook"`, `"Face Book"` → `"Facebook"`
- Standardised Ad Type labels — `"AI"`, `"ai-generated"`, `"AI_Generated"` → `"AI-Generated"`
- Resolved mixed date formats (3 different conventions) → unified Date type
- Filtered impossible CTR values (>100%) — data entry errors
- Filtered impossible Conversion Rate values (>100%)
- Removed negative Ad Spend values
- Handled missing numerical values using median imputation
- Flagged extreme ROAS outliers (500–2000x) using a conditional column

### 2. Feature Engineering
- Created `ROAS_Flag` column to identify and filter ROAS outliers during analysis

### 3. DAX Measures & Data Model
- Built a DateTable connected to Raw_Ad_Data via a one-to-many relationship
- Created custom measures:
  - `Avg CTR`, `Avg Conversion Rate`, `Avg ROAS`
  - `Total Revenue`, `Total Spend`
  - `Cost per Conversion`
  - `Avg Production Hours`
  - `Rev per Hour AI`, `Rev per Hour Human`

### 4. Power BI Dashboard
Built a 3-page interactive dashboard:

**Page 1 — Performance**
Overall KPI comparison between AI and Human ads — CTR, ROAS, Cost per Conversion — with interactive Platform and Industry slicers.

**Page 2 — Cost & Efficiency**
Production hours comparison, ad spend analysis, scatter plot of spend vs revenue, and revenue per production hour split by ad type.

**Page 3 — Platform & Industry Context**
ROAS by platform, CTR by industry, conversion rate by platform, and a matrix table showing ROAS across all industry and ad type combinations.

---

## Key Findings

| Metric | AI-Generated | Human-Generated | Result |
|---|---|---|---|
| Avg ROAS | 12.05x | 4.01x | ✅ AI Wins (3x higher) |
| Avg CTR | 5.82 | 6.05 | ✅ Human Wins |
| Avg Conversion Rate | Higher | Lower | ✅ AI Wins |
| Avg Production Hours | 2.3 hrs | 13.9 hrs | ✅ AI Wins (6x faster) |
| Avg Ad Spend | $160K | $267K | ✅ AI Wins (42% cheaper) |
| Revenue Generated | ~$1.3M | ~$0.6M | ✅ AI Wins (2x more) |
| Revenue per Hour | $1,560 | $144 | ✅ AI Wins (10x more efficient) |

---

## Business Recommendation

The data makes a strong case for AI-generated ads across every metric that affects a business's bottom line. AI ads deliver 3x the return on ad spend at 42% lower cost, are produced 6x faster, and generate 10x more revenue per production hour — making them the smarter investment for businesses watching both budget and time.

The one exception is CTR, where human ads attract slightly more clicks (6.05 vs 5.82). Human creativity still holds an edge in capturing initial attention.

**Recommended strategy:**
- Use **AI ads** for performance campaigns — conversions, traffic, retargeting
- Use **human content** for top-of-funnel campaigns where emotional connection drives the first click
- Start with **LinkedIn and YouTube** — strongest AI advantage (ROAS of 12.1x and 12.7x respectively)

> *AI ads do more with less. But when it comes to stopping someone mid-scroll, humans still have something AI hasn't matched yet.*

---

## Dashboard Preview

![Performance Page](dashboard_screenshots/performance.png)
![Cost & Efficiency Page](dashboard_screenshots/cost_efficiency.png)
![Platform & Industry Page](dashboard_screenshots/platform_industry.png)

---

## How to Open

This project was built entirely in Power BI Desktop.

1. Download `AI_vs_Human_Ads.pbix`
2. Open in Power BI Desktop
3. Refresh data if prompted

---

## Project Structure

```
ai-vs-human-ads-analysis/
│
├── AI_vs_Human_Ads.pbix                    # Power BI dashboard file
├── ai_vs_human_ads_MESSY.xlsx              # Raw dataset (pre-cleaning)
├── AI_vs_Human_Portfolio_Project.docx      # Full analysis report
└── README.md                               # This file
```

---

## Author

**Dr. Ifunanya Grace Nze**
Data Analyst | Business Development

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/drifunanyanze)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black)](https://github.com/nzeifygrace-jpg)

