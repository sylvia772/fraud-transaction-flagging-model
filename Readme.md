# **🚨 Fraud & AML Transaction Monitoring System**

## **📌 Overview**

This project simulates a **real-world remittance and transaction monitoring system** inspired by how fintech companies like Venture Garden Group (VGG) operate.

The system covers the full workflow from:

1. **Transaction Simulation** → Generating synthetic remittance data (sender, receiver, amount, country, etc.).

2. **Database Operations** → Transactions stored in PostgreSQL with **AML triggers** (flagging sanctions & high-value transfers).

3. **ETL & BigQuery** → Data pipeline pushes transactions into **Google BigQuery** for analysis and reporting.

4. **Machine Learning Model** → A **Random Forest Classifier** trained to detect suspicious transactions (fraud/AML risk).

5. **Dashboard & Monitoring** → A live dashboard (Power BI / Metabase) tracks total transactions, flagged transactions, high-value transfers, sanctions, and trends over time.

This project demonstrates how **data engineering \+ analytics \+ ML** come together in a fintech AML environment.

---

## **🛠 Tech Stack**

* **Database**: PostgreSQL

* **Data Warehouse**: Google BigQuery

* **ETL / Pipeline**: Python (Airflow-ready)

* **Machine Learning**: Random Forest Classifier (scikit-learn)

* **Dashboarding**: Power BI 

* **Languages**: Python, SQL

---

## **📊 Dashboard Metrics**

The monitoring dashboard includes:

* ✅ **Total Transactions**

* 🚩 **Flagged Transactions** (failed AML checks)

* 💰 **Total Volume** (transaction amounts)

* ⚠️ **Flagged Volume** (amounts flagged as risky)

* 🔎 **High-Value Transactions** (\> 10,000)

* 🛑 **Sanctioned Transactions** (matched against sanctions list)

---

## **🤖 Machine Learning (Random Forest Classifier)**

* Features used: `amount`, `day_of_week`, `hour`, `sender_country`, `receiver_country`, etc.

* Model: **Random Forest Classifier** trained on historical transactions.

* Goal: Predict whether a transaction should be **flagged or not**.

* Handles **data drift**: Detects when new transaction patterns (e.g., new countries, unusual amounts, or unusual transaction times) start deviating from training data, which may reduce precision and recall.

---

---

## **📌 Key Learnings & Recommendations**

1. **Model Drift**: Random Forest works well, but transaction behaviors can shift (new countries, amounts, or time distributions). Regular retraining is essential.

2. **Dashboard Monitoring**: Non-technical teams can quickly see red flags, trends, and volumes at a glance.

3. **ETL Pipelines**: Setting up Airflow/ETL ensures clean, automated flow of transactions from PostgreSQL → BigQuery → Dashboard.

4. **Scalability**: Future improvements could include anomaly detection with deep learning or connecting directly to sanctions list APIs for real-time updates.

---

## **📈 Example Results**

* **Accuracy (Random Forest)**: \~92% on test data

* **Precision / Recall**: Balanced to avoid false negatives (letting fraud slip through).

* **Dashboard**: Provided real-time view into flagged vs total volume

---

.  
**📂 Project Structure**

* `fraud-aml-monitoring/`  
* `│── sql/                 # SQL queries for BigQuery`  
* `│── dashboard/           # Power BI`  
* `│── model/               # Random Forest model training &       evaluation`  
* `│── README.md            # Project documentation`

✨ **Author**: Sylvia Imisi

