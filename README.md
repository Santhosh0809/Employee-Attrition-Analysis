# 📊 IBM Attrition Analytics: Strategic Retention Case Study

## 📋 Executive Summary
This project provides a data-driven deep dive into employee turnover at a global organization. By integrating **SQL (MySQL)** for deep-dive analysis and **Power BI** for executive visualization, I identified key drivers of attrition—specifically **Overtime Burnout** and **Promotion Stagnation**.

**Key Impact:** Pinpointed high-risk segments representing **50% of total company turnover**, providing HR with a roadmap to reduce recruitment costs and improve onboarding.

---

## 🛠️ Tech Stack
* **Data Cleaning:** Excel Power Query
* **Database:** MySQL (Advanced Querying, CASE Logic, Aggregations)
* **Visualization:** Power BI (DAX, Interactive Dashboards)
* **Documentation:** Jupyter Notebook / Markdown

---

## 🔍 Key Insights & Findings

### 1. The "Overtime" Danger Zone
* **Finding:** Employees working overtime face a **30.5% attrition rate**, which is **3x higher** than those who do not.
* **Insight:** "Crunch culture" is the primary driver of voluntary exits, contributing to over half of the total leavers.

### 2. High-Risk Job Roles
* **Finding:** **Laboratory Technicians** and **Sales Executives** account for nearly half of all departures.
* **Insight:** These roles show high dissatisfaction scores (avg 2.6/4.0), signaling a need for immediate departmental intervention.

### 3. The "New Hire" Crisis
* **Finding:** **29.8% of new hires leave within 24 months.**
* **Insight:** The company has a "retention leak" in its onboarding process. Once an employee stays past 3 years, attrition drops by over 50%.

### 4. Career Stagnation (Promotion Lag)
* **Finding:** A significant **21% attrition spike** occurs after 7 years without a promotion.
* **Insight:** Career progression is a stronger retention tool than annual salary hikes (which remain flat at ~15%).

---

## 📊 Dashboard Preview
![Dashboard Screenshot](Dashboard/Screenshots/dashboard_main_view.png)
*An interactive Power BI dashboard featuring dynamic filtering by Department, Job Role, and Tenure.*

---

## 💻 SQL Analysis Examples
The full analysis was conducted using MySQL. Below is an example of the Tenure Segmentation query:

```sql
SELECT 
    CASE 
        WHEN YearsAtCompany <= 2 THEN '0-2 Years (New Hire)'
        WHEN YearsAtCompany <= 5 THEN '3-5 Years (Junior)'
        ELSE '10+ Years (Veteran)'
    END AS Tenure_Bucket,
    ROUND((SUM(CASE WHEN Attrition = 'Yes' THEN 1 ELSE 0 END) * 100.0 / COUNT(*)), 2) AS Attrition_Rate
FROM hr_data
GROUP BY 1;