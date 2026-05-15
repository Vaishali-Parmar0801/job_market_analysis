# 💼 Job Market Analysis Dashboard

> Analysing job posting trends, salary expectations, skill demand, and hiring competition across experience levels and industries - built in Tableau.

---

## 📊 Project Overview

| Attribute | Detail |
|-----------|--------|
| **Tool** | Tableau |
| **Time Period** | 2017 Q4 – 2021 Q4 |
| **Data Source** | Job Market Dataset (.csv) |
| **Job Levels** | Internship, Entry Level, Associate, Mid-Senior, Director, Executive |
| **Industries** | IT Services, Software, Education, Retail, Media, Travel, Hotels, and more |
| **Key Skill Tracked** | Tableau |

---

## 🔢 Key Metrics by Job Level

| Job Level | # Postings | Competition | Median Exp (yrs) | # Applicants | Expected Salary |
|-----------|------------|-------------|------------------|--------------|-----------------|
| Mid-Senior | 5,384 | 14 | 5 | 76,821 | 892M |
| Associate | 2,558 | 15 | 4 | 38,852 | 235M |
| Entry Level | 1,202 | 19 | 2 | 22,598 | 62M |
| Internship | 23 | 21 | 0 | 478 | 19M |
| Director | 80 | 17 | 8 | 1,357 | 51M |
| Executive | 14 | 12 | 15 | 162 | 16M |

---

## 📁 Files in This Repository

```
📁 Job-Market-Analysis/
│
├── 📊 Job_Market_Data.csv                          # Raw job market dataset
├── 🖼️ Dashboard_Job_Market_Analysis.jpg            # Tableau dashboard screenshot
└── 📄 README.md                                    # This file
```

---

## Dashboard Overview
[Job_market_Analysis] <img width="1635" height="798" alt="Dashboard_Job_Market_Analysis" src="https://github.com/user-attachments/assets/cf759cac-28d3-4cd7-b303-64901ba494f5" />


## 📐 Dashboard Components

The Tableau dashboard includes:

- **KPI Table** - Postings, competition score, median experience, applicants, and salary by job level
- **Posting Trend (Quarterly)** - Line chart from 2017 Q4 to 2021 Q4 with trend line
- **Demand for Tableau Skills** - Bubble chart comparing applicants and postings (Yes vs No)
- **Salary Trend by Experience** - Bar chart showing median expected salary by years of experience bins
- **Industry vs Applicant Treemap** - Treemap showing applicant density across industries
- **Experience Level vs Job Demand** - Bar chart of median years of experience vs total postings by level
- **Map View** - Geographic distribution of job postings across India
- **Filters** - Job Title, Job Posting Date range, Job Skills

---

## 🔍 Key Findings

**Posting Trend (2017-2021)**

Job postings grew from 703 (2017 Q4) to a peak of 2,463 (2020 Q1), then dipped to 1,681 during COVID-related quarters, before recovering to 2,091 by 2021 Q4.

**Tableau Skill Demand**

- 29% of applicants have Tableau skills; 72% of job postings still don't require it
- Only 28% of postings explicitly ask for Tableau - a low barrier, high-differentiation skill

**Salary vs Experience**

Median expected salary peaks sharply at 14–16 years of experience, reflecting the premium on senior-level expertise.

**Experience Level vs Job Demand**

| Level | Median Exp (yrs) | Total Postings |
|-------|-----------------|----------------|
| Internship | 0 | 82 |
| Entry Level | 2 | 4,132 |
| Associate | 4 | 7,084 |
| Mid-Senior | 5 | 13,577 |
| Director | 8 | 209 |
| Executive | 15 | 29 |

**Top Industries by Applicants**

IT Services (10.2, 12%), Software (10.4), Education (10.2, 7%) lead in applicant volume.

---

## 📐 Metric Tree

```
🎯 BUSINESS GOAL: Understand Job Market Demand & Hiring Trends
│
└── ⭐ PRIMARY METRIC: # Job Postings
        │
        ├── 🏆 Competition Score (by level)
        │       └── · Industry
        │
        ├── 💰 Expected Salary
        │       └── · Years of Experience
        │
        ├── 👥 Number of Applicants
        │       ├── · Job Title
        │       └── · Tableau Skill (Yes/No)
        │
        └── 📈 Quarterly Posting Trend
                └── · Date Range Filter
```

---

## 🛠️ Tools Used

- **Tableau** - Interactive dashboard, KPI table, treemap, geographic map, trend charts, bubble chart

---

## 👩‍💻 Author

**Vaishali Parmar**  
Data Analyst | Next Leap Program

---

*This project is part of the Next Leap Data Analytics Program*
