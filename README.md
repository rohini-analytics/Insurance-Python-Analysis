# **Insurance Policy Data Analysis using Python**

🔗 **Project Repository:** [Insurance-Python-Analysis](https://github.com/rohini-analytics/Insurance-Python-Analysis)

## **Project Overview**

This project uses Python to clean, join and analyse an insurance policy dataset with five tables: customers, policies, claims, payments and additional policy fields. It calculates key KPIs and explores policy status, customer demographics, premium trends, claims, payments and renewals through charts.

---

## **Objectives**

- Load a multi-sheet Excel file into Pandas and check data quality
- Join the customer, policy, claims, payment and additional tables
- Calculate key KPIs such as total claim amount and active policy percentage
- Analyse policies by status, type, age group, gender and state
- Track average premium and year-over-year premium growth
- Analyse claims, claim settlement time and payment failures

---

## **Tools and Technologies**

| Tool | Purpose |
|------|---------|
| **Python** | Core programming language |
| **Pandas** | Loading, cleaning, merging and grouping data |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualisation |
| **Jupyter Notebook** | Running the analysis and showing outputs |

---

## **Dataset Description**

The file `data/policy_data.xlsx` has 5 sheets with 5,000 rows each:

| Sheet | Description |
|-------|-------------|
| **Customer Information** | Customer ID, name, gender, age, occupation, marital status, address |
| **Policy Details** | Policy ID, type, coverage and premium amount, start and end dates, payment frequency, status |
| **Claims** | Claim ID, claim date, amount, status, reason, settlement date |
| **Payment History** | Payment ID, date, amount paid, payment method and status |
| **Additional Fields** | Agent ID, renewal status, policy discounts, risk score |

---

## **Project Files and Description**

| File | Description |
|------|-------------|
| `Insurance_Policy_Analysis.ipynb` | Jupyter notebook with the full analysis, code and charts |
| `data/policy_data.xlsx` | Dataset used in the notebook |
| `images/` | Charts saved from the notebook |
| `requirements.txt` | Python libraries needed to run the project |

---

## **Steps Performed**

1. Loaded the five Excel sheets into Pandas DataFrames
2. Checked missing values, duplicates and whether IDs match between tables
3. Split the address into city, state and zip code, and created age groups, start and end years, and claim settlement days
4. Merged the tables into combined policy, claims and payments tables
5. Calculated the main KPIs
6. Analysed policies, customers, premium trend, claims, payments and renewals with charts
7. Summarised the key findings

---

## **KPIs Covered**

- Total Customers and Total Policies
- Total Claim Amount
- Average Coverage Amount and Average Premium Amount
- Active Policy Percentage and Active : Inactive Ratio
- Policy Count by Status and Policy Type
- Policies by Age Group, Gender and State
- Year-wise Average Premium and Premium Growth Rate
- Policies Ending per Year
- Claims by Status and by Policy Type, and Claim Settlement Days
- Payment Success and Failure by Payment Method
- Renewal Status, Risk Score and Policy Discounts

---

## **Key Findings**

- The data has 5,000 customers and 5,000 policies; the only missing values are claim settlement dates.
- Only **33.6%** of policies are Active, so about two thirds are Lapsed or Terminated.
- **Health** is the most common policy type (1,316 policies) and **Auto** the least (1,214).
- The **60+ age group** holds the most policies (1,807).
- Average premium fell from about **1,216 in 2014 to about 991 in 2024**, with an average yearly growth of **-1.91%**.
- Total claims are worth about **251.4 million**, and claims take about **50 days** to settle.
- About **49.7%** of payments failed, with a similar rate across all payment methods.
- The data is spread very evenly across categories, which suggests it is synthetic, so patterns are weak.

---


## **Author**

**Rohini**

* GitHub: [rohini-analytics](https://github.com/rohini-analytics)

---

## **📊 Chart Previews**

### **1. Policy Status Distribution**
![Policy Status](images/01_policy_status.png)

### **2. Policies by Age Group**
![Age Group](images/03_age_group.png)

### **3. Average Premium and Year-over-Year Growth**
![Premium Trend](images/06_premium_trend.png)

### **4. Claims by Status**
![Claims Status](images/08_claims_status.png)

### **5. Payment Status by Payment Method**
![Payments](images/11_payments.png)
