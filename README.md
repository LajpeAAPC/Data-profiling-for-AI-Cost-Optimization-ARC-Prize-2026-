# Data Profiling for AI Cost Optimization (ARC Prize 2026)
<img width="1308" height="418" alt="Image" src="https://github.com/user-attachments/assets/baac9641-1e93-4e3e-9ba9-1176f55c9a11" />

## 📌 Executive Summary
Companies waste massive budgets when AI systems struggle to process raw data. This project delivers an automated ETL data pipeline and a Tableau dashboard to locate data bottlenecks, providing diagnostic reporting before committing to expensive model training cycles. 

## 🔍 Key Analytical Insights
* **The Complexity Bottleneck:** The **darkest spot on the heatmap** shows **65%** of test scenarios exceeding a complex **10x10** matrix space. **This is the exact data threshold where computing risks rise.** The **KPI Card** shows this was revealed after profiling of the **1,000 core benchmark tasks** with an average task scale of 181.9 grid cells. 
**The Data Scarcity Constraint:** High-density tasks (featuring up to **10 distinct variables/colors**) are paired with highly restricted training samples. This forces system **errors due to a data volume shortage rather than core algorithmic failures.**

## 🛠️ Tech Stack and Analytical Skills 
Link for Python EDA & Data Cleaning: https://github.com/LajpeAAPC/Data-profiling-for-AI-Cost-Optimization-ARC-Prize-2026-/blob/main/Python%20Code

## 📊 Interactive Tableau Dashboard Overview
<img width="1308" height="418" alt="Image" src="https://github.com/user-attachments/assets/baac9641-1e93-4e3e-9ba9-1176f55c9a11" />

**Dashboard Layout Highlights:** 
Includes a structural volume matrix **heatmap for task layouts** and **KPI cards** for executive review.

Link for tableau dashboard:: https://public.tableau.com/authoring/ARC-AGI-2Hackathon2026_Dashboard_/Dashboard1#1

## 🛠️Data Engineering & ETL Pipeline
* **Ingestion & Parsing:** Developed a Python automated script using `pandas` and `json` libraries to ingest nested, semi-structured JSON spatial datasets.
* **Schema Transformation:** Cleaned, parsed, and flattened complex nested arrays into an optimized relational tabular schema (`.csv`) for data warehouse integration.
* **Complexity Categorization:** Applied logic-driven tiering arrays to classify incoming tasks into low, medium, and high operational risk profiles based on total surface area.

## 📊 Business Intelligence & Visualization
* Designed an executive performance dashboard on Tableau.
* Created a **Volume Matrix Heatmap** to reveal task size distribution across the entire benchmark.
* Constructed a **Color Density Scatter Plot** mapping unique variables against available learning constraints.
* Built automated **KPI Cards** to surface baseline data metrics instantly for operations managers.

## 💡 Actionable Data-Driven Recommendations
To optimize infrastructure cost-efficiency, companies should deploy three strategic routing constraints:
1. **Tiered Compute Routing:** Implement an operational **preprocessing filter** based on the **10x10 matrix complexity bottleneck** discovered during benchmarking. Automatically route small, low-complexity grids (the remaining **35% of scenarios under 10x10 cells) to lower-cost,** standard CPU instances. This reserves **expensive GPU infrastructure exclusively for the 65% of high-tier clusters that meet or exceed this 10x10 threshold,** optimizing infrastructure spend."
2. **Synthetic Data Augmentation:** Prioritize synthetic expansion pipelines for complex color densities to **artificially boost training samples before run-time,** minimizing costly, repetitive live infrastructure trials.
3. **Standardized Common-Case Profiling:** Focus near-term deployment budgets on the **most frequent grid dimensions mapped in the volume matrix,** establishing a stable, cost-efficient operational baseline **before scaling to edge-case anomalies.**

   Read the full paper here: https://github.com/LajpeAAPC/Data-profiling-for-AI-Cost-Optimization-ARC-Prize-2026-/blob/main/Paper%20Hackathon%20ARC%20AGI%202026
   
