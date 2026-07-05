# Ola Ride Booking Data Analytics — SQL + Power BI + Excel

## Problem Statement
Ride-hailing platforms like Ola generate large volumes of booking data every day — successful rides, cancellations (by customer or driver), incomplete rides, and payment/rating data. This project analyzes a month of ride-booking data for Bengaluru city to understand booking success rates, cancellation patterns, revenue by payment method, and vehicle-type performance, using a full analyst workflow across SQL, Power BI, and Excel.

## Dataset
Synthetically generated ride-booking dataset for **Bengaluru city, covering 1 month (~40,000 rows)**, designed to reflect realistic ride-hailing patterns:
- Overall booking success rate: **62%**
- Customer-cancelled rides: capped at **≤7%**
- Driver-cancelled rides: capped at **≤18%**
- Incomplete rides: capped at **≤6%**
- Higher order volume and order value on weekends and match days
- Booking value distribution: **70% of orders below ₹500**, **28% between ₹500–₹1000**, remainder above ₹1000

**Columns:** Date, Time, Booking ID, Booking Status, Customer ID, Vehicle Type (Auto, Prime Plus, Prime Sedan, Mini, Bike, eBike, Prime SUV), Pickup Location, Drop Location, Avg VTAT (vehicle arrival time), Avg CTAT (customer arrival time), Cancelled Rides by Customer + Reason, Cancelled Rides by Driver + Reason, Incomplete Rides + Reason, Booking Value, Payment Method, Ride Distance, Driver Rating, Customer Rating.

## Tools Used
- **SQL (MySQL)** — data querying and business-question answering via saved views
- **Power BI** — interactive multi-page dashboard for visual analysis
- **Excel** — preliminary pivot-table-level data exploration

## Approach

### 1. Data Preparation
Generated a realistic, constraint-driven synthetic dataset (business rules on success rate, cancellation caps, weekend/match-day demand spikes, and value distribution) to closely mimic real ride-hailing booking patterns.

### 2. SQL Analysis
Created a `bookings` table and built reusable **SQL views** to answer core business questions:
1. Retrieve all successful bookings
2. Average ride distance per vehicle type
3. Total rides cancelled by customers
4. Top 5 customers by number of rides booked
5. Rides cancelled by drivers due to personal/car-related issues
6. Max & min driver ratings for Prime Sedan bookings
7. All rides paid via UPI
8. Average customer rating per vehicle type
9. Total booking value of successfully completed rides
10. All incomplete rides with their reasons

### 3. Power BI Dashboard
Structured across 5 focused views:
- **Overall** — ride volume over time, booking status breakdown
- **Vehicle Type** — top 5 vehicle types by ride distance, average customer ratings by vehicle type
- **Revenue** — revenue by payment method, top 5 customers by total booking value, ride distance distribution per day
- **Cancellation** — cancellation reasons split by customer vs. driver
- **Ratings** — driver rating distribution, customer vs. driver rating comparison

### 4. Excel
Used for quick pivot-table cross-checks (e.g., bookings by hour/day) to validate trends before building them out in Power BI.

## Key Insights
*(Fill in with your actual query/dashboard results once run — e.g., which vehicle type has the highest average ride distance, top cancellation reason by volume, which payment method drives the most revenue, weekend vs. weekday booking value difference.)*

- Booking success rate: **[insert actual %]**
- Top vehicle type by ride distance: **[insert]**
- Leading cancellation reason (customer): **[insert]** | (driver): **[insert]**
- Highest-revenue payment method: **[insert]**
- Weekend vs. weekday average booking value: **[insert]**

## How to Run
```sql
CREATE DATABASE Ola;
USE Ola;
-- import the bookings CSV into a `bookings` table, then run the view-creation scripts in /sql
```
Open `Ola_Dashboard.pbix` in Power BI Desktop to explore the visual dashboard.

## Files
- `/sql` — SQL scripts (table creation + all 10 business-question views)
- `Ola_Dashboard.pbix` — Power BI dashboard
- `/screenshots` — dashboard page exports
- `README.md` — this file
