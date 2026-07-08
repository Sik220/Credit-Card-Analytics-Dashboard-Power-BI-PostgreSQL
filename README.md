# 💳 Credit Card Customer & Revenue Dashboard (Power BI)

An interactive Power BI dashboard analyzing credit card **customer demographics** and **revenue performance** across quarters, card categories, and spending behavior. Built to help identify high-value customer segments and revenue drivers for strategic decision-making.

![Platform](https://img.shields.io/badge/Platform-Power%20BI-yellow)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📊 Overview

This dashboard is built on a two-table data model (`cc_detail` and `cust_detail`) and is split across two report pages:

1. **Credit Card Customer Report** — customer demographics and how revenue breaks down across them
2. **Credit Card Revenue Report** — transaction, spend, and card-category performance over time

**Total Portfolio Snapshot:**

| Metric | Value |
|---|---|
| Total Revenue | 55M |
| Total Interest Earned | 8M |
| Total Income (customers) | 576M |
| Customer Satisfaction Score (CSS) | 3.19 |
| Total Transaction Amount | 44.5M |
| Total Transaction Count | 656K |

---

## 🖼️ Dashboard Pages

### 1. Customer Report
Segments revenue and interest by customer attributes: job, gender, age group, income level, state, dependents, education, and marital status.

**Key insights:**
- **Gender split:** Male customers generate ~30M in revenue vs. ~25M for female customers
- **Top job segment:** White-collar and businessman segments are the largest revenue contributors (~17.4M and ~10.1M respectively)
- **Age group:** 40–50 age band is the strongest revenue segment (~25M combined)
- **Top states by revenue:** TX, NY, and CA lead
- **Income level:** High-income customers contribute disproportionately more revenue (~22M) vs. medium and low-income tiers
- Filters available: Quarter (Q1–Q4), Card Category (Silver/Blue/Gold/Platinum), week_start_date, transaction channel (Swipe/Online/Chip)

### 2. Revenue Report
Breaks down revenue and transactions by card category, quarter, expenditure type, education, job, and channel used.

**Key insights:**
- **Card category:** Blue cards dominate with 46.1M in revenue (84% of total); Gold, Platinum, and Silver make up the remainder
- **Quarterly trend:** Revenue and transaction count both peak in Q3 (14.2M revenue, 166.6K transactions) before dipping in Q4
- **Channel usage:** Swipe is the primary transaction channel (35M), followed by Chip (17M) and Online (3M)
- **Top expenditure categories:** Bills (14M) and Entertainment (10M) are the largest spend categories
- Same cross-filter set as the customer page for consistent slicing across both pages

---

## 🧱 Data Model

| Table | Description | Key Fields |
|---|---|---|
| `cc_detail` | Card-level transaction & revenue facts | `card_category`, `Revenue`, `interest_earned`, `total_trans_amt`, `total_trans_ct`, `exp_type`, `use_chip`, `qtr`, `week_start_date` |
| `cust_detail` | Customer demographic dimensions | `customer_job`, `gender`, `education_level`, `marital_status`, `state_cd`, `dependent_count`, `AgeGroup`, `IncomeGroup`, `income`, `cust_satisfaction_score` |

Source data was connected from a PostgreSQL schema (`public.cc_detail`, `public.cust_detail`).

---

## 🎛️ Interactivity

Both pages share consistent slicers/filters so users can cross-filter the whole report:
- **Quarter:** Q1 / Q2 / Q3 / Q4
- **Card Category:** Silver / Blue / Gold / Platinum
- **Week Start Date** (with Day/Month/Year date hierarchy)
- **Gender:** M / F
- **Income Group:** Low / Medium / High
- **Transaction Channel:** Swipe / Online / Chip

Visuals used: KPI cards, line & combo charts, bar charts, tree maps, and a matrix/table.

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `credit_dashboard.pbix` | Power BI source file (open in Power BI Desktop) |
| `cc_customer.png` | Screenshot — Customer Report page |
| `cc_revenue.png` | Screenshot — Revenue Report page |
| `README.md` | This file |

---

## 🚀 How to Use

1. Download `credit_dashboard.pbix`
2. Open in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the slicers to filter by quarter, card category, or customer segment
4. Refresh the data connection if pointing to a live source (update credentials as needed)

---

## 🔍 Key Takeaways

- Blue card holders are the core of the portfolio (both in volume and revenue) — retention strategies should prioritize this segment
- Q3 is the seasonal peak; Q4 sees a pullback in both spend and transaction volume worth investigating
- High-income, white-collar/businessman customers in the 40–50 age range represent the highest-value segment
- Swipe remains the dominant transaction channel, suggesting continued investment in in-person POS experience alongside digital channels

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, report design
- **PostgreSQL** — source data storage

---

*Feel free to fork this project or reach out with questions/suggestions.*
