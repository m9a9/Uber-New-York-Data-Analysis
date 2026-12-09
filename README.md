# 🚕 Uber New York Data Analysis
 
> **Where, when, and through whom does New York City ride-hailing demand concentrate?**
> An end-to-end Python analysis of Uber pickup data that turns raw trip records into demand patterns, rush-hour profiles, dispatch-base concentration, and airport demand insights.

---
 
## 📌 Project Overview
 
Ride-hailing is a demand-driven business: knowing **when** riders request trips, **which bases** serve them, and **where** demand clusters (such as airports) directly affects driver supply planning, pricing, and operations.
 
This project analyzes Uber pickup records in New York City to answer four business questions using Python, from raw CSVs to decision-ready insights.
 
### 🎯 Business Objectives
- Identify **seasonality**: which months and weekdays drive the most pickups.
- Understand **intraday demand**: when the rush hours happen and how they differ across weekdays.
- Measure **demand concentration** across dispatch bases using Pareto (80/20) analysis.
- Quantify and compare **airport-related demand** (JFK, LGA, EWR).
 
---
 
## 📊 Key Findings at a Glance
 
> Figures below come from the notebook outputs, computed on the **100,000-row Jan–Jun 2015 sample** (99,946 rows after de-duplication). Treat them as patterns within this sample, not city-wide totals.
 
| # | Analysis | Headline Insight |
|---|----------|------------------|
| 1 | **Monthly Trends** | **June** had the most pickups (19,620), followed by May (18,660). January was the lowest (13,819); volume grew roughly **42% from January to June**. |
| 2 | **Weekday Patterns** | **Saturday** was the busiest weekday (16,881 pickups) and **Monday** the quietest (11,984). |
| 3 | **Hourly Rush** | Weekdays show a clear evening peak (e.g., Monday ≈ 18:00–19:00, Wednesday peaks at 19:00 with 1,044 pickups); Monday also has a morning bump around 08:00–09:00. Overnight volume bottoms out around 03:00. Saturday ramps up late (1,291 pickups at 23:00). |
| 4 | **Pareto: Dispatch Bases** | Only **3 of 8 bases (B02764, B02682, B02617) generate ~79% of trips**; the top 4 generate ~90%. **B02764 alone accounts for ~40%.** |
| 5 | **Airports** | Airport zones account for ~3.9% of sampled pickups (3,871). **JFK (1,948) and LGA (1,923)** are nearly equal in volume; **EWR had no pickups** in this sample. |
 
---
 
## ❓ Analytical Questions
 
1. Which month recorded the highest number of Uber pickups, and is there a seasonal pattern?
2. At what hours does New York demand peak, and how does that change across the week?
3. Which dispatch bases carry the majority of trips, and how concentrated is demand?
4. How much demand comes from NYC airports, and how do their daily patterns differ?
 
---
 
## 🔄 Project Workflow
 
```mermaid
flowchart LR
    A[Raw Uber CSVs] --> B[Inspect structure & quality]
    B --> C[Clean & transform]
    C --> D[Feature engineering<br/>month, weekday, hour]
    D --> E[EDA & visualization]
    E --> F[Business insights]
```
 
### A. Data Extraction & Preparation
- Loaded the raw Uber NYC pickup files with Pandas.
- Inspected shape, column types, and null counts (`shape`, `info`, `head`).
- Analysis dataset: **100,000 rows × 4 columns** (`dispatching_base_num`, `pickup_date`, `affiliated_base_num`, `locationID`).
 
### B. Data Cleaning & Transformation
 
| Step | What was done | Result |
|------|---------------|--------|
| Column standardization | Stripped whitespace and lower-cased all column names | Consistent, code-friendly schema |
| Data type conversion | Converted `pickup_date` from string to `datetime` | Enables time-based analysis |
| Duplicate detection | Inspected duplicate groups (108 rows involved), then dropped them | 100,000 → **99,946 rows** |
| Validation | Re-checked `duplicated().sum()` after cleaning | **0 duplicates remaining** |
| Feature engineering | Extracted `month`, `weekday`, `hour`, `minute` from timestamps | Foundation for trend and rush-hour analysis |
 
### C. Exploratory Data Analysis
 
#### 1️⃣ Monthly & Weekday Pickup Trends
Cross-tabulated month × weekday and visualized with grouped bar charts (Plotly).
- June recorded the highest monthly volume in the sample; January the lowest.
- Saturday and Friday lead on weekdays; Monday is consistently the lowest.
 
![Monthly Trends](charts\monthly_pickup.png)
<!-- [Insert Chart] Replace with a screenshot of the "Uber Picks up by Month & Weekday" chart -->
 
#### 2️⃣ Hourly Rush Analysis
Aggregated pickups by weekday and hour and plotted one line per weekday.
- Weekday evenings form the main peak; Monday also shows a morning commute bump.
- Weekend nights stay busy late into the evening.
**Key Insights**

- 🌅 **Weekday morning commute:** Mon-Fri pickups rise sharply at **08:00-09:00** (about 650-735 per hour). Weekends show no morning peak, which points to commuter-driven demand.
- 🌆 **Evening is the main rush:** weekday demand peaks at **18:00-19:00**, with **Thursday and Friday the strongest** (about 1,170-1,200 pickups at the peak) and **Monday the weakest** (about 835).
- 🌙 **Weekend nightlife effect:** **Saturday at 23:00 is the highest point of the week (about 1,290 pickups)**, and Friday follows at about 1,210. The late-night demand carries into early Sunday, with about 1,115 pickups at midnight.
- 😴 **Overnight low:** demand bottoms out at **02:00-04:00** on weekdays (about 60-140 pickups per hour).
- 📊 **Three demand profiles:** Mon-Wed share a similar curve, Thu-Fri have the strongest weekday evenings, and Sat-Sun are driven by late-night activity.

**Business impact:** prioritize driver supply for weekday mornings, Thursday/Friday evenings, and Friday/Saturday nights, and use incentives or promotions to lift weak periods like Monday evenings.
 
![Hourly Rush](charts/Hourly_rush.png)
<!-- [Insert Chart] "Hourly Rush by Weekday" line chart -->
 
#### 3️⃣ Dispatch Base Analysis (Pareto)
Ranked bases by trips, computed each base's share and the cumulative share, and plotted a Pareto chart (bars + cumulative line + 80% reference line).
 
| Base | Trips | Share | Cumulative |
|------|------:|------:|-----------:|
| B02764 | 40,267 | 40.29% | 40.29% |
| B02682 | 24,460 | 24.47% | 64.76% |
| B02617 | 14,496 | 14.50% | 79.27% |
| B02598 | 10,644 | 10.65% | 89.92% |
| B02765 | 8,120 | 8.12% | 98.04% |
| B02512 | 1,757 | 1.76% | 99.80% |
| B02835 | 193 | 0.19% | 99.99% |
| B02836 | 9 | 0.01% | 100.00% |
 
**Takeaway:** demand is highly concentrated. Three bases carry about four of every five trips, so base-level performance and capacity matter disproportionately.
 
![Pareto Chart](charts/pareto_bases.png)
<!-- [Insert Chart] "Pareto Chart of Uber Dispatching Bases" -->
 
#### 4️⃣ Airport Demand Analysis
Mapped NYC taxi-zone IDs to airports (`1` = EWR, `132` = JFK, `138` = LGA), then compared hourly demand with a stacked area chart.
 
| Airport | Sampled Pickups |
|---------|----------------:|
| JFK | 1,948 |
| LGA | 1,923 |
| EWR | 0 (none in sample) |
 
- JFK shows an early-morning bump (~06:00) and strong late-evening demand (peak at 23:00, 168 pickups).
- LGA is quiet overnight and builds through the afternoon, peaking around 17:00 and 20:00.
- **[Insert Finding]** your interpretation of the business impact (e.g., staffing or supply positioning).
 
![Airport Demand](charts/airport_demand.png)
<!-- [Insert Chart] "Airport Demand Pressure" area chart -->
 
---
 
## 🧠 Technical Skills Demonstrated
 
| Category | Skills |
|----------|--------|
| **Python & Data Analysis** | Python, Pandas, Data Cleaning, Data Manipulation, Exploratory Data Analysis (EDA) |
| **Analytical Skills** | Trend Analysis, Time-Based Analysis, Demand Analysis, Pareto Analysis, Data Interpretation, Business Insights Generation |
| **Data Visualization** | Plotly Express, Plotly Graph Objects, Pandas/Matplotlib plotting |
| **Data Quality** | Duplicate Detection & Removal, Data Type Conversion, Column Standardization, Data Validation |
 
---
 
## 🛠️ Tools & Technologies
 
| Tool | Purpose |
|------|---------|
| **Python** | Core language |
| **Pandas** | Loading, cleaning, grouping, cross-tabs, concatenation |
| **Plotly (Express & Graph Objects)** | Interactive bar, line, area, and Pareto charts |
| **Matplotlib** | Quick exploratory bar plot (via Pandas plotting) |
| **Jupyter Notebook** | Analysis environment |
 
---
 
## 🔬 Key Analytical Techniques
 
- **Exploratory Data Analysis (EDA):** structure inspection, feature extraction from timestamps, cross-tabulation (month × weekday), and grouped aggregation (weekday × hour).
- **Pareto Analysis (80/20 rule):** ranking, share-of-total, cumulative contribution, and a dual-axis chart to show demand concentration.
- **Time-Series Segmentation:** monthly, weekday, and hourly views to separate seasonality from daily rhythm.
- **Segment Filtering & Mapping:** isolating airport zones with `isin()` and mapping location IDs to named airports.
 
---
 
## 💡 Business Insights & Recommendations
 
> Recommendations are suggested interpretations of the findings. Edit them to match your own conclusions.
 
- **Supply planning:** align driver availability with weekday evening peaks and late Friday/Saturday nights.
- **Capacity focus:** because ~79% of trips flow through three bases, monitoring their performance covers most of the operation.
- **Airport strategy:** JFK and LGA demand differs by hour, so positioning supply by time of day could reduce wait times.
- **[Insert Finding]** any additional insight from your analysis.
 
---
 
## 🗂️ Project Structure
 
```
uber-new-york-analysis/
├── uber_analysis.ipynb          # Main analysis notebook
├── data/                        # [Insert Dataset Source] raw CSVs (not committed if large)
│   └── uber-raw-data-janjune-15_sample.csv
├── images/                      # Chart screenshots used in this README
│   ├── monthly_pickups.png
│   ├── hourly_rush.png
│   ├── pareto_bases.png
│   └── airport_demand.png

└── README.md
```
 
> The notebook also consolidates the monthly 2014 files (Apr–Sep 2014) into a single cleaned dataset: **4,534,327 rows → 4,451,746 rows** after removing 82,581 duplicates, and exports it as `uber_final.csv`.
 
 
## 🚀 Future Improvements
 
- Normalize weekday and monthly counts by the number of days in each period for fairer comparisons.
- Run the same analysis on the full 2015 file and the 2014 files already consolidated in the notebook.
- Add geospatial analysis using taxi-zone IDs (maps and heatmaps of top pickup zones).
- Compare Uber with other for-hire vehicle bases (Lyft and others in the dataset).
- Build an interactive dashboard (Power BI, Streamlit, or Plotly Dash).
- Add forecasting of hourly demand.
 
---
 
## 👤 Author
 
**[Mahmoud Abdelsalam]**
Data Analyst | Python · SQL · Excel · Power BI
🔗 [LinkedIn](www.linkedin.com/in/mahmoud-ahmed09

) · 
