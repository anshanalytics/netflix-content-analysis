# NETFLIX CONTENT ANALYTICS
### Interactive Business Intelligence Dashboard | Power BI

<p align="center">
  <img src="https://img.shields.io/badge/POWER%20BI-DASHBOARD-E50914?style=for-the-badge&logo=powerbi&logoColor=white" />
  <img src="https://img.shields.io/badge/POWER%20QUERY-DATA%20CLEANING-1A1A1A?style=for-the-badge&logo=powerbi&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-ANALYTICS-1A1A1A?style=for-the-badge&logo=microsoft&logoColor=white" />
</p>

<p align="center">
  <strong>Turning Netflix data into meaningful business insights.</strong>
</p>

---

## 01. PROJECT OVERVIEW

The Netflix Content Analytics project is an interactive Business Intelligence solution developed using Microsoft Power BI.

The project analyzes Netflix's movies and TV shows to identify patterns in content distribution, genre popularity, director contributions, country-wise availability, and content ratings.

Using Power Query for data preparation and DAX for analytical calculations, raw dataset information is transformed into an interactive dashboard that makes complex data easier to understand.

## 02. BUSINESS PROBLEM

Netflix offers a large collection of movies and TV shows across different countries, genres, and content categories.

Analyzing this extensive content library can help identify distribution patterns and understand the composition of its catalog.

This project focuses on answering the following business questions:

- What percentage of Netflix's content consists of Movies and TV Shows?
- Which genres have the highest representation?
- Who are the top 10 directors based on the number of titles?
- Which countries have the highest number of titles?
- How is content distributed across different age ratings?
- How has the number of titles added to Netflix changed over time?

**Objective:** Convert raw Netflix data into actionable insights through interactive data visualization.

## 03. DATASET

| Dataset Attribute | Description |
|---|---|
| Dataset Name | Netflix Movies and TV Shows |
| Data Source | Kaggle |
| Total Records | 8,807 |
| Total Columns | 12 |
| File Format | CSV |

**Dataset:** [Netflix Movies and TV Shows – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

The dataset contains information about show IDs, content types, titles, directors, cast, countries, dates added, release years, ratings, durations, genres, and descriptions.

## 04. TOOLS & TECHNOLOGIES

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Measures and analytical calculations |
| CSV Dataset | Source data |

## 05. DATA CLEANING & TRANSFORMATION

Data preparation was performed using Power Query to improve data quality and ensure consistency.

Key operations included:

- Removed duplicate records.
- Handled missing and null values.
- Replaced missing Director, Cast, and Country values with `Unknown`.
- Applied Trim and Clean transformations to text columns.
- Corrected column data types.
- Extracted Year and Month from the Date Added column.
- Separated Duration into numerical values and units.
- Prepared the cleaned dataset for analysis and reporting.

## 06. ANALYSIS PERFORMED

| Analysis | Business Purpose |
|---|---|
| Content Distribution | Compare Movies and TV Shows |
| Genre Analysis | Identify the most common genres |
| Director Analysis | Find the top 10 directors by title count |
| Country Analysis | Understand country-wise content distribution |
| Rating Analysis | Examine content rating categories |
| Content Growth | Analyze yearly additions to Netflix |

## 07. KEY INSIGHTS GENERATED

The dashboard enables exploration of the following business insights:

**Content Distribution**
- Understand the proportion of Movies and TV Shows in the Netflix catalog.

**Genre Performance**
- Identify genres with the highest number of titles.

**Director Analysis**
- Discover directors with the largest number of titles on Netflix.

**Geographical Distribution**
- Explore how Netflix content is distributed across countries.

**Rating Analysis**
- Identify the most frequently occurring content rating categories.

**Content Growth**
- Understand historical trends in titles added to Netflix.

*Note: Specific numerical findings can be added after validating the final dashboard results.*

## 08. DASHBOARD PREVIEW

<p align="center">
  <img src="images/netflix_dashboard.png" alt="Netflix Content Analytics Power BI Dashboard" width="100%" />
</p>

<p align="center">
  <sub>Netflix Content Analytics | Interactive Power BI Dashboard</sub>
</p>

## 09. DASHBOARD FEATURES

- Interactive content type filtering.
- Release year, country, and genre slicers.
- KPI cards for high-level metrics.
- Movie and TV Show distribution.
- Top 10 director analysis.
- Genre-wise content analysis.
- Country-wise content visualization.
- Content rating distribution.
- Netflix content addition trends.

## 10. PROJECT STRUCTURE

```text
NETFLIX-CONTENT-ANALYTICS/
│
├── images/
│   └── netflix_dashboard.png
│
├── Netflix_Dashboard.pbix
│
├── netflix_titles.csv
│
└── README.md
```

## 11. AUTHOR

**ANSH SHARMA**

Aspiring Data Analyst

Power BI | SQL | Python | Excel

[GitHub Profile](https://github.com/anshanalytics)

---

<p align="center">
  <strong>DATA • ANALYSIS • INSIGHTS</strong>
  <br/>
  <sub>Built with Microsoft Power BI</sub>
</p>
