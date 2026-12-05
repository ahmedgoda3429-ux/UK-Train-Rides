# UK Railway Tickets

**Dashboard name:** US Railway Tickets Dashboard

An end-to-end Power BI project that cleans, models and analyzes train ticket sales (31,653 tickets, journeys from **January to April 2024**) to understand revenue, booking behavior, station and route performance, and the causes of delays and cancellations.

**Project repository:** [Google Drive folder](https://drive.google.com/drive/folders/163mcD8yuDn6DWd_zRd5gYznCgHXjfEsC?usp=drive_link)

---

## Project Idea

Each row in the source data is one train ticket sale. The data describes the ticket (type, class, price, railcard), the journey (stations, dates, times) and the outcome (journey status, reason for delay, refund request).

The team cleaned the raw CSV file in Power Query, built a star-schema data model, wrote DAX measures, and designed a four-page interactive dashboard that answers questions such as:

- How much revenue do we make, and from which ticket types and classes?
- How punctual is the service? How many journeys are on time, delayed or cancelled, and how much revenue is at risk?
- How long are the delays, and what causes them?
- Which stations are the busiest and which ones have the longest delays?
- How and when do customers book, and how do they pay?

---

## Team Members

| Name | Role |
|------|------|
| Ahmed Sayed Gouda | **Team Leader**, Business Information |
| John Osama Wadie | Data Cleaning |
| Mostafa Mahmoud Mounir | Business / Data Analysis |
| Ahmed Bashir Abdellatif Gomaa | Dashboard Design |

**Instructor:** Mohamed Kharboush

---

## Tools

- **Microsoft Power BI Desktop** (Power Query, data model, DAX, report)
- **Source data:** `railway.csv` with its data dictionary

---

## Work Plan

| Phase | What we did | Output |
|-------|------------|--------|
| 1. Understanding the data | Read the data dictionary, explored columns and values | Dataset overview |
| 2. Data cleaning | Fixed data types, merged duplicate labels, handled blanks, added helper columns | Cleaned `railway Tickets` query + cleaning documentation |
| 3. Data modeling | Split the clean table into a fact table and dimension tables and created relationships | Star-schema data model |
| 4. Business analysis and KPIs | Defined the questions and wrote the DAX measures | `Dax` measures table |
| 5. Dashboard design | Built four report pages with visuals and slicers | `US_Railway_Tickets_Dashboard.pbix` |
| 6. Review and delivery | Validated numbers, finalized documentation, submitted to the instructor | Final files |

---

## Roles & Responsibilities

| Team member | Role | Responsibilities |
|-------------|------|------------------|
| Ahmed Sayed Gouda | Team Leader, Business Information | Plans the work, divides tasks, follows up on deadlines, defines the business information needs, reviews the final delivery, communicates with the instructor |
| John Osama Wadie | Data Cleaning | Power Query cleaning, data types, merging duplicate labels, handling blanks, helper columns, cleaning documentation |
| Mostafa Mahmoud Mounir | Business / Data Analysis | Analyzes the data, defines the KPIs and measures, extracts the insights |
| Ahmed Bashir Abdellatif Gomaa | Dashboard Design | Builds the dashboard pages, visuals, slicers and formatting |

---

## Data Cleaning Summary

Full details are in the cleaning documentation files (see Project Files).

| Step | Action |
|------|--------|
| Import | Loaded the CSV and promoted the first row to headers (18 columns) |
| Data types | Dates as Date, times as Time, Price as Whole Number, the rest as Text; 0 errors |
| Capitalization | Applied Capitalize Each Word on `Reason for Delay` so `Signal failure` and `Signal Failure` merge |
| Duplicate labels | `Weather Conditions` became `Weather`, `Staff Shortage` became `Staffing` |
| Station names | `Edinburgh` became `Edinburgh Waverley` in `Arrival Destination` |
| Blank delay reasons | 27,481 blanks (on-time trains) replaced with `No Delay` |

**Helper columns added**

| Column | Purpose |
|--------|---------|
| `Delay Minutes` | Delay in minutes (0 to 180); null for the 1,880 cancelled trains |
| `Journey Duration(min)` | Trip length (15 to 270 minutes); adds 1,440 minutes for the 961 overnight journeys |
| `Journey Month` | Month name for monthly analysis |
| `Journey Month Number` | Sorts month names in calendar order |

**Checks with no change needed:** no duplicate Transaction IDs, no zero or negative prices, no journey before its purchase date, no extra spaces in text.

**Known issues**

- 18 journeys are marked `Delayed` but have 0 delay minutes. They were kept; `Delay Minutes` is the more precise field.
- The data source path is absolute. On another computer, update it from *Data source settings > Change Source*.

---

## Data Model

The model is a star schema with one fact table, five dimension tables and a separate table that holds the DAX measures.

| Table | Type |
|-------|------|
| `fact_tickets` | Fact |
| `dim_date` | Dimension |
| `dim_purchase` | Dimension (purchase type, payment method) |
| `dim_station` | Dimension |
| `dim_ticket` | Dimension (ticket class, ticket type) |
| `dim_delay_reason` | Dimension |
| `Dax` | Measures table |

---

## KPIs

Values below are taken from the dashboard KPI cards (all data, no slicer applied).

### Revenue and sales (Overview page)

| KPI | Value |
|-----|-------|
| Total Revenue | 741.92K |
| Total Tickets | 32K (31,653 tickets) |
| Prev Month Revenue | 554.14K |
| Revenue at Risk (Delayed & Cancelled) | 172.27K |

### Punctuality (Overview and Operations & Delays pages)

| KPI | Value |
|-----|-------|
| On-Time Rate % | 86.82% |
| Delay Rate % | 7.24% |
| Cancellation Rate % | 5.94% |
| Delayed Journeys | 2K |
| Cancelled Journeys | 2K (1,880 journeys) |
| Avg Delay Minutes | 42.21 |
| Refunded Revenue | 38.70K |

### Stations and routes (Stations & Routes page)

| KPI | Value |
|-----|-------|
| Total Routes | 64 |
| Arrival Tickets | 32K |
| Departure Revenue | 741.92K |

### Booking behavior (Booking & Pricing page)

| KPI | Value |
|-----|-------|
| Avg Advance Booking Days | 1.66 |
| First Class Revenue % | 20.14% |
| Online Tickets % | 58.51% |
| Same-Day Booking % | 44.52% |
| Peak Hour Share % | 45.83% |

Other measures used in the charts: Avg Ticket Price, Weekday Revenue, Avg Journey Duration (Min).

---

## Dashboard

The dashboard has four pages. Each page has a title, KPI cards, charts and a slicer.

### 1. Overview (Executive Overview)
- KPI cards: Total Revenue, Total Tickets, On-Time Rate %, Delay Rate %, Prev Month Revenue, Revenue at Risk
- Weekday Revenue (line chart)
- Journey Status: revenue and tickets (combo chart)
- Ticket Class (bar chart)
- Ticket Type: revenue (column chart)

### 2. Stations & Routes (Stations & Routes Performance)
- KPI cards: Total Tickets, Arrival Tickets, Departure Revenue, Total Routes
- Top 10 Stations (bar chart)
- Arrival Tickets vs. Avg Delay by Station (scatter chart)
- Station table: tickets, revenue, avg delay, avg journey duration

### 3. Operations & Delays
- KPI cards: Avg Delay Minutes, Cancellation Rate %, Cancelled Journeys, Delayed Journeys, Refunded Revenue
- Tickets by Journey Status (column chart)
- Delayed Journeys by Delay Reason (bar chart)
- Avg Delay Minutes by Departure Hour (line chart)

### 4. Booking & Pricing
- KPI cards: Avg Advance Booking Days, First Class Revenue %, Online Tickets %, Peak Hour Share %, Same-Day Booking %
- Total Tickets & Avg Ticket Price by Ticket Type (combo chart)
- Peak Hour Tickets by Departure Hour (column chart)
- Tickets by Payment Method (donut chart)
- Total Revenue by Purchase Type (bar chart)

---

## Project Files

| File | Description |
|------|-------------|
| `US_Railway_Tickets_Dashboard.pbix` | Final Power BI file (cleaning queries, data model, DAX measures and the 4-page dashboard) |
| `Final_Project.pbix` | Earlier version of the project (data model with a blank report page) |
| `Data_Cleaning_Documentation_Railway_Tickets.pdf` | Data cleaning documentation (English) |
| `توثيق_تنظيف_البيانات_Railway_Tickets.pdf` | Data cleaning documentation (Arabic) |
| `railway.csv` | Source data |

All files are available in the project's [Google Drive folder](https://drive.google.com/drive/folders/163mcD8yuDn6DWd_zRd5gYznCgHXjfEsC?usp=drive_link).

---

## How to Open the Project

1. Open `US_Railway_Tickets_Dashboard.pbix` in Power BI Desktop.
2. If you see a data source error, go to **Transform data > Data source settings > Change Source** and point it to your local copy of `railway.csv`.
3. Click **Refresh**.
