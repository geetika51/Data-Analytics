## Project : Smoking Health Analysis
**Name :**  Geetika 
**Tool Used:** Microsoft Power BI  
**Project Type:** Data Analysis | Healthcare Reporting | Interactive Dashboard
---

##  Project Overview

The **Smoking and Health Analysis Dashboard** is a healthcare analytics project developed using Microsoft Power BI to analyze patient smoking habits, health conditions, and important health indicators.
The management wants to understand patients' smoking patterns, health conditions, and key health indicators such as cholesterol and blood pressure.
The dashboard provides an interactive view of patient-level data, helping management monitor patient KPIs, analyze smoking patterns, compare organ-wise health conditions, and explore health trends across age groups, gender, and regions.
This project is designed for educational and exploratory analysis. It does not establish medical diagnoses or prove that smoking causes specific health conditions.

---

## Project Objectives

### Analyze Overall Patient Health Using KPIs

Calculate and monitor the following key performance indicators:

1. **Total Patients:** 10,000
2. **Total Current Smokers:** 3,0000
3. **Patients with Recorded Organ Category:** 10,000
4. **Patients with Recorded Health Conditions:** 10,000

### Dashboard 
![Smoking Health Analysis](/4.%20Smoking%20Health%20Analysis/Screenshots/Smoking_Health_Analysis.png)


**1. Total Current smokers by  Age Group**

Classify patients into different age categories:

| Age Range | Age Group | Total Current Smokers | Total Patient
|---|---| ---| --- |
| 18–29 | Young Adults |  508 | 1774
| 30–44 | Adults | 668 | 2213
| 45–59 | Middle-Aged Adults |  715 |  2279
| 60+ | Senior Adults |  1124 | 3734

**2. BP Risk Category**

Average of Total_cholesterol_mg_dL

- Lower Range =195.35
- Elevated =195.73
- High =197.81


---
Analyze Smoking Patterns and Health Indicators

Perform the following analysis to understand patient smoking behavior and health indicators:

1. **Average Cigarettes Consumed Per Day:** Compare average daily cigarette consumption across smoking statuses.
2. **Organ-Wise Health Condition Distribution:** Analyze the distribution of recorded health conditions across different organ categories.
3. **Smoking Status Distribution:** Understand the proportion of current smokers, former smokers, and non-smokers.
4. **Average Cholesterol by BP Risk Category:** Compare average cholesterol levels across different blood pressure categories.

---

---

##  Dashboard KPIs

The dashboard includes the following key metrics:

| KPI | Description |
|---|---|
| Total Patients | Total number of patient records |
| Current Smokers | Number of patients currently smoking |
| Patients with Organ Category | Patients with a recorded organ category |
| Patients with Health Conditions | Patients with a recorded health condition |
| Average Cigarettes Per Day | Average daily cigarette consumption |
| Average Cholesterol | Average cholesterol level |
| Average Blood Pressure | Average recorded BP indicators |

---

##  Power BI Visualizations

The following visualizations can be used to meet the project objectives:

| Visualization | Purpose |
|---|---|
| KPI Cards | Display total patients, current smokers, organ categories, and health conditions |
| Pie Chart | Show smoking status distribution |
| Bar Chart | Compare average cigarettes consumed per day by smoking status |
| Bar Chart | Show current smokers across different age groups |
| Stacked Column Chart | Compare health conditions across smoking exposure levels |
| Slicers | Filter by gender, age group, region, smoking status, and organ category |

---

##  DAX Calculations
1. Average Cigarettes Consumption per day = AVERAGE(Smoking_Health_Analysis[Cigarettes_Per_Day] ). 
2. Patients with Organ Category = 
COUNTA(Smoking_Health_Analysis[Diagnosed_Organ]) + 0.
3. Total Current Smokers = CALCULATE(COUNTROWS(Smoking_Health_Analysis),Smoking_Health_Analysis[Smoking_Status]= "Current Smoker")+0.
4. Total Health Condition = COUNTA(Smoking_Health_Analysis[Health_Condition])+0.
5. Smoking Exposure = 
VAR PackYears = (Smoking_Health_Analysis[Cigarettes_Per_Day] / 20) * Smoking_Health_Analysis[Years_Smoking]
RETURN
SWITCH(
    TRUE(),
    PackYears = 0, "None (0 Pack-Years)",
    PackYears < 10, "Light (<10 Pack-Years)",
    PackYears < 20, "Moderate (10–19 Pack-Years)",
    "Heavy (20+ Pack-Years)"
).

---
##  Expected Business Insights

The dashboard is designed to help management explore:

1. The overall number of patients and current smokers.
2. Smoking status distribution across the patient population.
3. Differences in average cigarette consumption by smoking status.
4. Distribution of recorded health conditions across organ categories.
5. Variation in average cholesterol across BP risk groups.
6. Current smoker distribution across different age groups.
7. Patterns between estimated smoking exposure and recorded health conditions.

---

##  Recommendations

Based on the dashboard findings, management can consider the following actions:

1. **Patient Monitoring:** Monitor key health indicators such as cholesterol and blood pressure.
2. **Smoking Awareness:** Develop educational initiatives to promote awareness of smoking-related health risks.
3. **Age-Based Analysis:** Explore smoking patterns across different age groups.
4. **Health Indicator Tracking:** Monitor variations in cholesterol and blood pressure categories.
5. **Organ-Wise Monitoring:** Review the distribution of recorded health conditions across organ categories.
6. **Data Quality Improvement:** Ensure patient records, smoking status, and health indicators are complete and consistent.
7. **Preventive Healthcare Awareness:** Use exploratory insights to support appropriate patient education and preventive health initiatives.

---

##  Tools and Technologies

- **Microsoft Power BI:** Interactive dashboard development and reporting.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculated columns, measures, and KPI calculations.
- **Data Modeling:** Relationships and structured data analysis.
- **Data Visualization:** Interactive charts, graphs, KPI cards, and slicers.

---


**Project Domain:** Healthcare Analytics  
**Project Tool:** Microsoft Power BI  
**Project Title:** Smoking and Health Analysis Dashboard
