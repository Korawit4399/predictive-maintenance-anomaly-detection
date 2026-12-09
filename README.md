# Predictive Maintenance & Anomaly Detection System

An end-to-end data analytics and machine learning pipeline designed to detect early equipment degradation signals from industrial turbine sensor logs before critical failure occurs.

![Power BI Alert Dashboard](dashboard_preview.png)

## Business Problem
In power plants and manufacturing facilities, unexpected turbine or machinery breakdowns lead to costly unplanned downtime and millions in repair expenses. By continuously monitoring time-series sensor data (temperature, pressure, and rotational speed), maintenance teams can identify abnormal behavior early and shift from reactive repairs to proactive maintenance.

## Tech Stack
* **Data Engineering & Aggregation:** SQL (DuckDB), Window Functions (`AVG`, `STDDEV_SAMP`)
* **Anomaly Detection Modeling:** Python (`Pandas`, `Scikit-learn` - Isolation Forest)
* **Data Visualization & Alerting:** Microsoft Power BI

## Project Workflow
1. **Time-Series Feature Engineering (SQL):** Processed multi-unit turbine sensor logs (`NASA C-MAPSS Dataset`). Applied SQL rolling window functions (5-cycle moving average and standard deviation) to filter natural sensor noise and capture volatility trends.
2. **Unsupervised Anomaly Detection (Python):** Trained an **Isolation Forest** model on engineered sensor features to automatically flag anomalous operating states (`Danger` vs. `Normal`) and compute continuous anomaly severity scores without requiring labeled failure data.
3. **Interactive Alert Dashboard (Power BI):** Built a decision-support dashboard featuring unit-level filtering, KPI summary cards (Max Pressure, Early Warning Cycles, Danger Alerts), trend visualizations, and conditional formatting to highlight high-risk operating cycles.

## Key Takeaways
* Successfully isolated sensor drift and volatility patterns well ahead of mechanical failure, giving maintenance engineers actionable lead time to intervene.
* This architecture is directly transferable to **manufacturing equipment monitoring**, **telecom network outage detection**, and **financial fraud detection**.

## Repository Structure
* `predictive_maintenance_anomaly.ipynb` – Complete SQL data cleaning and Python Isolation Forest modeling notebook.
* `machine_health_results.csv` – Processed sensor dataset with anomaly scores and health status flags.
* `predictive_maintenance_dashboard.pbix` – Interactive Power BI dashboard file.
* `dashboard_preview.png` – Snapshot of the final alert dashboard.
