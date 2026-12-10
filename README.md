# AI Job Market Analysis
### Trends, Skills, and Salary Insights using SQL and Power BI

A one-time snapshot analysis of 151,445 global AI/ML job salary records (2020–2025), built with a full SQL-to-dashboard pipeline and AI-assisted insight synthesis.

---

## 📌 Project Overview

This project analyzes a large-scale AI/ML job salary dataset to uncover hiring trends, salary patterns, the effect of seniority and remote work on pay, and the geographic distribution of AI roles — presented through an interactive Power BI dashboard built on top of a MySQL database.

**Business Questions Answered:**
1. How have AI/ML job postings grown over time (2020–2025)?
2. Which job titles are most common, and which actually pay the most?
3. How does salary vary by experience level?
4. Does remote work command a pay premium over on-site roles?
5. Which countries dominate hiring volume and pay the highest salaries?
6. Does company size affect average pay?
7. Does seniority correlate with greater access to remote work?

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **MySQL** | Database design, data cleaning (non-destructive SQL view), analysis queries |
| **Power BI** | Interactive 2-page dashboard with DAX measures, KPIs, charts, map/treemap |
| **Claude (AI)** | Cleaning strategy, SQL/DAX debugging, job-category taxonomy design, insight synthesis |

---

## 📂 Repository Structure

```
ai-job-market-analysis/
├── README.md                          <- you are here
├── data/
│   └── raw/salaries.csv               <- original dataset (151,445 rows)
├── sql/
│   ├── setup.sql                      <- database & table creation
│   ├── cleaning_view.sql              <- non-destructive salaries_clean view
│   └── analysis_queries.sql           <- all 9 analysis queries
├── powerbi/
│   └── dashboard.pbix                 <- Power BI dashboard file
├── screenshots/
│   ├── executive_summary.png
│   └── deep_dive.png
└── report/
    └── AI_Job_Market_Analysis_Report.pdf   <- full written report
```

---

## 🔑 Key Insights

1. **Data roles dominate hiring volume, but leadership roles dominate pay.** Data Scientist (18,751 postings) is the most common title, yet Engineering Manager ($258,211 avg) and Head of AI ($249,560 avg) pay far more.
2. **The AI job market exploded after 2022** — postings grew from 1,661 (2022) to 62,241 (2024), a ~37x increase.
3. **Salary growth is plateauing, not declining** — avg salary rose from $102K (2020) to $159.6K (2024), then eased slightly to $157K (2025).
4. **Seniority carries a 2x pay multiplier** — Executives average $200K vs. $99K for Entry-level.
5. **On-site roles out-earn remote roles** — $159,383 avg vs. $151,286 for remote, challenging the "remote pays more" assumption.
6. **Remote access doesn't scale with seniority** — even Senior roles remain mostly on-site.
7. **The US anchors the global market** — 89% of postings, and the highest average pay ($163,905).
8. **Company size barely affects pay** — Large ($159K) and Medium ($158K) companies pay almost identically.

*(Full insights, methodology, and SQL code: see [report/AI_Job_Market_Analysis_Report.pdf](./report/AI_Job_Market_Analysis_Report.pdf))*

---

## 📊 Dashboard Preview

**Executive Summary**
![Executive Summary]("C:\Users\nanda\OneDrive\Pictures\Screenshots\executive_summary.png.png")

**Deep Dive**
![Deep Dive]("C:\Users\nanda\OneDrive\Pictures\Screenshots\deep_dive.png.png")

---

## 🧹 Methodology Summary

1. Profiled raw data (nulls, duplicates, types) in Python before any cleaning decisions.
2. Loaded raw CSV into MySQL via `LOAD DATA INFILE`.
3. Built a non-destructive SQL **view** (`salaries_clean`) for readable labels and an engineered `job_category` column — raw data was never modified.
4. Wrote 9 analytical SQL queries to directly answer the business questions.
5. Connected Power BI (Import mode) to MySQL and built a 2-page interactive dashboard with 5 DAX measures.
6. Used an AI assistant throughout for cleaning strategy, debugging, taxonomy design, and insight synthesis.

---

## 🚀 What I'd Do Next

- Join against a skills-extraction source to analyze which specific technical skills correlate with top pay
- Convert to a refreshable, live-connected dashboard
- Run statistical significance testing on the on-site vs. remote salary gap

---

## 📬 Contact

*(B.Eranna Eshwar Reddy, https://www.linkedin.com/in/eshwar-reddy-818183391/, reshwar527@gmail.com)*
