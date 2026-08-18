# Digital Payments Data Analytics

## 📌 Project Overview

This project is an end-to-end Data Analytics case study focused on analyzing digital payment transactions across Indian states and districts.

The objective was to transform raw digital payment data into meaningful business insights related to transaction performance, user adoption, transaction behavior, application engagement, device usage, demographics, and market opportunities.

The project follows a complete analytics workflow:

**Data Understanding → Data Quality Checks → Exploratory Data Analysis → Advanced Analysis → Data Visualization → Business Insights → Recommendations**

---

## 🎯 Business Objectives

The major objectives of this project were to:

- Analyze state-wise transaction performance.
- Identify high- and low-transaction-volume states.
- Understand transaction-type behavior.
- Analyze registered-user and app-usage trends.
- Analyze device-brand usage.
- Calculate Average Transaction Value (ATV).
- Analyze district-level demographic information.
- Examine the relationship between population density and transaction volume.
- Calculate average transaction amount per registered user.
- Validate consistency between district-level and state-level data.
- Generate actionable business recommendations.

---

## 📂 Project Structure

```text
Digital-Payments-Data-Analytics/
│
├── Digital_Payments_Analytics.ipynb
├── district_code_mapping.csv
├── Digital_Payments_Analytics_Report.pdf
└── README.md


Files

Digital_Payments_Analytics.ipynb
Complete analysis notebook containing data preparation, analysis, calculations, visualizations, outputs and findings.

district_code_mapping.csv
Unique mapping between state, district and district code generated during the analysis.

Digital_Payments_Analytics_Report.pdf
Detailed project report summarizing the methodology, analysis, findings and business recommendations.

📊 Datasets Used

The project analysis was performed using multiple datasets representing different aspects of the digital payment ecosystem.

State Transaction & User Data

Used for:

Transactions
Transaction Amount
Average Transaction Value (ATV)
Registered Users
App Opens
Year and Quarter analysis
State Transaction Split Data

Used for:

Transaction-type analysis
Merchant Payments
Peer-to-peer Payments
Recharge & Bill Payments
Financial Services
Other transaction categories
State Device Data

Used for:

Device-brand analysis
Registered users by device brand
Device usage ratio
District Transaction & User Data

Used for:

District-level transactions
District transaction amount
Registered users
App opens
District-level reconciliation
District Demographics

Used for:

Population
Area
Population density
District-level demographic analysis
🛠️ Tools & Technologies
Python
Pandas
NumPy
Matplotlib
Jupyter Notebook
🔍 Project Methodology
1. Data Understanding

The datasets were first inspected to understand:

Dataset structure
Number of rows and columns
Column names
Data types
Dataset granularity
Numerical and categorical variables

Different datasets operated at state, district, transaction-type and device-brand levels.

Understanding this granularity was important before performing aggregations and dataset merges.

2. Data Quality Checks

The following data-quality checks were performed:

Missing-value analysis
Missing-value percentage
Duplicate detection
Data-type inspection
Zero-value analysis

The analysis identified some missing values in district-level transaction data, particularly in the Code and ATV (INR) fields.

Zero values were analyzed separately because a zero observation does not necessarily represent missing data.

The primary analytical datasets did not contain duplicate rows.

📈 Exploratory Data Analysis
3. State-wise Transaction Analysis

State-wise transaction volume and transaction amount were analyzed to identify differences in digital payment activity across regions.

Major high-volume states included:

Karnataka
Maharashtra
Telangana
Andhra Pradesh
Rajasthan

Lower-volume regions included:

Lakshadweep
Andaman & Nicobar Islands
Ladakh
Mizoram
Meghalaya

This showed that digital payment activity was geographically concentrated.

4. Transaction-Type Analysis

Transaction types were analyzed across states and quarters.

Major transaction categories included:

Merchant Payments
Peer-to-peer Payments
Recharge & Bill Payments
Financial Services
Others

For Karnataka in 2021 Q2:

Transaction Type	Approx. Share
Merchant Payments	46.1%
Peer-to-peer Payments	40.8%
Recharge & Bill Payments	12.9%
Financial Services	0.1%
Others	0.1%

Merchant Payments and Peer-to-peer Payments together represented approximately 86.9% of transaction activity in the selected period.

5. Device Brand Analysis

Device-brand data was analyzed to identify the brands with the highest registered-user presence across states.

Xiaomi represented a major share of registered device users across many states.

This provides useful information for:

Application compatibility
Performance optimization
Device-specific testing
User experience improvement
6. Average Transaction Value (ATV)

Average Transaction Value was calculated for each state.

Highest ATV States
State	Average ATV (INR)
Ladakh	₹3,408.22
Andaman & Nicobar Islands	₹3,159.27
Mizoram	₹2,927.52
Lakshadweep	₹2,776.12
Arunachal Pradesh	₹2,638.32
Lowest ATV States
State	Average ATV (INR)
West Bengal	₹1,373.60
Odisha	₹1,428.14
Dadra & Nagar Haveli and Daman & Diu	₹1,487.40
Maharashtra	₹1,516.36
Karnataka	₹1,517.39

The analysis demonstrated that transaction volume and average transaction size are different dimensions of performance.

7. App Usage Analysis

App Opens were analyzed across states, years and quarters.

For the selected state of Andhra Pradesh, the time-series analysis showed a strong increase in application engagement, particularly from 2019 Q2 onward.

App-opening activity reached more than one billion by 2021 Q2.

However:

App Opens ≠ Transactions

App Opens represent application engagement, while transactions represent completed payment activity.

8. District-Code Mapping

A unique mapping between State, District and District Code was created using duplicate removal techniques.

Result

742 unique district-code mappings

The mapping was exported as:

district_code_mapping.csv

✅ Data Quality & Reconciliation
9. District-Level vs State-Level Consistency

District-level data was aggregated at the state level and compared against the corresponding state-level data for:

Total Transactions
Total Transaction Amount
Total Registered Users

Transaction counts and registered-user totals matched exactly.

Very small differences in transaction amount were attributed to floating-point precision.

After applying a monetary tolerance of ₹0.01, there were:

No genuine discrepancies

This validated the consistency between district-level and state-level data.

🔬 Advanced Analysis
10. User-to-Population Ratio

Registered users were compared with population to understand registered-user penetration across states.

The analysis showed substantial variation in user-to-population ratios.

This can help identify states with potential opportunities for targeted user acquisition and digital-payment awareness.

11. Population Density vs Transaction Volume

District transaction data was merged with district demographic data to analyze the relationship between population density and transaction volume.

Correlation

Approximately 0.419

This represents a moderate positive relationship.

The result suggests that more densely populated districts tend to have higher transaction volumes to some extent.

However, population density alone does not determine transaction activity.

Other factors may include:

Registered users
Economic activity
Digital adoption
Merchant availability
Payment infrastructure
12. Average Transaction Amount per User

Average transaction amount per registered user was calculated as:

Total Transaction Amount ÷ Registered Users

Highest examples
State	Average Transaction Amount per User
Telangana	₹30,653.51
Andhra Pradesh	₹24,430.00
Karnataka	₹21,474.28
Rajasthan	₹17,530.77
Delhi	₹17,299.59

This metric provides a deeper view of transaction value generated relative to the registered user base.

13. Device Usage Ratio

Device-brand registered users were compared with total registered users to calculate device usage ratios.

This provides a relative view of device-brand penetration and can support application optimization and compatibility decisions.

📊 Data Visualization

The project used multiple visualization techniques:

Line Charts

Used to analyze transaction and app-usage trends over time.

Bar Charts

Used to compare states, districts and transaction categories.

Pie Charts

Used to understand transaction-type composition.

Scatter Plots

Used to visualize the relationship between population density and transaction volume.

The objective of visualization was to make analytical patterns easier to identify and communicate to business stakeholders.

💡 Key Findings
Transaction Growth

Total transactions increased from approximately 134.4 million in 2018 Q1 to approximately 3.94 billion in 2021 Q2.

Temporary Decline

A temporary decline in transaction activity was observed around 2020 Q2, followed by a strong recovery.

High-Volume Markets

Karnataka, Maharashtra, Telangana, Andhra Pradesh and Rajasthan were among the major high-volume states.

Transaction-Type Concentration

Merchant Payments and Peer-to-peer Payments were the dominant transaction categories in the selected Karnataka quarter.

ATV Variation

ATV varied considerably across states, showing that transaction volume and transaction size represent different aspects of performance.

Population Density

Population density showed a moderate positive correlation of approximately 0.419 with transaction volume.

Device Usage

Xiaomi represented a major share of registered device users across many states.

Data Consistency

District-level and state-level transaction, amount and registered-user values reconciled within the defined monetary tolerance.

🎯 Business Recommendations
1. Strengthen High-Volume Markets

Prioritize infrastructure scalability, merchant partnerships and payment-service optimization in major transaction markets.

2. Improve Adoption in Low-Volume Regions

Investigate barriers to digital payment adoption and use targeted:

User acquisition
Merchant onboarding
Digital awareness
Digital literacy initiatives
3. Focus on Major Transaction Categories

Continue improving Merchant Payments and Peer-to-peer Payment experiences because they represent major portions of transaction activity.

4. Optimize Device Compatibility

Prioritize application performance and compatibility across major device brands.

5. Use Demographic Data for Market Planning

Population density can be considered as one factor when identifying market opportunities, but it should be combined with users, transactions and other business indicators.

6. Monitor Transaction Trends

Continuously monitor transaction activity to identify sudden declines, disruptions and recovery patterns.

7. Maintain Data-Quality Controls

Continue automated district-to-state reconciliation checks before using datasets for business reporting and decision-making.

🧠 Skills Demonstrated

This project demonstrates practical experience in:

Python
Pandas
NumPy
Data Cleaning
Data Quality Checks
Exploratory Data Analysis
Data Aggregation
Data Merging
KPI Calculation
Correlation Analysis
Data Visualization
Business Analysis
Business Recommendation
Analytical Thinking
🏁 Final Conclusion

This project demonstrates an end-to-end Data Analytics workflow in which raw digital payment data was transformed into validated insights, visualizations and actionable business recommendations.

The analysis covered transaction performance, user behavior, transaction types, device usage, application engagement, demographics and data consistency.

The key learning from the project was that effective data analytics is not only about calculating metrics. It is about:

Understanding the business question → Validating the data → Finding meaningful patterns → Interpreting the results → Converting insights into business actions.
