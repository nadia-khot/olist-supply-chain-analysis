# 📦 Olist Brazilian E-Commerce Supply Chain Analysis

### **Diagnosing the gap between Estimated Delivery (Safe) and Actual Speed (Slow)**

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Tools](https://img.shields.io/badge/Tools-SQL_(DuckDB)_%7C_Tableau-blue)

## 📖 Executive Summary
This project analyzes 96,000+ orders from Olist, a Brazilian marketplace, to solve **Customer Churn** and **Logistics Inefficiencies**. Using SQL (DuckDB) for data modeling and Tableau for visualization, I discovered an **"Efficiency Paradox"**: Olist maintains high "On-Time" rates by artificially padding delivery estimates, hiding a 12-day logistics lag in the North.

**Key Insight:** Customer satisfaction is binary. Delivery delays >1 day cause review scores to crash from 4.2 to 1.5 stars ("The Reliability Cliff").

---

## ⚙️ The Six-Step Analysis Framework

### 1️⃣ Phase 1: ASK
**The Scenario:**
I was hired as a Data Analyst by Olist. The company is scaling rapidly, but executive leadership is concerned about customer retention and rising operational costs.

* **Business Question:** How can Olist optimize its logistics network to improve Customer Satisfaction and reduce operational costs?
* **Key Stakeholders:** VP of Operations, Marketing Director, Sellers.
* **Primary Metrics:** Total Revenue, Cycle Time (Time to Ship vs. Transit), Review Scores, Delivery Reliability.

---

### 2️⃣ Phase 2: PREPARE
**Data Source:**
The dataset consists of 9 CSV files representing Olist's relational database (Orders, Items, Customers, Reviews, etc.).
* **Original Dataset:** [Kaggle: Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data?select=olist_order_items_dataset.csv)

**Tools Used:**
* **DuckDB:** For high-performance SQL querying and data cleaning.
* **Tableau Public:** For interactive dashboard visualization.

**Data Ingestion (DuckDB Scripts):**
*The following scripts load the raw CSV files into the database.*
```sql
CREATE TABLE customers AS SELECT * FROM read_csv_auto ('data/olist_customers_dataset.csv'); 
CREATE TABLE geolocation AS SELECT * FROM read_csv_auto ('data/olist_geolocation_dataset.csv'); 
CREATE TABLE orders AS SELECT * FROM read_csv_auto ('data/olist_orders_dataset.csv'); 
CREATE TABLE order_items AS SELECT * FROM read_csv_auto ('data/olist_order_items_dataset.csv'); 
CREATE TABLE order_payments AS SELECT * FROM read_csv_auto ('data/olist_order_payments_dataset.csv'); 
CREATE TABLE order_reviews AS SELECT * FROM read_csv_auto ('data/olist_order_reviews_dataset.csv'); 
CREATE TABLE products AS SELECT * FROM read_csv_auto ('data/olist_products_dataset.csv'); 
CREATE TABLE sellers AS SELECT * FROM read_csv_auto ('data/olist_sellers_dataset.csv'); 
CREATE TABLE product_category_name_translation AS SELECT * FROM read_csv_auto ('data/product_category_name_translation.csv');
```

**Schema Understanding:**
* **Fact Tables:** `Orders`, `Order_Items`, `Order_Payments`, `Order_Reviews`.
* **Dimension Tables:** `Products`, `Sellers`, `Customers`, `Geolocation`.

---

### 3️⃣ Phase 3: PROCESS (Cleaning & Modeling)
**Goal:** Fix data quality issues and create a star-schema for analysis.

#### **3.1 Data Profiling**
I performed integrity checks to ensure logical consistency in timestamps.

**Check 1: Inconsistent Dates (Delivered before Purchase?)**
```sql
SELECT COUNT(*) 
FROM orders 
WHERE order_delivered_customer_date < order_purchase_timestamp;
-- RESULT: 0 (Data is consistent)
```

**Check 2: Missing Timestamps for Delivered Orders**
```sql
SELECT COUNT(*) 
FROM orders 
WHERE order_status = 'delivered' 
AND order_delivered_customer_date IS NULL;
-- RESULT: 8 errors (Filtered out for analysis)
```

#### **3.2: The "Big Join" (Creating the Analytical Dataset)**
I engineered four cleaned tables to export to Tableau.

**1. Create dim_geo (Cleaning Map Coordinates)**  
Fixes duplicate zip codes by calculating the centroid (average lat/lng).

```sql
CREATE OR REPLACE TABLE dim_geo AS
SELECT 
    geolocation_zip_code_prefix AS zip_code,
    FIRST(geolocation_city) AS city,
    FIRST(geolocation_state) AS state,
    AVG(geolocation_lat) AS lat,
    AVG(geolocation_lng) AS lng
FROM geolocation
GROUP BY geolocation_zip_code_prefix;
```

**2. Create dim_products (Translating to English)**

```sql
CREATE OR REPLACE TABLE dim_products AS
SELECT 
    p.product_id,
    COALESCE(t.product_category_name_english, p.product_category_name, 'Unknown') AS category_name,
    p.product_weight_g
FROM products p
LEFT JOIN product_category_name_translation t 
    ON p.product_category_name = t.product_category_name;
```

**3. Create dim_customers (Linking Locations) Distinguishes between Transactional IDs and Unique Customer IDs.**

```sql
CREATE OR REPLACE TABLE dim_customers AS
SELECT
    customer_id, 
    customer_unique_id, 
    customer_zip_code_prefix,
    customer_city,
    customer_state
FROM customers;
```

**4. Create fact_order_items (The Analytical Engine)**  
This table joins Orders and Items, calculates Cycle Times (Approval, Ship, Transit), and applies the Delivery Status Logic.

```sql
CREATE OR REPLACE TABLE fact_order_items AS
SELECT 
    o.order_id,
    o.customer_id,
    i.product_id,
    i.seller_id,
    (i.price + i.freight_value) AS total_order_value,
    
    CAST(o.order_purchase_timestamp AS TIMESTAMP) AS purchase_ts,
    CAST(o.order_delivered_customer_date AS TIMESTAMP) AS customer_ts,
    CAST(o.order_estimated_delivery_date AS TIMESTAMP) AS estimated_ts,

    -- 1. Time to approve
    date_diff('day', CAST(o.order_purchase_timestamp AS TIMESTAMP), CAST(o.order_approved_at AS TIMESTAMP)) AS time_to_approve,
    
    -- 2. Time to ship (Seller speed)
    date_diff('day', CAST(o.order_approved_at AS TIMESTAMP), CAST(o.order_delivered_carrier_date AS TIMESTAMP)) AS time_to_ship,
    
    -- 3. Transit time (Truck speed)
    date_diff('day', CAST(o.order_delivered_carrier_date AS TIMESTAMP), CAST(o.order_delivered_customer_date AS TIMESTAMP)) AS time_in_transit,
    
    -- 4. Total delivery time & Delay
    date_diff('day', CAST(o.order_purchase_timestamp AS TIMESTAMP), CAST(o.order_delivered_customer_date AS TIMESTAMP)) AS total_delivery_days,
    date_diff('day', CAST(o.order_estimated_delivery_date AS TIMESTAMP), CAST(o.order_delivered_customer_date AS TIMESTAMP)) AS delay_days,

    -- CATEGORIZATION LOGIC
    CASE 
        WHEN date_diff('day', CAST(o.order_estimated_delivery_date AS TIMESTAMP), CAST(o.order_delivered_customer_date AS TIMESTAMP)) > 0 THEN 'Late'
        WHEN date_diff('day', CAST(o.order_estimated_delivery_date AS TIMESTAMP), CAST(o.order_delivered_customer_date AS TIMESTAMP)) BETWEEN -2 AND 0 THEN 'On Time'
        ELSE 'Early'
    END AS delivery_status
FROM orders o
JOIN order_items i ON o.order_id = i.order_id
WHERE o.order_status = 'delivered';
```

---

### 4️⃣ Phase 4: ANALYZE (Exploratory Analysis)
**Goal:** Find patterns and root causes.

**1. Seasonality Check**  
What is the order volume trend?

```sql
SELECT 
    date_trunc('month', purchase_ts) AS order_month,
    COUNT(DISTINCT order_id) AS total_orders,
    SUM(price) AS total_revenue
FROM fact_order_items
GROUP BY 1 
ORDER BY 1;
```
**Result:** A massive spike in November 2017 (Black Friday) compared to October/December. The trend line shows consistent year-over-year scaling.

**2. The Logistics Bottleneck**  
Where is time being wasted?

```sql
SELECT 
    ROUND (AVG(time_to_approve), 2) as avg_approval_time,
    ROUND (AVG(time_to_ship), 2) as avg_seller_handling_time,
    ROUND (AVG(time_in_transit), 2) as avg_shipping_time
FROM fact_order_items;
```
**Results:**
- **Approval:** 0.52 days
- **Seller Handling:** 2.74 days (Internal Inefficiency)
- **Shipping:** 9.14 days (External Factor)

**Insight:** Sellers take nearly 3 days just to hand over the package. This is 30% of the total cycle time.

#### **3. Customer Value (Pareto Principle)**
*Do the top 20% of customers drive 80% of revenue?*

```sql
WITH customer_revenue AS (
    SELECT 
        c.customer_unique_id,
        SUM(f.price) AS total_spend
    FROM fact_order_items f
    JOIN dim_customers c ON f.customer_id = c.customer_id
    GROUP BY 1
),
pareto_calc AS (
    SELECT 
        total_spend,
        ROW_NUMBER() OVER (ORDER BY total_spend DESC) AS customer_rank,
        COUNT(*) OVER () AS total_customers,
        SUM(total_spend) OVER (ORDER BY total_spend DESC) AS running_revenue,
        SUM(total_spend) OVER () AS global_revenue
    FROM customer_revenue
)
SELECT 
    pct_customers,
    pct_revenue
FROM (
    SELECT 
        ROUND((CAST(customer_rank AS DOUBLE) / total_customers) * 100, 2) AS pct_customers,
        ROUND((running_revenue / global_revenue) * 100, 2) AS pct_revenue
    FROM pareto_calc
) 
-- This filter finds the row closest to the "Top 20%" mark
WHERE pct_customers >= 20.0 
ORDER BY pct_customers ASC
LIMIT 1;

-- RESULT:
-- pct_customers: 20.0 
-- pct_revenue: 56.78
```
**Insight:** The Pareto Principle is False for Olist. The top 20% only drive 57% of revenue. This indicates a weak "VIP" base and a heavy reliance on acquiring new customers rather than retention.

---

### 5️⃣ Phase 5: SHARE (Visualization)
**Goal:** Visualize the "Efficiency Paradox" using Tableau.

**The Executive Dashboard:**

**Key Visualizations:**
- **The Reliability Cliff:** A line chart correlating Delay Days vs. Review Score. It proves that satisfaction stays flat (4.5 stars) even if shipping is slow, as long as it is early. But the moment delay > 0, score drops to 1.5.
- **Logistics Map:** A geographic heatmap showing that while the South-East is fast (Green), the North-East suffers from 15+ day delivery times (Red).
- **Category Risk Matrix:** A scatter plot identifying "Office Furniture" as a high-volume, high-delay category.

🔴 **[Click Here to View Interactive Dashboard on Tableau Public](https://public.tableau.com/views/OlistBrazilianE-CommerceSupplyChainAnalysis/ExecutiveDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

---

### 6️⃣ Phase 6: ACT (Recommendations)
Based on the analysis, I propose the following strategic actions:

#### **Short-Term Wins (0-3 Months)**

**Action 1: Enforce Seller Speed**
- **Problem:** Sellers take ~3 days to ship (30% of total time).
- **Solution:** Implement a strict 48-hour shipping Service Level Agreement for sellers.
- **Impact:** Reduces total cycle time by ~15% without faster trucks.

**Action 2: Dynamic Estimates**
- **Problem:** Estimates are padded by ~20 days. While safe, this hurts conversion.
- **Solution:** Update the algorithm to display more competitive dates (Avg + 5 days buffer) to boost sales.

#### **Long-Term Strategy (6-12 Months)**

**Action 3: The "North Star" Warehouse Strategy**
* **Problem:** Delivery to the North and Northeast regions suffers from high friction and long delays (15+ days), driving away customers.
* **Solution:** Partner with an external **Third-Party Logistics** provider in the state of **Bahia**. Use this facility to store high-demand, heavy inventory (like Furniture) closer to northern customers.
* **Impact:** Reduces delivery times in the "Red Zone" by roughly 50% by positioning stock geographically closer to the demand, without the capital expense of building a new facility.

**Action 4: The Retention Focus**
- **Problem:** The Pareto analysis reveals a weak VIP base (Top 20% = only 57% revenue). Olist relies too heavily on constantly acquiring new, low-value customers who churn immediately.
- **Solution:** Pivot marketing budget from "Acquisition" to "Retention."
    - *Tactics:* Launch a Membership Program (free shipping/priority handling) to incentivize repeat purchases.
    - *Targeting:* Focus Customer Relationship Management efforts on High Lifetime Value categories (Furniture, Watches) rather than Low-Margin categories (Telephony accessories) where Customer Acquisition Cost often exceeds profit.

---

## 👤 Author
**Author:** Nadzeya Kuccuk  
**Connect on LinkedIn:** **[Click Here](https://www.linkedin.com/in/nadzeya-kuccuk-107920b1)**
