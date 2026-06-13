# 🌍 USA Emission Breakdown — GHG Emissions Analysis (2023)

## Project Overview
Analyzed county-level **Greenhouse Gas (GHG) emissions** across the United States using EPA 2023 data. The goal was to identify the highest-emitting counties, understand emission distribution by population, and visualize geographic emission hotspots.

---

## Dashboard Preview

<img width="1672" height="727" alt="Screenshot 2026-06-13 164429" src="https://github.com/user-attachments/assets/ed4f43d3-0c0f-4016-b0b9-cfb9d9ae9cd3" />


---

## Tools & Technologies

| Tool | Usage |
|---|---|
| **Databricks (Free Edition)** | Data ingestion, SQL querying, Dashboard |
| **Databricks SQL Editor** | Writing and running all queries |
| **Databricks Genie (AI Assistant)** | Used to generate and optimize advanced SQL queries using natural language |
| **Databricks Dashboards** | Map, donut chart, bar chart, scatter plot |
| **CSV (EPA 2023)** | Source dataset |

---

## Dataset

- **Source:** U.S. Environmental Protection Agency (EPA), 2023
- **File:** `Emissions_Data_2023.csv`
- **Key Columns:**
  - `county_name` — Name of the county
  - `county_state_name` — County + State combined
  - `latitude`, `longitude` — Geographic coordinates
  - `GHG emissions mtons CO2e` — GHG emissions in metric tons of CO2 equivalent
  - `population` — County population

---

## SQL Queries

### 1. Emission Per Location (for Map Visualization)
```sql
SELECT county_name, latitude, longitude,
       `GHG emissions mtons CO2e` AS emission
FROM emission_.default.emissions_data
```

### 2. Top 10 Counties by Emission Per Person
```sql
SELECT
  county_state_name,
  SUM(CAST(population AS DOUBLE)) AS population,
  CAST(SUM(CAST(REPLACE(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE)) AS DOUBLE)
    / SUM(CAST(population AS DOUBLE)) AS emission_per_person
FROM emission_.default.emissions_data
GROUP BY county_state_name
ORDER BY emission_per_person DESC
LIMIT 10
```

### 3. Top 10 Counties by Total GHG Emissions
```sql
SELECT
  county_state_name,
  SUM(CAST(REPLACE(`GHG emissions mtons CO2e`, ',', '') AS DOUBLE)) AS total_emission
FROM emission_.default.emissions_data
GROUP BY county_state_name
ORDER BY total_emission DESC
LIMIT 10
```

---

## Key Insights

- 🏭 **Harris County, TX** and **Maricopa County, AZ** are the highest emitting counties with **9.68M** and **9.81M** metric tons CO2e respectively
- 🍕 **Cook County, IL** (Chicago) ranks 3rd highest with **8.11M** metric tons
- 📊 **Higher population counties tend to have lower emission per person** — visible in the scatter plot
- 🗺️ Emission hotspots are concentrated in **Texas, Florida, Illinois, California, and Arizona**
- 🔵 Top 10 counties collectively account for a significant share of total US GHG emissions

---

## Dashboard Visuals

| Visual | Description |
|---|---|
| **Map — Emission Per Location** | Geographic distribution of emissions across US counties |
| **Scatter Plot — Emission Per Population** | Shows inverse relationship between population size and per-person emissions |
| **Donut Chart — Total Emission by %** | Share of top 10 counties in total national emissions |
| **Bar Chart — Top 10 Counties** | Ranked comparison of highest emitting counties |

---

## How to Reproduce

1. Download `Emissions_Data_2023.csv`
2. Upload to Databricks (Free Edition) via **Data Ingestion**
3. Run queries from `queries.sql` in the **SQL Editor**
4. Use **Databricks Genie (AI Assistant)** to generate or refine advanced queries using natural language prompts
5. Build dashboard using **Databricks Dashboards**

---

## Author
**Somya Kala**
- 📎 [GitHub](https://github.com/SOMYAKALA13)
- 💼 [LinkedIn](https://www.linkedin.com/in/somya-kala-235b99220/)
