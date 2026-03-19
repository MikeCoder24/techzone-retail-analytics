HEAD
# 🚀 TechZone Retail Analytics – Cloud Data Project

## 📌 Overview
This project demonstrates a full data pipeline migration from a local MySQL database to Google Cloud SQL, including data modeling and BI integration with Looker Studio.

---

## 🚨 Problem
Looker Studio could not access updated data because the analytical model existed only in a local environment and not in the cloud.

---

## 🛠️ Solution
- Migrated MySQL database to Google Cloud SQL
- Designed a **Star Schema**:
  - fact_sales
  - dim_customer
  - dim_product
  - dim_date
- Created analytical view: `vw_star_dashboard`
- Connected data to Looker Studio using native Cloud SQL connector

---

## 🏗️ Architecture

![Architecture](images/Arquitectura del flujo.png)

---

## ⚙️ Tech Stack
- MySQL
- Google Cloud SQL
- Looker Studio
- SQL
- Data Modeling

---

## 📊 Results
- Revenue: $36M
- Profit Margin: 42%
- 3,400+ transactions

---

## 🧠 Key Learnings
- Importance of Star Schema for analytics
- Using views to simplify BI queries
- Handling real SQL errors in production-like environments
- Cloud database configuration and access

---

## 📁 Project Structure

techzone-retail-analytics/
│
├── README.md  
├── sql/  
├── images/  
├── docs/  

---

## 📎 Documentation
Detailed technical documentation available in the `/docs` folder. 

# techzone-retail-analytics
Cloud Data Pipeline using MySQL, Cloud SQL and Looker Studio
 c141450187db7f013102a83f82e578d79a65d0c3
