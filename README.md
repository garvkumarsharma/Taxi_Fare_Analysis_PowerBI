<div align="center">

<img src="./assets/logo.png" alt="Taxi Fair Analysis Logo" width="220"/>

# 🚕 Taxi Fair Analysis — Power BI Dashboard

### Turning 150K+ ride bookings into decisions you can act on.

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#)
[![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#)
[![Data Analysis](https://img.shields.io/badge/Data%20Analysis-4CAF50?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

**[▶ View Live Dashboard](#-live-dashboard)** • **[📊 See Screenshots](#-dashboard-preview)** • **[📁 Get the Data](#-project-structure)**

</div>

---

## 📌 Overview

**Taxi Fair Analysis** is an end-to-end Power BI dashboard built on a year's worth of ride-hailing data (**~150,000 bookings**, Delhi NCR, 2024) — modeled after the operational analytics you'd find at a company like Uber or Ola. It turns raw trip-level logs into a decision-ready control center for **operations, revenue, and customer-experience teams**.

The dashboard answers one core question every ride-hailing business asks daily:

> **"Where is the business winning, where is it leaking money, and why?"**

---

## 🎯 The Problem

Ride-hailing platforms generate enormous volumes of granular data — every booking, cancellation, rating, and payment is logged — but that data is scattered and unusable in raw form:

- 📉 **No visibility into cancellations** — leadership couldn't tell if lost rides were a *driver* problem, a *customer* problem, or a *fleet availability* problem.
- 💰 **Revenue was a black box** — no clear read on which vehicle types, payment methods, or time-of-day slots actually drove income.
- ⭐ **Service quality was untracked** — ratings data existed but wasn't tied back to vehicle type or driver performance in any usable way.
- ⏱ **No single source of truth** — stakeholders needed to jump between spreadsheets instead of one interactive, filterable view.

## 🛠️ The Solution

I built a **multi-page, fully interactive Power BI report** that:

1. **Cleaned & modeled** ~150K raw booking records (handling nulls from cancelled/incomplete rides, standardizing IDs, and building a proper data model).
2. **Engineered custom DAX measures** — including calculated fields like `Revenue_Per_KM`, `Driver_Performance_Category`, `Distance_Category`, `Revenue_Tier`, `Customer_Retain_Rate`, and a composite `Service_Quality_Score` gauge — to convert raw columns into business-ready KPIs.
3. **Designed 6 purpose-built pages** (Overview, Vehicle Type, Revenue, Cancellation, Rating, Summary) so each stakeholder — ops, finance, or CX — has a home page tailored to their questions.
4. **Applied a custom branded theme** (`TaxiFareTheme.json`) for consistent, professional visual language across every page.
5. **Layered in slicers and cross-filtering** (date range, vehicle type, day part, payment category) so any user can self-serve and drill into their own segment without needing a new report built for them.

---

## ▶️ Live Dashboard

> 🔗 **[Click here to view the live Power BI Dashboard](https://app.powerbi.com/groups/me/dashboards/a7c239d5-ad56-4836-93c1-64b0c8ecf561?experience=power-bi)**
>
> 🔗 **[Click here to view the live Power BI Report](https://app.powerbi.com/groups/me/reports/ce1f3be8-c3ff-4f55-8257-3fdb02de6fac/8151a405d15c03916a99?experience=power-bi)**
>
> *(Note: these links require a Power BI account with access to view. If you don't have access, use the screenshots below or download the `.pbix` file to explore it in Power BI Desktop.)*

Or download and explore it yourself: [`TaxiFair_Report-PowerBI.pbix`](./TaxiFair_Report-PowerBI.pbix)

---

## 🖼️ Dashboard Preview

### 🏠 Homepage
![Homepage](./assets/homepage.png)

### 📊 Overview
![Overview](./assets/overview.png)

### 🚗 Vehicle Type
![Vehicle Type](./assets/vehicle_type.png)

### 💰 Revenue
![Revenue](./assets/revenue.png)

### ❌ Cancellation
![Cancellation](./assets/cancellation.png)

### ⭐ Rating
![Rating](./assets/rating.png)

### 🧩 Summary
![Summary](./assets/summary.png)

---

## 🧭 Dashboard Pages

<details>
<summary><strong>🏠 Homepage</strong> — Navigation hub with brand identity and page links</summary>
<br>
A clean landing page with a themed illustration and one-click navigation buttons to every report page — designed so a non-technical stakeholder can find what they need in one glance.
</details>

<details>
<summary><strong>📊 Overview</strong> — Bird's-eye view of the business</summary>
<br>

- Total Bookings: **148.77K**
- Total Booking Value: **₹52M**
- Booking status breakdown (Completed / Cancelled by Driver / Cancelled by Customer / No Driver Found / Incomplete)
- Monthly booking trend line to spot seasonality
</details>

<details>
<summary><strong>🚗 Vehicle Type</strong> — Performance by fleet category</summary>
<br>
Breaks down **Total Booking Value, Success Booking Value, Avg Distance Travelled,** and **Total Distance Travelled** across all 7 vehicle categories (Auto, Bike, eBike, Go Mini, Go Sedan, Premier Sedan, Uber XL).
</details>

<details>
<summary><strong>💰 Revenue</strong> — Where the money comes from</summary>
<br>

- Revenue by payment method (UPI dominates)
- Revenue-per-KM contribution by vehicle type
- Daily ride-distance trends
- Top customers by booking value
</details>

<details>
<summary><strong>❌ Cancellation</strong> — Diagnosing lost rides</summary>
<br>

- Cancellation rate KPI card
- Cancellations split by **customer reason** vs **driver reason**
- Helps distinguish demand-side churn from supply-side (driver) failures
</details>

<details>
<summary><strong>⭐ Rating</strong> — Service quality by vehicle</summary>
<br>
Customer vs Driver ratings by vehicle type, plus a performance-category breakdown (Excellent / Good / Average / Needs Improvement) to flag underperforming segments.
</details>

<details>
<summary><strong>🧩 Summary</strong> — Executive command center</summary>
<br>
The most advanced page — combines slicers (Vehicle Type, Day Part, Payment Category, Date) with advanced KPIs: **Customer Retain Rate, Revenue Per KM, Premium Peak Hour Index,** a **Service Quality Score** gauge, and revenue breakdowns by day part, distance category, and revenue tier.
</details>

---

## 💡 Business Insights

- 🟡 **Auto and Go Mini together drive over 44% of revenue-per-KM**, making them the backbone of the fleet's earnings, not the premium categories.
- 💳 **UPI is the dominant payment method by a wide margin**, generating roughly double the volume of Cash — a strong signal for where to focus payment-partner negotiations.
- ❌ **1 in 4 bookings (25%) end in cancellation**, split fairly evenly between customer- and driver-initiated — meaning fixes need to target *both* sides of the marketplace, not just driver supply.
- 🌙 **Evening is the highest-earning time slot**, followed closely by Morning — confirming commute-hour demand as the strongest revenue window, while Night is comparatively underutilized.
- ⭐ **eBike and Uber XL show the lowest ride volumes and rating totals**, flagging them as candidates for either reduced fleet investment or targeted service-quality intervention.
- 📈 **Premium and High revenue tiers account for the vast majority of booking value**, showing revenue is concentrated in a smaller number of higher-value trips rather than spread evenly.
- 🔁 **Customer retention sits at ~30%**, indicating a meaningful opportunity for loyalty or re-engagement campaigns.

---

## ❓ Business Questions Answered

- ✅ Which vehicle type generates the highest revenue and revenue-per-KM?
- ✅ Which payment method contributes the most to total booking value?
- ✅ What is the overall booking cancellation rate, and who is causing it — customers or drivers?
- ✅ What are the top reasons rides get cancelled by customers vs. by drivers?
- ✅ Which time of day (Day Part) generates the most bookings and revenue?
- ✅ How does customer satisfaction (ratings) vary by vehicle type?
- ✅ What percentage of drivers fall into "Excellent," "Good," "Average," or "Needs Improvement" performance bands?
- ✅ How is revenue distributed across trip distance categories (Short / Medium / Long / Extra Long)?
- ✅ What is the customer retention rate, and how many bookings come from repeat riders?
- ✅ Who are the top customers by total booking value?
- ✅ How do bookings trend month-over-month across the year?
- ✅ What share of revenue comes from "Premium" vs "Low" tier bookings?

---

## 🧰 Tech Stack & Tools

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report building, data modeling, visualization |
| **Power Query (M)** | Data cleaning and transformation |
| **DAX** | Custom calculated columns & measures |
| **Custom JSON Theme** | Consistent brand styling (`TaxiFareTheme.json`) |
| **Excel / CSV** | Source data (`rideBookings.csv`, ~150,000 rows) |

---

## 📁 Project Structure

```
Taxi-Fair-Analysis/
│
├── TaxiFair_Report-PowerBI.pbix     # Main Power BI report file
├── TaxiFair_Report-PowerBI.pdf      # Static export of all report pages
├── TaxiFareTheme.json               # Custom Power BI theme file
├── rideBookings.csv                 # Raw dataset (~150K rows)
├── assets/
│   ├── logo.png                     # Project logo
│   ├── homepage.png                 # Homepage dashboard screenshot
│   ├── overview.png                 # Overview page screenshot
│   ├── vehicle_type.png             # Vehicle Type page screenshot
│   ├── revenue.png                  # Revenue page screenshot
│   ├── cancellation.png             # Cancellation page screenshot
│   ├── rating.png                   # Rating page screenshot
│   └── summary.png                  # Summary page screenshot
└── README.md                        # You're here!
```

---

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Open `TaxiFair_Report-PowerBI.pbix` in **Power BI Desktop** (free download from Microsoft).
3. If prompted, point the data source to your local copy of `rideBookings.csv`.
4. Explore! Use the slicers on the **Summary** and **Overview** pages to filter by date, vehicle type, day part, or payment category.

---

## 📈 Dataset Snapshot

| Field | Description |
|---|---|
| `Booking ID`, `Customer ID` | Unique trip and rider identifiers |
| `Booking Status` | Completed / Cancelled by Driver / Cancelled by Customer / No Driver Found / Incomplete |
| `Vehicle Type` | Auto, Bike, eBike, Go Mini, Go Sedan, Premier Sedan, Uber XL |
| `Pickup / Drop Location` | Trip origin & destination |
| `Avg VTAT / CTAT` | Vehicle & customer turnaround times |
| `Booking Value`, `Ride Distance` | Fare and trip distance |
| `Driver Ratings`, `Customer Rating` | Post-trip satisfaction scores |
| `Payment Method` | UPI, Cash, Uber Wallet, Credit Card, Debit Card |

**Rows:** ~150,000 | **Time Period:** Jan – Dec 2024 | **Region:** Delhi NCR

---

## 🙋 About This Project

This project was built to demonstrate end-to-end **data analytics and BI development skills** — from raw data cleaning to DAX modeling to stakeholder-ready dashboard design — using a realistic, high-volume operational dataset.

If you're a recruiter or hiring manager reviewing this project, feel free to open the `.pbix` file to inspect the data model, measures, and page design directly, or reach out with any questions!

<div align="center">

### 📬 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/garv-kumar-sharma)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:garvdhiman2004@gmail.com)

</div>

</div>
