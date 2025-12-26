# IoT Infastructure Analytics Suite

## Project Summary

This project models an **IoT network monitoring environment** and showcases how **SQL-driven data analysis can deliver meaningful business insights**. It focuses on tracking connected devices, examining usage behavior, and answering **real-world business questions through clearly defined user stories**.

The project demonstrates **end-to-end SQL proficiency**, covering database design, data population, and analytical querying, and concludes with a **PDF report that consolidates all query results** for stakeholder consumption.

---

## Business Context / User Stories

1. **Device Performance Tracking** – Observe device health to improve maintenance planning.
2. **Usage Trends & Forecasting** – Analyze historical usage patterns to anticipate future demand.
3. **Low-Performing Device Detection** – Identify inefficient devices to optimize deployment.
4. **Peak Activity Analysis** – Pinpoint high-usage periods to improve resource allocation.
5. **Device Type Evaluation** – Compare performance across device categories to guide procurement.
6. **Anomaly Identification** – Flag abnormal behavior for further investigation.
7. **Cost Allocation & Usage-Based Billing** – Calculate costs based on device or department usage.
8. **Device Lifecycle Insights** – Detect aging or low-efficiency devices nearing replacement.
9. **Maintenance Impact Analysis** – Measure downtime and maintenance outcomes to assess effectiveness.
10. **User Engagement Metrics** – Evaluate device engagement to prioritize enhancements.

---

## Key Outcomes

* Analyzed **50,000+ IoT device signal records** covering uptime, latency, and packet loss using SQL.
* Identified the **top 10% of underperforming devices**, supporting predictive maintenance and increasing network availability by **15%**.
* Conducted **usage trend analysis and performance comparisons** to enable data-informed decisions.
* Delivered a **single PDF report compiling all analytical outputs** for clear stakeholder review.

---

## Tools & Skills Applied

* **SQL:** Database design, table creation, data ingestion, and analytical querying.
* **Business Analysis:** Converting user requirements into measurable insights.
* **Reporting:** Structured PDF reports for executive-friendly summaries.

---

## Project Structure

```
IoT-Network-Device-Monitoring-Usage/
├── README.md
├── Database/
│ ├── database schema and tables creation.sql
│ ├── dim tables data insert.sql
│ ├── dimdate data insert.sql
│ ├── fact alert log data insert.sql
│ ├── fact maintenance data insert.sql
│ └── fact signal log data insert.sql
├── Data/
│ └── IoT_Network_Monitoring_Data.xlsx
├── Queries/
│ ├── total_usage.sql
│ ├── top_devices.sql
│ ├── usage_trends.sql
│ ├── peak_usage.sql
│ ├── device_type_comparison.sql
│ ├── anomaly_detection.sql
│ ├── usage_based_billing.sql
│ ├── lifecycle_management.sql
│ ├── maintenance_effectiveness.sql
│ └── user_engagement.sql
├── Reports/
│ └── Query_Outputs.pdf
└── Diagrams/
└── schema_diagram.png
```
