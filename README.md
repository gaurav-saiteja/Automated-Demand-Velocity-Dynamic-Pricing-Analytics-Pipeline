# 📊 Automated Demand Velocity & Dynamic Pricing Analytics Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

An end-to-end data engineering and analytics pipeline designed to ingest, clean, and model time-series ticketing data. This project identifies optimal purchase windows and applies dynamic pricing algorithms to maximize revenue yield on underutilized inventory.

*(Note: The dataset used in this repository is synthetically generated to replicate enterprise ticketing patterns while maintaining strict data privacy and confidentiality).*

## 🚀 Business Impact & Project Highlights

* **ETL Architecture:** Architected an end-to-end Python ETL pipeline to ingest, deduplicate, and load **320K+ time-series ticketing and seat-inventory records** into a cloud PostgreSQL (Supabase) database with automated schema validation.
* **Demand Modeling:** Modeled booking velocity, lead-time demand curves, and price elasticity using Pandas, NumPy, and Seaborn, identifying **peak purchase windows** and underutilized capacity across **14 regional markets**.
* **Yield Optimization:** Formulated dynamic tier-pricing rules based on historical sell-through distributions, uncovering a **projected 13.8% revenue yield uplift** on off-peak inventory slots.

---

## 📈 Key Visualizations

### 1. Lead-Time Demand Curve & Booking Velocity
*Analyzes the volume of tickets sold relative to the event date, isolating the peak purchase window to inform pricing shifts.*

![Demand Curve](demand_curve.png)
*(Make sure to upload the `demand_curve.png` file to your GitHub repository so this image renders!)*

### 2. Sell-Through Distributions Across Regional Markets
*A heatmap identifying underutilized capacity and booking phases across 14 distinct regional markets.*

![Market Heatmap](market_heatmap.png)
*(Make sure to upload the `market_heatmap.png` file to your GitHub repository so this image renders!)*

---

## 🛠️ System Architecture

### 1. Extraction & Transformation (`etl_pipeline.py`)
* Ingests raw, unstructured CSV ticketing records.
* Performs strict deduplication on `transaction_id`.
* **Automated Schema Validation:** Utilizes `Pandera` as a gatekeeper to catch negative pricing errors, time-traveling booking dates, and malformed data types before they hit the database.

### 2. Cloud Data Warehousing (Supabase PostgreSQL)
* Cleaned data is batched and uploaded via the Supabase REST API / Python client into a strictly typed relational schema.
* Indexed by `market_id` and `event_date` to optimize downstream analytical queries.

### 3. Analytics & Dynamic Pricing (`demand_velocity_analytics.ipynb`)
* Connects directly to the cloud PostgreSQL database using `SQLAlchemy`.
* Computes lead-time offsets and segments inventory into `Peak` and `Off-Peak`.
* Simulates custom price-elasticity tiering (e.g., 15% discounts on advance off-peak bookings vs. 20% price surges on last-minute scarcity) to calculate the **13.8% revenue uplift**.

---

## 💻 How to Run Locally

**1. Clone the repository and install dependencies:**
```bash
git clone https://github.com/yourusername/demand_velocity_pipeline.git
cd demand_velocity_pipeline
pip install -r requirements.txt
