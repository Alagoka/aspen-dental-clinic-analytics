# Aspen Dental Clinic Analytics — Patient Experience Study

> A consulting-grade analytics engagement analyzing patient experience across 30 Aspen Dental clinics in 15 U.S. cities and 5 regions — built as a portfolio project demonstrating client analytics, healthcare analytics, and data storytelling skills.

---

## Dashboard Preview

![Aspen Dental Power BI Dashboard](images/dashboard_screenshot.png)

---

## Project Overview

Aspen Dental operates clinics across multiple U.S. regions but lacked a structured, data-driven approach to understanding how patients experience care at each location. Without this visibility, regional managers could not identify underperforming clinics, diagnose complaint patterns, or direct operational resources effectively.

This project analyzes 30 clinics across 15 cities and 5 regions to uncover complaint and compliment patterns, measure sentiment by location, and deliver region-specific recommendations that align clinic performance with patient expectations.

---

## Key Findings

- **Billing complaints appear in 83% of all 30 clinics** across every region — a corporate-level systemic issue, not individual clinic failures
- **Clinics without upselling complaints score 5.9 points higher** on average — directly quantifying the business cost of aggressive sales tactics
- **Anxiety Management and Clinical Excellence are praised in 83% of locations** — strong clinical delivery is being undermined by administrative practices
- **Philadelphia clinics rank bottom 4 network-wide** and carry Emergency Care complaints — the most severe category in the dataset
- **Texas is the most operationally consistent region** — recommended as the benchmark for network-wide replication
- **Star ratings (avg 4.47) mask true satisfaction** — sentiment analysis of review text reveals a Neutral-category network, not a Positive one

---

## Deliverables

| Deliverable | Description |
|---|---|
| Power BI Dashboard | 4-page interactive dashboard — Executive Overview, Regional Deep Dive, Clinic Performance Rankings, Theme Analysis |
| Executive Presentation | 12-slide C-suite deck with speaker notes covering all findings and recommendations |
| Strategic Recommendations | 5 prioritised recommendations with business cases, implementation steps, success metrics, and risk of inaction |
| EDA Report | Descriptive statistics, regional analysis, city rankings, theme frequency, and 6 key analytical findings |
| Customer Review Analysis | Complaint and compliment theme frequency, severity classification, patient voice examples, regional voice comparison |
| Business Insights Report | 9 structured business insights across 5 strategic themes connecting data findings to business decisions |
| Master Dataset | Clean Power BI-ready Excel file with 19 fields, derived sentiment categories, theme tags, clinic rankings, and regional averages |
| Data Collection Template | 15-field structured collection framework with data dictionary, quality checklist, and methodology notes |

---

## Project Scope

- **Clinics:** 30 Aspen Dental locations
- **Cities:** 15 U.S. cities across 5 regions
- **Regions:** Northeast, South, Midwest, Texas, West
- **Reviews Analyzed:** 1,334 individual patient reviews
- **Data Sources:** Google Maps, Yelp, Healthgrades
- **Project Duration:** 12 structured phases from problem definition through portfolio packaging

---

## Methodology

1. Designed a 15-field data collection framework with a 9-point quality checklist
2. Collected 10-15 reviews per clinic sorted by Most Relevant for representative sampling
3. Scored each clinic on a 0-100 sentiment scale based on review text analysis
4. Extracted and tagged 6 complaint themes and 6 compliment themes per clinic
5. Derived sentiment categories (Positive 90+, Neutral 75-89, Negative below 75)
6. Calculated city averages, regional averages, and clinic rankings
7. Built a 4-page Power BI dashboard and produced a full consulting deliverable suite

---

## Tools and Technologies

| Category | Tools |
|---|---|
| Data Collection | Google Maps, Yelp, Healthgrades |
| Data Cleaning | Excel (Power Query), Python (pandas) |
| Analysis | Excel, Python |
| Visualisation | Power BI (DAX, Power Query) |
| Reporting | Microsoft Word, PowerPoint |
| AI-Augmented | Claude (analytical synthesis and document production) |

---

## Repository Structure
aspen-dental-clinic-analytics/

│
├── README.md
│
├── data/
│   ├── Aspen_Dental_Data_Collection_Template.xlsx
│   └── Aspen_Dental_Master_Dataset_Phase5_Clean.xlsx
│
├── reports/
│   ├── Aspen_Dental_Phase1_Business_Problem_Definition.docx

│   ├── Aspen_Dental_Phase2_Project_Charter.docx

│   ├── Aspen_Dental_Phase6_EDA.docx

│   ├── Aspen_Dental_Phase7_Customer_Review_Analysis.docx

│   ├── Aspen_Dental_Phase8_Business_Insights.docx

│   └── Aspen_Dental_Phase11_Strategic_Recommendations.docx

│

├── presentation/

│   └── Aspen_Dental_Executive_Presentation.pptx

│

├── dashboard/

│   └── Aspen_Dental_Dashboard.pbix

│

└── images/

└── dashboard_screenshot.png

---

---

## Regional Performance Summary

| Rank | Region | Avg Score | Highlights |
|---|---|---|---|
| 1 | West | 87.3 | Highest average — driven by Las Vegas and Seattle Bonney Lake |
| 2 | Texas | 86.2 | Most consistent region — lowest standard deviation, every clinic above network average |
| 3 | South | 85.0 | Strong staff culture — upselling pressure the primary complaint driver |
| 4 | Northeast | 84.5 | Highest variance — contains both best (98) and worst (74) clinics in the network |
| 5 | Midwest | 83.7 | Lowest average — upselling complaints present in all 6 clinics |

---

## Top and Bottom Performing Clinics

**Top 5:**
1. New York #1 — Score 98 (Positive)
2. Seattle Bonney Lake — Score 96 (Positive)
3. Houston Stafford — Score 94 (Positive)
4. Las Vegas #1 — Score 94 (Positive)
5. Atlanta #2 — Score 90 (Positive)

**Bottom 5:**
26. Columbus Pickerington — Score 79 (Neutral)
27. Philadelphia #2 — Score 78 (Neutral)
28. Indianapolis #1 — Score 78 (Neutral)
29. Seattle Puyallup — Score 78 (Neutral)
30. Philadelphia #1 — Score 74 (Negative)

---

## Strategic Recommendations Summary

1. **Reform Billing Communication Network-Wide** — Mandate upfront cost disclosure before treatment begins across all 30 clinics (Owner: Chief Commercial Officer — Immediate)
2. **Revise Upselling Incentive Structures** — Restructure staff performance metrics away from treatment volume toward patient satisfaction scores (Owner: Chief Commercial Officer — Immediate)
3. **Implement Philadelphia Recovery Plan** — City-specific crisis intervention including clinical audit and management review (Owner: Northeast Regional VP — Immediate)
4. **Roll Out Financial Transparency Training** — Train all clinic staff on proactive cost communication using the 7 top-performing clinics as the model (Owner: VP Operations — 60 Days)
5. **Replicate Texas Operational Model** — Commission a formal study of Texas management practices and replicate in the Midwest and Northeast (Owner: VP Operations — 90 Days)

---

## Author

**Wilcox Alagoka**
Data and Analytics Consultant
wilcox.alagoka@gmail.com
[GitHub](https://github.com/Alagoka)

---

*This is a portfolio project. All data sourced from publicly available patient reviews on Google Maps, Yelp, and Healthgrades. No proprietary or confidential Aspen Dental data was used.*