# Rydo Taxi Analytics – Power BI Dashboard

## Project Overview
This project presents an end-to-end **Power BI analytics dashboard** designed to analyze the
business performance, operational efficiency, and cancellation behavior of a ride-hailing
platform (Rydo).

The dashboard focuses on **bookings, revenue, ETA performance, and cancellation drivers**
to help business and operations teams identify inefficiencies and improvement opportunities.

The dataset used in this project is **synthetically generated** to closely simulate
real-world ride-hailing data and contains no real customer or company information.

---

## Tools & Technologies
- Power BI Desktop
- DAX
- Power Query
- Data Modeling
- GitHub

---

## Dashboard Structure & Insights

### 1.Business Overview
Provides a high-level snapshot of platform performance:
- **1M total bookings** with **867K completed trips**
- **Completion rate: 86.71%**
- **Cancellation rate: 13.29%**
- **Total revenue: 412.10M**
- **Average ETA: 8.16 mins**
- **Average excess time: 2.41 mins**

This page helps stakeholders quickly assess overall business health and trends.

---

### 2.Operations & ETA Performance
Focuses on operational efficiency and customer experience:
- Daily average ETA trend to identify peak stress periods
- ETA bucket analysis showing the impact of wait time on completion rate
- Location-wise ETA comparison to identify high-delay zones
- Vehicle-type analysis (Mini, Sedan, SUV)

Key insight:
> Lower ETA buckets consistently show higher trip completion rates, highlighting ETA as a
critical driver of operational success.

---

### 3.Cancellation Deep Dive
Analyzes cancellation behavior in detail:
- **Driver cancellations (8.00%) exceed customer cancellations (5.29%)**
- Top cancellation reasons include:
  - Driver no-show
  - Driver busy
  - Driver reassigned
- Active vehicles vs cancellation rate analysis highlights inefficiencies in fleet allocation

Key insight:
> Driver-side operational issues contribute more to cancellations than customer behavior,
indicating opportunities for better driver management and allocation strategies.

---

## How to Open the Project

### Using PBIP
This repository contains the Power BI Project format (.pbip), which is
version-control friendly and suitable for collaborative BI development.

Steps:
1. Download or clone this repository
2. Open `pbip/RydoTaxiDataAnalysis.pbip` in Power BI Desktop
3. Refresh the dataset if required



## Dataset Information
- Dataset is **synthetically generated**
- Designed to reflect realistic ride-hailing booking behavior
- Includes simulated bookings, revenue, ETA, vehicle types, and cancellation reasons
- Safe for public sharing and learning purposes

---

## Purpose of the Project
- Demonstrate end-to-end Power BI development
- Apply business and operational analytics concepts
- Showcase data modeling, DAX calculations, and interactive dashboard design
- Build a GitHub-ready analytics portfolio project

---

## Author
**Ninad**
