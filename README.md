# A/B Testing Analysis: Landing Page Conversion Optimization

## Project Overview

This project presents an end-to-end A/B testing analysis to evaluate the impact of a redesigned landing page on user conversion rates. The analysis combines SQL-based data modeling, statistical hypothesis testing, business intelligence visualization, and actionable business recommendations.

---

## Business Problem

### Objective
Determine whether the redesigned landing page (**Variant B**) significantly improves conversion rates compared to the existing page (**Variant A**).

### Key Metrics

**Primary Metric**
- Conversion Rate

**Secondary Metrics**
- CTA Click Rate
- Revenue per Session

---

## Technical Stack

- **Database:** PostgreSQL
- **Analysis:** Microsoft Excel
- **Visualization:** Power BI

---

## Data Architecture

A star schema was designed to support efficient analytics and reporting.

### Fact Tables
- Sessions
- Conversions

### Dimension Tables
- Users
- Experiment Assignment

### Analytical Tables
- Testing Table
- Revenue Distribution

---

## Key Findings

### Overall Results

| Metric | Control (A) | Variant (B) | Improvement |
|----------|----------|----------|----------|
| Conversion Rate | 12.58% | 16.37% | +3.80% |
| Revenue | $56,398.22 | $73,425.90 | +$17,027.68 |
| Statistical Significance | Confirmed | Confirmed | p < 0.05 |
| 95% Confidence Interval | - | - | +2.43% to +5.17% |

### Segment Insights

- **Top Performing Country:** United States (+4.77% conversion uplift)
- **Top Performing Device:** Tablet (+13% conversion uplift)
- **Best Acquisition Channel:** Paid (1,385 conversions)

### Behavioral Metrics

- Average Session Duration: **4.24 minutes**
- CTA Click Rate: **43.45% (B)** vs **40.16% (A)**
- Pages per Session: **3.31**

---

## Methodology

### 1. Data Collection & Preparation

- Designed a relational database schema with foreign-key relationships.
- Imported and processed **10,200 user sessions** collected over a **90-day experiment period**.
- Built analytical tables to improve query performance and reporting efficiency.

### 2. Statistical Analysis

- Performed two-sample t-tests to compare conversion rates.
- Calculated confidence intervals and p-values.
- Conducted revenue-distribution analysis using chi-square testing.
- Validated statistical significance of conversion improvements.

### 3. Visualization & Reporting

Developed an interactive Power BI dashboard containing:

- Executive Summary
- A/B Testing Overview
- Behavioral Analysis
- Segment Analysis

---

## Business Recommendations

### Deploy Variant B
Variant B demonstrated a statistically significant increase in conversion rate and should be fully deployed.

### Optimize Mobile Experience
Although tablet users showed strong gains, mobile conversion performance declined in certain markets.

### Scale Paid Acquisition
Paid channels generated the highest conversion volume, indicating potential for additional investment.

---

## Skills Demonstrated

- SQL Database Design & Query Optimization
- A/B Testing & Hypothesis Testing
- Statistical Analysis
- Business Intelligence & Dashboard Development
- Power BI Visualization
- KPI Design & Performance Measurement
- Data-Driven Decision Making
- Stakeholder Reporting & Communication

---

## Project Outcome

The redesigned landing page increased conversion rates by **3.80 percentage points** and generated an estimated **$17,027.68 revenue uplift**, providing clear evidence to support deployment of Variant B.
