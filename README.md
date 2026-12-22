# IPL-Analytics-BI
Interactive Power BI dashboard analyzing 1,243 IPL matches (2008–2026) across 15 franchises and 40 venues with star schema modeling, DAX KPIs, and toss/venue chase dynamics.

# IPL Analytics Dashboard (2008–2026)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0B1F5B?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Schema-Star%20Schema-1E4E8C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-0078FF?style=for-the-badge)

An interactive Power BI dashboard analyzing **1,243 IPL matches** (**1,218 completed**) across **15 franchises** and **40 venues** from 2008 to 2026. Built on a star schema with centralized DAX measures, standardized franchise and venue dimensions, and a unified blue design system (`#0B1F5B`, `#1E4E8C`, `#0078FF`).

---

## Project Overview & Key Findings

| Metric | Value | Context |
| :--- | :--- | :--- |
| **Total Matches** | `1,243` | Full 2008–2026 dataset scope |
| **Completed Matches** | `1,218` | Basis for win %, toss, and margin KPIs |
| **Franchises / Venues** | `15` / `40` | Standardized team and stadium dimensions |
| **Toss-to-Match Win Rate** | `51.56%` | Slight overall edge across all completed matches |
| **Chase vs. Bat-First Win Rate** | `54.19%` vs. `45.81%` | Chasing holds a historical edge |
| **Avg Win Margin (Runs)** | `31.04` | Tournament-wide defending margin (shifts by venue) |
| **Avg Win By Wickets** | `6` | Whole-number display for readability (mean: `6.17`) |

* **Toss Decisions (`field` vs. `bat`):** Captains chose to **field** roughly twice as often (`810` completed matches: `440` chase wins vs. `370` bat-first wins) as to **bat** (`408` completed matches: `220` chase wins vs. `188` bat-first wins). Chasing outperformed defending in both buckets.
* **Venue Spotlight (Wankhede Stadium):** Highest completed match volume in the dataset (`131` matches: `59` bat-first wins vs. `72` chase wins, `~55.0%` chase lean). By contrast, **MA Chidambaram Stadium** (`96` matches: `51` bat-first / `45` chase) leans slightly toward defending.
* **Franchise Leaders:** Mumbai Indians (`155` wins), Chennai Super Kings (`148` wins), and Royal Challengers Bengaluru (`143` wins) lead historical match totals.

---

## Business Questions Answered

1. Which franchises have built the strongest historical winning record across 2008–2026?
2. How have average 1st- and 2nd-innings scores shifted across seasons?
3. Does winning the toss reliably convert into a match victory?
4. Do chasing teams outperform batting-first teams across both `field` and `bat` toss calls?
5. What are typical winning margins when defending vs. chasing?
6. Which stadiums show strong chase bias vs. defend-friendly conditions under live filtering?

---

## Dashboard Architecture

### Page 1: Executive Overview
* **KPI Strip:** Total Matches, Total Venues, Total Teams, and Completed Matches.
* **Context & Filtering:** `season` slicer paired with a dynamic `Season Winner` indicator.
* **Visuals:** Total wins ranking across all 15 franchises and seasonal 1st- vs. 2nd-innings average score trends.

![Executive Overview](documentation/page1_executive_overview.png)

### Page 2: Toss, Venue, Chase Dynamics
* **KPI Strip:** Toss Win %, Bat First Win %, Chase Win %, Avg Win Margin (Runs), and Avg Win By Wickets.
* **Synchronized Slicers:** `season`, `city`, and `venue` dropdowns with `(Blank)` entries eliminated.
* **Visuals:**
  * **Toss Decision Impact:** `Bat First Wins` vs. `Chase Wins` grouped by `toss_decision` (`field` vs. `bat`).
  * **Top 10 Venues:** Defended vs. chased match outcomes across the 10 highest-volume stadiums.

![Toss, Venue, Chase Dynamics](dashboard/page2_toss_venue_chase_dynamics.png)

---

## Data Modeling & Hygiene

* **Star Schema:** `Fact_Matches` connected via single-direction `1:*` relationships to `Dim_Team`, `Dim_Venue`, and `Dim_Date`.
* **Centralized DAX:** 18+ measures organized inside a dedicated `_DAX_Measures` table.
* **Data Cleaning:**
  * Standardized franchise names across eras (including `Royal Challengers Bengaluru`).
  * Normalized city and venue mappings.
  * Resolved 6 `Dim_Venue` string mismatches against `Fact_Matches[venue]` to eliminate `(Blank)` slicer entries.

---

## Repository Structure

```text
IPL-Analytics-BI/
├── IPL_Analysis.pbix
├── README.md
├── data/
│   └── IPL_Matches_Data_2008_2026.csv
├── exports/
│   ├── page1_executive_overview.png
│   └── page2_toss_venue_chase_dynamics.png
└── slides/
    └── IPL_Analytics_Defense_Deck.pdf
