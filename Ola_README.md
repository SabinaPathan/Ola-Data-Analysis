# Ola Ride Booking Data Analytics — SQL + Power BI + Excel

## Project Overview

This project analyzes Ola ride-booking data for Bengaluru to understand booking performance, cancellations, revenue, payment methods, vehicle-type performance, ride distance, and customer and driver ratings.

The project follows a practical data-analysis workflow using **MySQL, Excel, and Power BI**. SQL was used to answer business questions, Excel was used for initial exploration and cross-checking, and Power BI was used to create an interactive multi-page dashboard.

---

## Problem Statement

Ride-hailing platforms generate a large amount of operational data every day, including successful bookings, cancelled rides, booking values, payment methods, ride distances, vehicle types, and customer and driver ratings.

The objective of this project is to analyze this data and identify useful patterns related to:

- Overall booking performance
- Successful and cancelled rides
- Customer and driver cancellations
- Booking value and revenue
- Payment methods
- Vehicle-type performance
- Ride distance
- Customer ratings
- Driver ratings

The analysis helps present operational data in a clear and easy-to-understand format for reporting and decision-making.

---

## Dataset

The project uses a synthetically generated ride-booking dataset for **Bengaluru**, covering approximately one month of ride activity.

The dataset was designed to represent realistic ride-hailing booking patterns, including successful rides, customer cancellations, driver cancellations, incomplete rides, booking values, payment methods, ride distances, and ratings.

### Main Columns

The dataset contains information such as:

- Date
- Time
- Booking ID
- Booking Status
- Customer ID
- Vehicle Type
- Pickup Location
- Drop Location
- Average VTAT
- Average CTAT
- Customer Cancellation Reason
- Driver Cancellation Reason
- Incomplete Ride Reason
- Booking Value
- Payment Method
- Ride Distance
- Driver Rating
- Customer Rating

### Vehicle Types

The dataset contains the following vehicle types:

- Auto
- Prime Plus
- Prime Sedan
- Mini
- Bike
- eBike
- Prime SUV

---

## Tools & Technologies

### MySQL

Used for:

- Filtering booking data
- Grouping and aggregating data
- Answering business questions
- Creating reusable SQL views
- Analyzing cancellations, bookings, ratings, revenue, and payment methods

### Microsoft Excel

Used for:

- Initial data exploration
- Pivot Table analysis
- Quick summaries
- Cross-checking trends before creating the Power BI dashboard

### Power BI

Used for:

- Data visualization
- KPI cards
- Interactive dashboard creation
- Comparing vehicle types
- Analyzing cancellations
- Analyzing payment methods
- Presenting customer and driver ratings
- Creating a multi-page operational report

---

# Project Approach

## 1. Data Preparation

The dataset was prepared to represent realistic ride-booking activity.

The data contains different booking statuses, vehicle types, payment methods, cancellation reasons, ride distances, booking values, and ratings.

Before analysis, the data was explored to understand its structure and identify the information required for the analysis.

---

## 2. SQL Analysis

A `bookings` table was created in MySQL and SQL queries/views were used to answer different business questions.

The analysis included:

1. Retrieve all successful bookings
2. Find the average ride distance for each vehicle type
3. Find the total number of rides cancelled by customers
4. Find the top 5 customers based on the number of rides booked
5. Identify rides cancelled by drivers due to personal or car-related issues
6. Find the maximum and minimum driver ratings for Prime Sedan bookings
7. Retrieve rides paid through UPI
8. Find the average customer rating for each vehicle type
9. Calculate the total booking value of successfully completed rides
10. Retrieve incomplete rides along with their reasons

These queries helped convert the raw booking data into useful business information.

---

# 3. Power BI Dashboard

The Power BI dashboard is divided into **five pages**, with each page focusing on a different aspect of the ride-booking data.

---

## Page 1 — Overall

The Overall page provides a quick summary of the booking activity.

### Key information shown:

- Total Bookings
- Total Booking Value
- Booking Status Breakdown
- Ride Volume Over Time

The booking status analysis helps compare successful bookings with different types of unsuccessful or cancelled bookings.

The time-based visual helps understand how booking volume changes throughout the selected period.

---

## Page 2 — Vehicle Type

The Vehicle Type page compares the performance of different vehicle categories.

### Information shown:

- Total Booking Value
- Successful Booking Value
- Average Distance
- Total Distance

The page allows the performance of different vehicle types to be compared based on booking value and ride distance.

This helps identify differences in booking value and distance across the available vehicle categories.

---

## Page 3 — Revenue

The Revenue page focuses on booking value and payment-related analysis.

### Information shown:

- Booking Value by Payment Method
- Top 5 Customers based on Booking Value
- Ride Distance over the selected period

The payment-method analysis helps identify which payment methods contribute more to booking value.

The top-customer analysis highlights customers with higher booking values.

The ride-distance visual provides an additional view of ride activity over the selected period.

---

## Page 4 — Cancellation

The Cancellation page focuses on cancelled rides and the reasons behind them.

### Key information shown:

- Total Bookings
- Successful Bookings
- Cancelled Bookings
- Cancellation Rate
- Customer Cancellation Reasons
- Driver Cancellation Reasons

The page separates cancellation reasons into two categories:

### Customer Cancellations

Examples include:

- Driver not moving towards the pickup location
- Driver asked the customer to cancel
- Change of plans
- AC not working
- Wrong address

### Driver Cancellations

Examples include:

- Personal or car-related issues
- Customer-related issues
- Customer coughing or sickness
- More passengers than permitted

This page helps identify the major reasons behind cancelled rides and provides an operational view of cancellation patterns.

---

## Page 5 — Ratings

The Ratings page focuses on the ratings associated with drivers and customers.

It contains two main sections:

### Driver Ratings

This shows the **average rating received by drivers from customers** for different vehicle types.

### Customer Ratings

This shows the **average rating received by customers from drivers** for different vehicle types.

The page allows driver and customer ratings to be compared across vehicle categories.

The ratings are generally around 4 across the different vehicle types, showing that there is no major difference in average ratings between the categories.

---

# 4. Excel Analysis

Excel was used during the initial analysis stage to quickly explore the data and cross-check trends.

Pivot Tables were used to create summaries such as:

- Bookings by hour
- Bookings by day
- Other quick booking-level summaries

The Excel analysis helped provide an initial understanding of the data before presenting the analysis through Power BI.

---

# Key Insights

The dashboard provides several operational insights from the ride-booking data:

### Booking Performance

The Overall page provides a clear view of total bookings, booking value, booking status, and booking volume over time.

### Vehicle Performance

Different vehicle types show differences in total booking value, successful booking value, average distance, and total distance.

### Payment Methods

The Revenue page allows booking value to be compared across different payment methods such as:

- Cash
- UPI
- Credit Card
- Debit Card

### Cancellations

A significant portion of the dashboard is dedicated to understanding cancelled rides and identifying the reasons behind customer and driver cancellations.

### Ratings

Driver and customer ratings can be compared across vehicle types, with average ratings generally staying around 4.

---

# Business Value

This project demonstrates how operational booking data can be transformed into useful reports and dashboards.

The analysis can help a business:

- Monitor booking performance
- Understand cancellation patterns
- Identify common operational issues
- Compare vehicle categories
- Understand payment-method contribution
- Monitor customer and driver ratings
- Present important information through interactive dashboards

---

# What I Learned

Through this project, I learned how to:

- Work with structured operational data
- Use SQL to answer business questions
- Use Excel for initial data exploration
- Create Pivot Tables for quick analysis
- Build interactive dashboards using Power BI
- Create KPI cards and visualizations
- Compare different categories using data
- Analyze cancellation reasons
- Present data in a simple and understandable format
- Convert raw data into useful business insights

---

# How to Run

## MySQL

Create the database:

```sql
CREATE DATABASE Ola;
USE Ola;
```

Import the booking data into a `bookings` table and run the SQL scripts available in the `/sql` folder.

## Power BI

Open:

```text
Ola_Dashboard.pbix
```

using Power BI Desktop to explore the interactive dashboard.

---

# Repository Structure

```text
Ola-Data-Analysis/
│
├── sql/
│   ├── table_creation.sql
│   └── business_question_views.sql
│
├── screenshots/
│   ├── overall.png
│   ├── vehicle_type.png
│   ├── revenue.png
│   ├── cancellation.png
│   └── ratings.png
│
├── Ola_Dashboard.pbix
│
├── Ola_README.md
│
└── README.md
```

---

