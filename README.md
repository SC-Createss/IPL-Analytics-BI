# IPL-Analytics-BI
Interactive Power BI dashboard analyzing 1,243 IPL matches (2008–2026) across 15 franchises and 40 venues with star schema modeling, DAX KPIs, and toss/venue chase dynamics.

# IPL Analytics Dashboard (2008–2026)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0B1F5B?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Schema-Star%20Schema-1E4E8C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-0078FF?style=for-the-badge)

Interactive Power BI dashboard analyzing **1,243 IPL matches** (**1,218 completed**) across **15 franchises** and **40 venues** (2008–2026). Built on a star schema with centralized DAX measures, cleaned team and stadium dimensions, and a unified blue palette (`#0B1F5B`, `#1E4E8C`, `#0078FF`).

---

## Executive Snapshot

| KPI | Value | Analytical Context |
| :--- | :--- | :--- |
| **Total Matches** | `1,243` | Full 2008–2026 dataset scope |
| **Completed Matches** | `1,218` | Base population for win %, toss, and margin metrics |
| **Franchises / Venues** | `15` / `40` | Standardized team and stadium dimensions |
| **Toss Win Conversion** | `51.56%` | Slight overall edge across completed matches |
| **Chase vs. Bat-First Win %** | `54.19%` vs. `45.81%` | Chasing holds a historical edge |
| **Avg Win Margin (Runs)** | `31.04` | Tournament-wide defending average (shifts by venue) |
| **Avg Win By Wickets** | `6` | Whole-number display for readability (mean: `6.17`) |

* **Toss decisions:** Captains chose to **field** more often (`810` completed matches: `440` chase wins vs. `370` bat-first wins) than to **bat** (`408` completed matches: `220` chase wins vs. `188` bat-first wins), with chasing leading in both cases.
* **Venue dynamics:** **Wankhede Stadium** leads completed match volume (`131` matches: `59` bat-first wins, `72` chase wins, ~55% chase lean), while **MA Chidambaram Stadium** (`96` matches: `51` bat-first / `45` chase) leans slightly toward defending.
* **Franchise leaders:** Mumbai Indians (`155` wins), Chennai Super Kings (`148` wins), and Royal Challengers Bengaluru (`143` wins) top historical match totals.

---

## Business Questions Addressed

1. Which franchises have the strongest historical winning record across 2008–2026?
2. How have 1st- and 2nd-innings scoring averages evolved by season?
3. Does winning the toss reliably convert into a match win?
4. Do chasing teams outperform batting-first teams across both `field` and `bat` toss calls?
5. What are typical victory margins when defending vs. chasing?
6. Which stadiums show a chase or defend lean under live slicer filtering?

---

## Dashboard Views

### Executive Overview
* KPI strip (`Total Matches`, `Total Venues`, `Total Teams`, `Completed Matches`), `season` slicer, and dynamic `Season Winner` indicator.
* Franchise win rankings across all 15 teams and seasonal 1st- vs. 2nd-innings average score trends.

![Executive Overview](Dashboards/page1_executive_overview.png)

### Toss, Venue, Chase Dynamics
* Toss/chase KPI strip with synced `season`, `city`, and `venue` dropdown slicers (no `(Blank)` entries).
* **Toss Decision Impact** (`field` vs. `bat`) and **Top 10 Venues** (bat-first vs. chase wins).

![Toss, Venue, Chase Dynamics](Dashboards/page2_toss_venue_chase_dynamics.png)

---

## Data Modeling & Hygiene

* **Star Schema:** `Fact_Matches` linked via single-direction `1:*` relationships to `Dim_Team`, `Dim_Venue`, and `Dim_Date`.
* **DAX Layer:** 18+ measures grouped inside `_DAX_Measures`.
* **Cleaning & Fixes:** Standardized franchise names (including `Royal Challengers Bengaluru`), normalized city/stadium mappings, and resolved 6 `Dim_Venue` mismatches against `Fact_Matches[venue]` to eliminate `(Blank)` slicer options.

---

## Repository Structure

```text
IPL-Analytics-BI/
├── Analysis/
│   └── IPL_Analysis.pbix
├── Dashboards/
│   ├── page1_executive_overview.png
│   └── page2_toss_venue_chase_dynamics.png
├── Documentation/
│   └── IPL_analysis_doc.docx
├── Raw_data/
│   └── IPL_Matches_Data_2008_2026.csv
└── README.md
