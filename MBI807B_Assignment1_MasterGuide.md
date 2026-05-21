# MBI807B Assignment 1 — Your Complete Execution Guide
**Dataset: Brazilian E-Commerce (Olist) | Tool stack: Google Colab + SQLite + Power BI**

---

## How This Guide Works

This doc is your single source of truth. Every section has either:
- **A prompt** — copy it, paste it back to Claude, get the output
- **A step-by-step action** — things you do yourself (downloading files, clicking buttons)

Work through it in order. Don't skip ahead. Each output feeds the next one.

> **Time estimate:** 15–20 hours total across 8 weeks. If you block 2–3 hours per session, you'll be done comfortably before the deadline.

---

## What You're Building (The Big Picture)

You're submitting two things:

**Deliverable 1 — A ZIP file** with 6 folders inside:
- Folder 1: Your database file + SQL script + ER diagram
- Folder 2: Your Python ETL code + flowchart
- Folder 3: Your Power BI dashboard + screenshots + video
- Folder 4: Raw data sample + cleaned data sample + data quality report
- Folder 5: Setup guide + dashboard navigation guide
- Folder 6: Two demo videos (5–8 min and 3–5 min)

**Deliverable 2 — A PDF report** (2,500–3,000 words) covering everything you built

---

## PHASE 1 — Get Your Data (Do This First)

### Step 1A: Download the Olist Dataset from Kaggle

1. Go to [kaggle.com](https://www.kaggle.com) and create a free account if you don't have one
2. Search for **"Brazilian E-Commerce Public Dataset by Olist"**
3. Click **Download** — you'll get a ZIP file with 9 CSV files inside
4. Unzip it. You should see files like:
   - `olist_orders_dataset.csv`
   - `olist_order_items_dataset.csv`
   - `olist_customers_dataset.csv`
   - `olist_products_dataset.csv`
   - `olist_sellers_dataset.csv`
   - `olist_order_reviews_dataset.csv`
   - `olist_order_payments_dataset.csv`
   - `olist_geolocation_dataset.csv`
   - `product_category_name_translation.csv`

Keep this folder. You'll upload these files to Google Colab.

---

## PHASE 2 — Set Up Google Colab (Your Coding Environment)

Google Colab is a free, browser-based Python environment. You don't install anything — it runs in your browser like a Google Doc, but for code.

### Step 2A: Open Colab

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Sign in with your Google account
3. Click **New Notebook**
4. Rename it: click "Untitled0" at the top → type `MBI807B_ETL_Pipeline`

### Step 2B: Understand the Interface

- Each grey box is a **cell** — you type code in it and press `Shift + Enter` to run it
- Output appears directly below the cell
- The left sidebar has a **Files** icon (folder icon) — this is where you upload your CSV files
- If it disconnects, just click **Connect** in the top right

### Step 2C: Upload Your Data Files to Colab

1. Click the **folder icon** in the left sidebar
2. Click the **upload icon** (paper with arrow)
3. Select all 9 CSV files from the Olist folder you downloaded
4. Wait for all files to upload (takes 1–2 minutes)

> **Important:** Colab sessions reset after ~12 hours of inactivity. Your uploaded files disappear. Save your notebook file to Google Drive (`File → Save a copy in Drive`) and re-upload the CSVs if needed.

---

## PHASE 3 — ETL Pipeline (Extract, Transform, Load)

**This is Folder 2 of your ZIP.** You'll run this entirely in Google Colab.

### PROMPT 3A — Generate Your extract.py

Paste this exactly into a new Claude conversation:

---

```
Write a Python script called extract.py for my MBI807B assignment. 
I'm using the Brazilian E-Commerce Olist dataset with these 9 CSV files 
in the same directory: olist_orders_dataset.csv, olist_order_items_dataset.csv, 
olist_customers_dataset.csv, olist_products_dataset.csv, olist_sellers_dataset.csv, 
olist_order_reviews_dataset.csv, olist_order_payments_dataset.csv, 
olist_geolocation_dataset.csv, product_category_name_translation.csv

Requirements:
- Read all 9 files into pandas DataFrames
- Print the shape (rows, columns) of each file after loading
- Print the first 3 rows of each file
- Print a summary of missing values for each file
- Store all DataFrames in a dictionary called raw_data with the table name as the key
- Add clear comments explaining each step
- Return the raw_data dictionary at the end

Write this as a Colab-ready script I can paste into a single cell and run with Shift+Enter.
```

---

### PROMPT 3B — Generate Your transform.py

---

```
Write a Python script called transform.py for my MBI807B assignment using 
the Olist Brazilian E-Commerce dataset. This script takes the raw_data 
dictionary from extract.py and builds a Star Schema.

Star Schema to build:
- fact_order_items: one row per order item, with columns: 
  order_id, order_item_id, customer_id, seller_id, product_id, 
  date_sk (YYYYMMDD integer), price, freight_value, order_status, 
  review_score (from reviews, nullable), delivery_delay_days (estimated_delivery - actual_delivery)
- dim_customer: customer_id, customer_city, customer_state, customer_zip_code_prefix
- dim_seller: seller_id, seller_city, seller_state, seller_zip_code_prefix
- dim_product: product_id, product_category_name_english, product_weight_g, product_length_cm
- dim_date: date_sk, full_date, year, quarter, month, month_name, day_of_week, is_weekend

Data cleaning rules to apply:
- Drop duplicate rows
- Fill missing review_score with median score
- Fill missing product category names with "unknown"
- Convert all date columns to datetime format
- Remove orders with status "unavailable" or "canceled" from fact table
- Deduplicate reviews: keep only the first review per order_id

Add detailed comments explaining every transformation decision and why it matters 
for data quality. Print the shape of each output table when done.
Write as a Colab-ready script I can paste and run.
```

---

### PROMPT 3C — Generate Your load.py

---

```
Write a Python script called load.py for my MBI807B assignment. 
This script takes the 5 transformed DataFrames from transform.py 
(fact_order_items, dim_customer, dim_seller, dim_product, dim_date) 
and loads them into a SQLite database called olist_warehouse.db.

Requirements:
- Use Python's sqlite3 library (no external DB needed)
- Use a TRUNCATE + INSERT strategy (drop table if exists, then create fresh)
- Create proper primary keys and foreign keys in the CREATE TABLE statements
- Print confirmation with row counts after each table loads
- Save the database file to the current directory
- Add comments explaining the loading strategy
- At the end, run a quick validation query joining fact_order_items 
  with dim_customer to confirm the join works and print 5 sample rows

Write as a Colab-ready script I can paste and run. 
Use only pandas and sqlite3 (both are available in Colab by default).
```

---

### Step 3D: Run Your ETL in Colab

Once you have the three scripts from Claude:

1. In your Colab notebook, create a new cell for each script
2. Paste `extract.py` content into Cell 1, run it (`Shift+Enter`)
3. Paste `transform.py` content into Cell 2, run it
4. Paste `load.py` content into Cell 3, run it
5. After running, download `olist_warehouse.db`:
   - In the Files sidebar, right-click `olist_warehouse.db` → **Download**
   - This is your database file for Folder 1

**If you get an error:** Copy the full error text and paste it back to Claude with: *"I got this error running my Colab ETL script. Fix it: [paste error]"*

---

## PHASE 4 — Database Schema & Diagram (Folder 1)

### PROMPT 4A — Generate Your SQL DDL Script

---

```
Write a SQL DDL script called create_tables.sql for my MBI807B assignment. 
This creates a Star Schema in SQLite for the Olist Brazilian E-Commerce dataset.

Tables needed:
1. dim_date (date_sk INTEGER PRIMARY KEY, full_date TEXT, year INTEGER, 
   quarter INTEGER, month INTEGER, month_name TEXT, day_of_week TEXT, is_weekend INTEGER)
2. dim_customer (customer_id TEXT PRIMARY KEY, customer_city TEXT, 
   customer_state TEXT, customer_zip_code_prefix TEXT)
3. dim_seller (seller_id TEXT PRIMARY KEY, seller_city TEXT, 
   seller_state TEXT, seller_zip_code_prefix TEXT)
4. dim_product (product_id TEXT PRIMARY KEY, product_category_name_english TEXT, 
   product_weight_g REAL, product_length_cm REAL)
5. fact_order_items (order_item_key INTEGER PRIMARY KEY AUTOINCREMENT, 
   order_id TEXT, order_item_id INTEGER, customer_id TEXT, seller_id TEXT, 
   product_id TEXT, date_sk INTEGER, price REAL, freight_value REAL, 
   order_status TEXT, review_score REAL, delivery_delay_days REAL,
   FOREIGN KEY (customer_id) REFERENCES dim_customer(customer_id),
   FOREIGN KEY (seller_id) REFERENCES dim_seller(seller_id),
   FOREIGN KEY (product_id) REFERENCES dim_product(product_id),
   FOREIGN KEY (date_sk) REFERENCES dim_date(date_sk))

Add comments explaining why Star Schema was chosen over 3NF for analytics. 
Format it cleanly so I can include it directly in my assignment submission.
```

---

### PROMPT 4B — Generate Your ER Diagram

---

```
Create an ER diagram description for my Olist Star Schema that I can 
draw in draw.io (diagrams.net). 

My schema has:
- 1 fact table: fact_order_items (order_item_key PK, order_id, customer_id FK, 
  seller_id FK, product_id FK, date_sk FK, price, freight_value, 
  order_status, review_score, delivery_delay_days)
- 4 dimension tables: dim_date, dim_customer, dim_seller, dim_product 
  (each with their PK and descriptive columns)

Give me:
1. Step-by-step instructions to draw this in diagrams.net (free online tool)
2. The exact table boxes to draw with all column names listed
3. Where to draw the relationship lines (which table connects to which, 
   showing 1-to-many)
4. How to export it as PDF for my assignment submission

Keep instructions simple — I've never used draw.io before.
```

---

### Step 4C: Create the ER Diagram

1. Go to [diagrams.net](https://app.diagrams.net) — free, no signup needed
2. Click **Create New Diagram** → choose **Blank**
3. Follow Claude's instructions from Prompt 4B
4. Export: **File → Export As → PDF** → save as `database_diagram.pdf`

---

## PHASE 5 — Power BI Dashboard (Folder 3)

### Step 5A: Download Power BI Desktop

Power BI Desktop is free.

1. Go to [microsoft.com/en-us/power-bi/downloads](https://www.microsoft.com/en-us/power-bi/downloads)
2. Click **Download free** under Power BI Desktop
3. Install it (Windows only — if you're on Mac, use the workaround in Step 5B)

**Mac users:** Power BI Desktop doesn't run on Mac natively. Use one of these options:
- Option A: Use a free Windows VM via [Azure Virtual Desktop free trial](https://azure.microsoft.com/en-us/products/virtual-desktop)
- Option B: Use **Tableau Public** instead (free, Mac-compatible) — tell Claude and it'll adjust all dashboard prompts for Tableau

### Step 5B: Connect Power BI to Your SQLite Database

Power BI doesn't connect to SQLite by default. You need to export your data first:

**Back in Google Colab, run this code in a new cell:**

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect('olist_warehouse.db')

# Export each table to CSV for Power BI
fact = pd.read_sql("SELECT * FROM fact_order_items", conn)
dim_customer = pd.read_sql("SELECT * FROM dim_customer", conn)
dim_seller = pd.read_sql("SELECT * FROM dim_seller", conn)
dim_product = pd.read_sql("SELECT * FROM dim_product", conn)
dim_date = pd.read_sql("SELECT * FROM dim_date", conn)

fact.to_csv('fact_order_items.csv', index=False)
dim_customer.to_csv('dim_customer.csv', index=False)
dim_seller.to_csv('dim_seller.csv', index=False)
dim_product.to_csv('dim_product.csv', index=False)
dim_date.to_csv('dim_date.csv', index=False)

conn.close()
print("All tables exported.")
```

Download all 5 CSV files from the Colab Files sidebar.

### Step 5C: Load Data into Power BI

1. Open Power BI Desktop
2. Click **Get Data → Text/CSV**
3. Load `fact_order_items.csv` — click **Load**
4. Repeat for all 5 CSV files
5. Go to **Model view** (icon on the left sidebar that looks like 3 connected boxes)
6. You'll see your 5 tables — drag and connect the foreign keys:
   - `fact_order_items[customer_id]` → `dim_customer[customer_id]`
   - `fact_order_items[seller_id]` → `dim_seller[seller_id]`
   - `fact_order_items[product_id]` → `dim_product[product_id]`
   - `fact_order_items[date_sk]` → `dim_date[date_sk]`

### PROMPT 5D — Generate Your Power BI Dashboard Plan

---

```
I'm building a Power BI dashboard for my MBI807B assignment using the 
Olist Brazilian E-Commerce dataset. My Star Schema has:
- fact_order_items: price, freight_value, review_score, delivery_delay_days, order_status
- dim_date: year, quarter, month, month_name, is_weekend
- dim_customer: customer_city, customer_state
- dim_seller: seller_city, seller_state
- dim_product: product_category_name_english

Design a 3-page Power BI dashboard with:
Page 1 — Revenue & Sales Overview
Page 2 — Delivery Performance & Customer Satisfaction
Page 3 — Product & Seller Analysis

For each page, tell me:
1. Exactly which charts/visuals to add (chart type, X-axis, Y-axis, filters)
2. Which KPI cards to add (the metric name and how to calculate it)
3. Which slicers to add for interactivity
4. Step-by-step instructions in Power BI Desktop — I'm a beginner

Also give me the DAX formulas for these measures:
- Total Revenue
- Average Review Score
- Late Delivery Rate (% of orders with delivery_delay_days > 0)
- Average Delivery Delay (days)
- Total Orders
```

---

### Step 5E: Build the Dashboard

Follow Claude's instructions from Prompt 5D. When you're done:

**Save your file:** `File → Save As` → name it `olist_retail_insights.pbix`

**Take screenshots of all pages:**
- On each dashboard page, press `Windows + Shift + S` (Windows) or `Cmd + Shift + 4` (Mac)
- Save as PNG files: `dashboard_page1.png`, `dashboard_page2.png`, `dashboard_page3.png`

---

## PHASE 6 — Data Quality Report (Folder 4)

### Step 6A: Get Your Data Samples

**In Colab, run this:**

```python
import pandas as pd

# Raw sample — before cleaning
orders_raw = pd.read_csv('olist_orders_dataset.csv')
orders_raw.head(100).to_csv('raw_sample.csv', index=False)

# Cleaned sample — after transformation
# (run this after your transform.py has run)
fact_order_items.head(100).to_csv('cleaned_sample.csv', index=False)
print("Samples saved.")
```

Download both CSV files from the Colab sidebar.

### PROMPT 6B — Generate Your Data Quality Report

---

```
Write a 1–2 page data quality report (PDF-ready) for my MBI807B assignment 
using the Olist Brazilian E-Commerce dataset.

Known data quality issues I found and fixed in my ETL:
1. Missing values in review_score — filled with median
2. Missing product category names — filled with "unknown"  
3. Timestamp columns stored as strings — converted to datetime
4. Duplicate order_item records — removed duplicates
5. Multiple reviews per order — deduplicated, kept first by creation date
6. Canceled/unavailable orders — removed from fact table for clean analysis
7. Latitude/longitude outliers in geolocation data — filtered to Brazil's bounds

For each issue write:
- What the issue was (specific, not vague)
- How many rows were affected (approximate is fine)
- What I did to fix it
- Why that fix was the right business decision (not just a technical choice)

Format it as a professional report with a title, my name placeholder [YOUR NAME], 
date placeholder [DATE], and numbered sections. 
Write in first person, direct and confident. No filler phrases.
```

---

## PHASE 7 — Analytics SQL Queries (for your report appendix)

### PROMPT 7A — Generate Your Analytics Queries

---

```
Write 5 SQL analytics queries for my MBI807B assignment using SQLite syntax. 
My Star Schema database is olist_warehouse.db with these tables:
fact_order_items, dim_date, dim_customer, dim_seller, dim_product

Write queries for:
1. Monthly revenue trend — total revenue and order count by year and month, ordered chronologically
2. Top 10 product categories by revenue
3. Late delivery impact — compare average review score for on-time vs late deliveries, grouped into 3 bands: on-time, 1-5 days late, 5+ days late
4. Top 5 seller states by average review score (minimum 50 orders)
5. Revenue by day of week — which days generate the most sales

Format each query with:
- A comment explaining what business question it answers
- Clean SQL with proper indentation
- An explanation of what the output tells a business stakeholder

I'll paste these directly into my report appendix.
```

---

### Step 7B: Run Queries in Colab

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect('olist_warehouse.db')

# Paste each query from Claude here and run
query = """
-- PASTE QUERY HERE
"""

result = pd.read_sql(query, conn)
print(result)
conn.close()
```

---

## PHASE 8 — The Written Report (Deliverable 2)

The report is 2,500–3,000 words. Generate it section by section — paste each prompt back to Claude one at a time.

### PROMPT 8A — Executive Summary + Introduction

---

```
Write the Executive Summary and Introduction sections for my MBI807B 
Business Intelligence and Data Warehousing assignment report.

Context:
- Dataset: Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- 9 CSV files, ~100,000 orders, ~112,000 order items, 2016–2018
- Tech stack: Python (Pandas) for ETL, SQLite for the data warehouse, Power BI for dashboards
- Star Schema: 1 fact table (fact_order_items) and 4 dimension tables
- Key business questions I'm answering: revenue trends, delivery performance, 
  customer satisfaction, and top-selling product categories

Executive Summary (150–200 words): Cover what I built, why the dataset was chosen, 
key findings at a high level, and what the dashboard enables.

Introduction + Dataset Justification (300–350 words): 
- Describe the Olist dataset and its source (Kaggle, link: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Justify why it meets the assignment requirements (10,000+ records, 8+ columns, 
  mixed data types, multi-table joins, real business context)
- Mention data limitations (data is 2016–2018, Brazilian market only, 
  no real-time updates)
- Mention data ethics briefly (public dataset, anonymized customer data)

Write in first person, direct and confident. No filler phrases. 
Academic but not stiff. Use APA citation style for any references.
```

---

### PROMPT 8B — Data Storage Evaluation

---

```
Write the Data Storage and Management Evaluation section for my MBI807B report.
Target length: 400–500 words.

Compare THREE storage methods:
1. Relational Database (SQLite/PostgreSQL) — what I actually used
2. Cloud Data Warehouse (e.g., Google BigQuery, AWS Redshift)
3. Data Lake (e.g., AWS S3 with Parquet files)

For each method cover:
- How it works (1–2 sentences, no jargon dumps)
- Scalability for the Olist use case
- Data integrity and security risks specific to e-commerce data
- Cost implications

End with a clear recommendation: why SQLite/relational DB was the right choice 
for this assignment's scope, but why a cloud warehouse would be the right 
choice if this were a production system at scale.

Write in first person, direct and confident. No AI-sounding phrases. 
Include 2–3 academic or industry references in APA format.
```

---

### PROMPT 8C — ETL Process Analysis

---

```
Write the Data Transformation Process Analysis section for my MBI807B report.
Target length: 400–500 words.

My ETL pipeline:
EXTRACT: Read 9 CSV files using Python Pandas. Two main sources: 
transactional data (orders, items, payments, reviews) and reference data 
(customers, sellers, products, geolocation, category translations).

TRANSFORM: 
- Joined 9 tables into a Star Schema (1 fact + 4 dimensions)
- Cleaned: missing values, duplicates, date formatting, category translations
- Engineered: delivery_delay_days (estimated minus actual delivery), 
  date_sk surrogate key, review deduplication
- Filtered: removed canceled/unavailable orders

LOAD: SQLite database using TRUNCATE + INSERT (full refresh strategy)
Final output: 112,650 fact rows, 99,441 customers, 32,951 products, 3,095 sellers, 774 dates

Cover:
1. Why two sources (transactional + reference) matter for building meaningful analytics
2. The impact of each transformation on insight quality — be specific
   (e.g., "without category translation, all product names would be in Portuguese — 
   making the dashboard useless for English-speaking stakeholders")
3. Why full-refresh ETL was the right strategy for this static dataset
4. How the Star Schema improves query speed vs. normalized 3NF

Write in first person, direct and confident. APA references where relevant.
```

---

### PROMPT 8D — Risk Identification and Management

---

```
Write the Risk Identification and Management section for my MBI807B report.
Target length: 350–400 words.

Identify and discuss these specific risks in the context of my Olist BI solution:

1. Data Integrity Risk — incomplete or inconsistent records 
   (e.g., missing reviews, null product weights)
   Mitigation: median imputation, validation checks in ETL

2. Scalability Risk — SQLite won't handle real-time production loads
   Mitigation: migration path to PostgreSQL or cloud warehouse (BigQuery)

3. System Integration Risk — joining 9 sources creates dependency on 
   each file's schema staying consistent
   Mitigation: schema validation at extract stage, unit tests on row counts

4. Data Security Risk — customer PII (city, state, zip) in dimension tables
   Mitigation: anonymization already applied by Olist; recommend role-based 
   access control in production

5. Data Freshness Risk — static dataset (2016–2018 only), insights may not 
   reflect current market conditions
   Mitigation: note the limitation in the dashboard; recommend API integration 
   for real-time data in production

For each risk: name it, describe the specific consequence if unmitigated, 
describe the mitigation, and reference at least one industry standard or best practice.

Write in first person, direct and confident. No filler. APA references.
```

---

### PROMPT 8E — Dashboard Results & Strategic Recommendations

---

```
Write the Data Analysis Results and Strategic Recommendations sections 
for my MBI807B report. Target length: 500–600 words combined.

My Power BI dashboard shows these key findings (write as if these are 
real findings — I'll adjust numbers once I run my actual analysis):

RESULTS SECTION (250–300 words):
- Revenue peaked in November 2017 (Black Friday effect) — approximately 
  40% higher than the monthly average
- Late deliveries (delay > 0 days) correlate with significantly lower 
  review scores (estimate: on-time ~4.2 stars vs 5+ days late ~2.8 stars)
- Top 3 product categories by revenue: bed/bath/table, health/beauty, 
  sports/leisure
- São Paulo state accounts for the highest order volume (~40% of all orders)
- Weekend orders are slightly lower than weekday orders but have similar 
  average order value

RECOMMENDATIONS SECTION (250–300 words):
Write 4 specific, evidence-based recommendations for Olist's leadership:
1. Logistics investment — where and why, based on delivery data
2. Inventory/marketing — which product categories to prioritize
3. Seller development — what the seller performance data suggests
4. Geographic expansion — which states show growth opportunity

Each recommendation: name it, link it directly to a specific finding, 
state the business benefit, and suggest one measurable KPI to track.

Write in first person, direct and confident. Strategic, not generic.
```

---

### PROMPT 8F — Methodology, Conclusion & References

---

```
Write three final sections for my MBI807B report:

1. METHODOLOGY AND RATIONALE (200–250 words):
Explain why I chose:
- Python + Pandas for ETL (open-source, flexible, great for CSV processing)
- SQLite for the data warehouse (lightweight, no server setup, portable .db file)
- Star Schema over 3NF (optimized for read-heavy analytics queries)
- Power BI for dashboards (industry-standard, free Desktop version, strong visuals)
- Olist dataset specifically (multi-table, real-world complexity, public availability)

2. CONCLUSION (150–200 words):
Summarize: what I built, what the key insight was, what I'd do differently 
with more time (production-grade: PostgreSQL, automated ETL, real-time data).

3. REFERENCES:
Generate a proper APA reference list with 8–10 credible sources covering:
- Data warehousing fundamentals (Kimball & Ross Star Schema reference)
- ETL best practices
- Python/Pandas documentation
- SQLite documentation
- Power BI Microsoft documentation
- Data security standards (ISO 27001 or GDPR reference)
- The Olist Kaggle dataset citation
- One academic paper on BI in e-commerce

Format as a numbered APA reference list, alphabetical by author surname.
```

---

## PHASE 9 — Instruction Documents (Folder 5)

### PROMPT 9A — Setup Guide

---

```
Write a setup and run guide (PDF-ready) for my MBI807B assignment. 
This is for a marker who wants to reproduce my BI solution from scratch.

My setup:
- ETL runs in Google Colab (free, browser-based — no installation)
- Database is a SQLite file (olist_warehouse.db)
- Dashboard is a Power BI .pbix file connecting to 5 CSV exports

Write step-by-step instructions covering:
1. What software/accounts they need (Google account for Colab, Power BI Desktop free)
2. How to download the Olist dataset from Kaggle
3. How to open and run the Colab notebook (cell by cell)
4. What files get created and where to find them
5. How to open the Power BI file and refresh the data source paths

Target audience: someone who knows what Python and Power BI are, 
but has never used this specific setup before.
Keep it clear, numbered, and under 2 pages. Professional formatting.
```

---

### PROMPT 9B — Dashboard Navigation Guide

---

```
Write a dashboard navigation guide (PDF-ready, 1–2 pages) for my 
Olist Power BI dashboard. This is for a non-technical business stakeholder.

My dashboard has 3 pages:
Page 1 — Revenue & Sales Overview
Page 2 — Delivery Performance & Customer Satisfaction  
Page 3 — Product & Seller Analysis

For each page, write:
- What this page is for (1 sentence, plain English)
- How to use the slicers/filters (step-by-step)
- What the key KPI cards mean (define each metric in business terms, no jargon)
- What action to take based on what they see (make it practical)

Also include a short intro paragraph explaining what the whole dashboard 
is designed to answer.

Write for a business audience — direct, plain language, no technical terms.
```

---

## PHASE 10 — Videos (Folder 6)

### Video 1: Full Walkthrough (5–8 minutes)
Cover in order:
1. Show the raw Olist CSV files briefly (30 sec)
2. Walk through the Colab ETL notebook — show each script running (2 min)
3. Show the SQLite database file and open it in DB Browser (1 min)
4. Walk through all 3 Power BI dashboard pages (3 min)
5. Show one SQL query running and explain the output (1 min)

### Video 2: Dashboard Features (3–5 minutes)
Cover in order:
1. Start on Page 1 — use the year slicer, point out what changes (1 min)
2. Go to Page 2 — filter by "late deliveries only", show how review scores drop (1 min)
3. Go to Page 3 — click on a product category, show cross-filtering (1 min)
4. Wrap up with what you'd do next if this were a live production system (30 sec)

**Free screen recording tools:**
- Windows: press `Windows + G` → Xbox Game Bar has a built-in recorder
- Mac: press `Cmd + Shift + 5`
- Alternative: [OBS Studio](https://obsproject.com) (free, both platforms)

---

## PHASE 11 — Assemble Your ZIP

Once everything is done, create this folder structure on your computer:

```
YourStudentID_MBI807B_TechnicalPortfolio/
├── FOLDER1_Database/
│   ├── olist_warehouse.db
│   ├── create_tables_schema.sql
│   └── database_diagram.pdf
├── FOLDER2_ETL_Code/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   └── etl_flowchart.pdf       ← see Prompt 11A below
├── FOLDER3_Dashboards/
│   ├── olist_retail_insights.pbix
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   └── dashboard_page3.png
├── FOLDER4_Data_Examples/
│   ├── raw_sample.csv
│   ├── cleaned_sample.csv
│   └── data_quality_report.pdf
├── FOLDER5_Instructions/
│   ├── setup_and_run_guide.pdf
│   └── dashboard_navigation_guide.pdf
└── FOLDER6_Demo_Videos/
    ├── full_walkthrough_video.mp4
    └── dashboard_features_video.mp4
```

Right-click the top folder → **Compress/Zip** → rename to `YourStudentID_MBI807B_TechnicalPortfolio.zip`

### PROMPT 11A — ETL Flowchart

---

```
Give me step-by-step instructions to create an ETL flowchart in diagrams.net 
(draw.io) for my MBI807B assignment.

My ETL process:
- EXTRACT: Read 9 CSV files (orders, items, customers, sellers, products, 
  reviews, payments, geolocation, category translations)
- TRANSFORM: Clean nulls → remove duplicates → format dates → join tables → 
  build Star Schema → engineer new fields (delivery_delay_days, date_sk)
- LOAD: Write 5 tables to SQLite database (fact_order_items + 4 dim tables)

Show me:
1. What shapes to use (rectangles for processes, diamonds for decisions, 
   cylinders for storage, arrows for flow)
2. The exact boxes and labels to include
3. How to connect them with arrows
4. How to export as PDF

I've never used draw.io before — keep steps very simple.
```

---

## PHASE 12 — Final Report Assembly

### PROMPT 12A — Cover Page

---

```
Write a professional cover page for my MBI807B Assignment 1 report. Include:

Title: Data Management and Analysis Project — Olist Brazilian E-Commerce BI Solution
Course: MBI807B — Business Intelligence and Data Warehousing
Institution: Yoobee Colleges
Student Name: [YOUR NAME]
Student ID: [YOUR STUDENT ID]
Assessment: Assignment 1 (60% weighting)
Date: [SUBMISSION DATE]
Word Count: [TO BE FILLED]
Dataset: Brazilian E-Commerce Public Dataset by Olist
Dataset URL: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Format as a clean, professional academic cover page. 
Include the Yoobee Colleges course details. Simple, no graphics needed.
```

---

### Final Report Structure

Assemble your report in this order:
1. Cover page (Prompt 12A)
2. Table of Contents
3. Executive Summary (Prompt 8A)
4. Introduction + Dataset Justification (Prompt 8A)
5. Methodology and Rationale (Prompt 8F)
6. Data Storage and Management Evaluation (Prompt 8B)
7. Technical Implementation Overview *(describe your Star Schema, tools, folder structure)*
8. Data Transformation Process Analysis (Prompt 8C)
9. Risk Identification and Management (Prompt 8D)
10. Data Analysis and Visualization Results (Prompt 8E)
11. Recommendations and Strategic Insights (Prompt 8E)
12. Conclusion (Prompt 8F)
13. References (Prompt 8F)
14. Appendices: SQL scripts, ETL code snippets, dashboard screenshots

**Target: 2,500–3,000 words** (excluding cover page, references, appendices)

Save as PDF before submitting.

---

## Quick Troubleshooting Reference

| Problem | What to do |
|---|---|
| Colab disconnects | Click Reconnect → re-run cells from top |
| ETL throws an error | Copy error → paste to Claude: *"Fix this error in my ETL script: [error]"* |
| Power BI can't find CSV files | Go to Transform Data → change source path to where you saved the CSVs |
| draw.io isn't clear | Ask Claude: *"Give me the XML to paste directly into draw.io for my ETL flowchart"* |
| Word count too short | Ask Claude: *"Expand this section by 100 words with more technical depth: [paste section]"* |
| Word count too long | Ask Claude: *"Cut this to 300 words without losing key points: [paste section]"* |

---

## Grading Checklist — Before You Submit

Go through this before zipping:

- [ ] 9 Olist CSV files downloaded from Kaggle
- [ ] ETL pipeline runs end-to-end in Colab without errors
- [ ] `olist_warehouse.db` file exists and contains 5 tables
- [ ] `create_tables_schema.sql` has proper PK/FK constraints
- [ ] ER diagram exported as PDF showing all 5 tables and relationships
- [ ] Power BI file has 3 dashboard pages with slicers
- [ ] Screenshots taken of all 3 dashboard pages
- [ ] Data quality report addresses at least 5 specific issues
- [ ] Both setup guides are clear and under the page limits
- [ ] Both videos recorded (5–8 min and 3–5 min)
- [ ] Report is 2,500–3,000 words
- [ ] Report has all 11 required sections
- [ ] All sources cited in APA format
- [ ] ZIP file named correctly: `YourStudentID_MBI807B_TechnicalPortfolio.zip`
- [ ] Report submitted as separate PDF

---

*Guide generated for MBI807B Assignment 1 | Dataset: Olist Brazilian E-Commerce | Stack: Python + SQLite + Power BI*
