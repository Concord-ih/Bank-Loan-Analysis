# Loan Portfolio Performance and Risk Analysis

## BUSINESS OVERVIEW

The organization is a lending institution providing personal loans to individuals across multiple states. Management requires a reporting solution to monitor loan performance, identify default risks, evaluate customer profiles, and improve lending decisions.

## BUSINESS OBJECTIVES

- Monitor overall loan portfolio performance.
- Reduce loan defaults.
- Identify characteristics of high-risk borrowers.
- Track loan repayment performance.
- Support executives with data-driven lending decisions.

## STAKEHOLDERS
- Executive Management
- Credit Risk Team
- Loan Officers
- Finance Department

## PROBLEM STATEMENT
### KEY PERFORMANCE INDICATORS

- Total Loans
- Total Loan Amount
- Total Payment Received
- Default Rate
- Fully Paid Rate
- Average Interest Rate
- Average Installment
- Average Annual Income
- Average DTI

### REQUIRED ANALYSIS

- How many loans have been issued?
- Total amount disbursed and repaid.
- Default vs fully paid loans.
- Average interest rate.
- Average debt-to-income ratio.
- Loan distribution by state.
- Performance by employment length.
- Performance by loan purpose.
- Loan performance by grade and sub-grade.
- Home ownership trends.
- Monthly loan issuance trends.
- Customer verification status impact.
- Top risky customer segments.

## SUCCESS CRITERIA
#### 1. Data Quality

- Dataset is cleaned and validated.
- Missing values, duplicates, inconsistent values, and invalid records are handled.
- Data types are corrected.
- Cleaned dataset is analysis-ready.

#### 2. Business Insights
- Report total loan applications.
- Report total funded amount.
- Report total amount received.
- Calculate average interest rate.
- Calculate average DTI.
- Analyze loan performance by status, grade, purpose, home ownership, employment length, and monthly trends.
- Identify high-risk loan segments.

#### 3. Reporting
- Deliver cleaned dataset.
- Deliver data cleaning documentation.
- Deliver EDA report.
- Deliver business insights and recommendations.

#### 4. Business Value
- Support monitoring of loan portfolio.
- Improve lending decisions.
- Reduce financial risk.
- Identify profitable customer segments.

#### 5. Documentation
- BRD.
- Data Dictionary.
- Data Cleaning Log.
- Commented Python scripts.
- README.

#### 6. Performance & Usability
- Accurate calculations.
- Clearly labeled visuals.
- Professional analytics standards.

### DATA DICTIONARY

- id: Unique loan record identifier.
- address_state: State where borrower resides.
- application_type: Individual or joint loan application.
- emp_length: Borrower employment duration.
- emp_title: Borrower job title.
- grade: Overall credit grade assigned.
- home_ownership: Home ownership status.
- issue_date: Date loan was issued.
- last_credit_pull_date: Last credit bureau inquiry date.
- last_payment_date: Date of most recent payment.
- loan_status: Current status of loan.
- next_payment_date: Next scheduled payment date.
- member_id: Unique customer/member identifier.
- purpose: Reason for requesting loan.
- sub_grade: Detailed credit risk classification.
- term: Loan repayment duration.
- verification_status: Income verification status.
- annual_income: Annual borrower income.
- dti: Debt-to-income ratio.
- installment: Scheduled periodic payment.
- int_rate: Annual interest rate.
- loan_amount: Principal loan amount approved.
- total_acc: Total credit accounts.
- total_payment: Total amount repaid.

### Tools Used

- Excel
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git
- GitHub


# PROJECT EXECUTION
# PHASE 1: DATA CLEANING
## Data Cleaning Objectives

The objective of this phase is to assess and improve the quality of the loan dataset before analysis. This involves identifying and resolving missing values, duplicate records, inconsistent formatting, incorrect data types, invalid values, and other data quality issues that may affect the accuracy and reliability of business insights. The goal is to produce a clean, consistent, and analysis-ready dataset while documenting every transformation for transparency and reproducibility.

| Step | Issue Found | Impact | Action Taken | Status |
| ---- | ------- | ---------- | ---------- | -------- |
| 1 | Dataset imported | None | Loaded Successfully | ✅ |
| 2 | Dataset dimension recorded | Documentation | Recorded shape | ✅ |
| 3 | Data types inspected | Quality assessment | Completed | ✅ |
| 4 | Missing values assessed | Data completeness | Identify missing values and calculated percentages | ✅ |
| 5 | Missing values identified | May affect analysis | *emp_title* retained as missing; rows with with missing *annual income* replaced by the median. | ✅ |
| 6 | Duplicate records | Inflated business metrics | Removed duplicate rows | ✅ |
| 7 | Text standardization | Data consistency | Identified categorical columns and inspected unique values before cleaning | ✅ |
| 8 | Incorrect data type (*int_rate*). Some values contained leading % symbol | Prevents numerical analysis and calculations | Removed the % symbol and converted *int_rate* to numeric data type using *pd.to_numeric()* | ✅ |
| 9 | *loan_amount* contained negative values caused by an erroneous leading minus (-) sign | Negative loan amounts are not valid and would distort financial metrics | Removed the leading minus sign to restore valid positive loan amounts | ✅ |
| 10 | Data quality validation | Quality assurance | Verified missing values, duplicates, and data types | ✅ |
| 11 | Clean dataset generated | Ready for analysis | Exported cleaned dataset | ✅ |

### MISSING VALUE ASSESSMENT
The first data quality check focuses on identifying missing values within the dataset. Missing values can reduce the accuracy of the analyses, introduce bias, and affect business decisions. This assessment identifies the columns affected and the extent of missing data before deciding on the most appropriate treatment method.

### HANDLING MISSING VALUES
The missing value assessment identified two affected columns. Missing values in *emp_title* were retained because the field is not required for the analysis defined in the Business Requirements Document. Missing values in *annual_income* represented only 0.22% of the dataset and were filled with the median value to preserve the integrity of analysis involving borrowers income.

### DUPLICATE RECORD ASSESSMENT
Duplicate values occur when the same observation appears more than once in the dataset. These duplicates can distort statistical analysis and business metrics by counting the same loan multiple times. This assessment identifies duplicate records and determines whether they should be removed.

### STANDARDIZING TEXT VALUES
Categorical variables often contain inconsistencies such as differences in capitalization, leading or trailing spaces, and spelling variations. These inconsistencies can result in incorrect grouping and misleading analysis. This step standardizes text values to ensure consistency across all categorical fields.

### DATA TYPE VALIDATION
Data type validation ensures that each column is stored using the appropriate data type. Correct data types are essential for accurate calculations, statistical analysis, filtering, sorting, and visualization. During this step, columns with incorrect data types will be identified and converted where necessary.

### FINAL DATA TYPE VALIDATION
After completing the data cleaning process, a final validation is performed to ensure that the dataset is complete, consistent, and suitable for analysis. This step verifies that missing values, duplicate records, and data type issues have been resolved successfully.

### DATA CLEANING SUMMARY
The data cleaning process successfully prepared the dataset for analysis by identifying and addressing key data quality issues. Missing values were assessed and treated appropriately, duplicate records were removed, categorical variables were standardized, and incorrect data types were corrected.

Additionally, formatting issues affecting financial variableswere resolved. The *int_rate* column contained a leading percentage (%) symbol that prevented conversion to a numeric data type. The symbol was removed, and the column was successfully converted to a numeric format. The *loan_amount* column contained erroneous negative values caused by a leading minus (-) sign. These formatting errors were corrected to restore valid loan amounts.

A final validation confirmed that the dataset is clean, consistent, and ready for exploratory data analysis and dashboard development.

# PHASE 2: EXPLORATORY DATA ANALYSIS

| KPI | Value | Business Meaning |
| ---- | ------- | ---------- |
| Total Loan Applications | 38578 | Total number of loans processed |
| Total Loan Amount Disbursed | $435,752,225.00 | Total capital disbursed to borrowers |
| Total Payment Received | $473,078,290.00 | Total repayments received (principal + interest) |

### DATASET FAMILIARIZATION
The purpose of this section is to understand the characteristics of the cleaned dataset before conducting business analysis. This includes reviewing the dataset dimesions, data types, summary statistics, and the distribution of key variables. A solid understanding of the data provides context for interpreting the Key Performance Indicators (KPIs) and subequent analytical findings.

### KEY PERFORMANCE INDICATORS (KPIs)
Key Performance Indicators (KPIs) are quantitative measures used to evaluate the performance of the loan portfolio. The KPIs presented in this section provide management with a high-level overview of lending activities, repatment performance, borrower characteristics, and portfolio risk. These metrics form the foundation of the business dashbooard and guide strategic decision-making.

### KPI 1: TOTAL LOAN APPLICATIONS
### How Many Loan Applications Are Contained Within The Loan Portfolio

This KPI measures the total number of loan applications processed by the institution. It provides management with an overview of the portfolio size and serves as the baseline for calculating other performance indicators such as the default rate and repayment rate.

### KPI 2: TOTAL LOAN AMOUNT DISBURSED

### What Is The Total Value Of Loans Disbursed To Borrowers?

This KPI measures the total capital committed by the lending institution. It reflects the size of the loan portfolio and is a key indicator of lending activity.

### KPI 3: TOTAL PAYMENT RECEIVED

### What is the total amount repaid by borrowers?

This KPI measures the total amount recovered from borrowers through loan repayments. It provides insight into the institution's cash inflow and overall repayment performance.

## Executive KPI Summary

The following Key Performance Indicators (KPIs) provide a high-level overview of the institution's lending activities, portfolio performance, borrower characteristics, and credit risk. These metrics are designed for executive reporting and will serve as the foundation for the dashboard.

| KPI                     |           Value | Business Interpretation                   |
| ----------------------- | --------------: | ----------------------------------------- |
| Total Loan Applications |          38,578 | Size of the loan portfolio                |
| Total Loan Amount       | $435,752,225.00 | Total capital disbursed                   |
| Total Payment Received  | $473,078,290.00 | Total repayments received from borrowers  |
| Average Interest Rate   |      *13.20%* | Average lending rate across all loans     |
| Average Annual Income   |      *$69,632.92* | Average borrower income                   |
| Average DTI             |      *0.13* | Average debt-to-income ratio of borrowers |
| Default Rate            |      *13.86%* | Percentage of loans that defaulted        |
| Fully Paid Rate         |      *83.29%* | Percentage of loans fully repaid          |


# PHASE 3 – BUSINESS-DRIVEN EXPLORATORY DATA ANALYSIS (EDA)

### LOAN STATUS ANALYSIS

### How is the loan portfolio distributed across different loan statuses?

This analysis examines the distribution of the loans by their repayment status. Understanding the proportion of Fully Paid, Charged Off, and Current loans helps management evaluate protfolio performance, repayment behavior, and credit risk.
Loan status is one of the most important indicators of protfolio health and serves as the foundation for assessing default risk.

### LOAN GRADE ANALYSIS

### How does loan performance vary across different loan grades?

This analysis evaluates the distribution of loans across credit grades and examines the relationship between loan grade and repayment performance. The objective is to identify grades with relatively higher concentrations of Charged Off loans and therefore potentially greater credit risk.

### LOAN PURPOSE ANALYSIS

### How are loans distributed across different loan purposes, and which purposes present the highest default risk?

This analysis examines the distribution of loan applications by purpose and evaluates repayment performance across each category. The findings will help management understand borrower demand, identify high-risk loan purposes, and support improvements to lending policies.

### HOME OWNERSHIP ANALYSIS

### How does loan performance vary across different home ownership categories?

This analysis examines the distribution of borrowers by home ownership status and evaluates the associated default rates. The findings will help management determine whether home ownership influences loan repayment behaviour and credit risk.

### EMPLOYMENT LENGTH ANALYSIS

### Does a borrower's employment length influence loan repayment performance?

This analysis examines the relationship between employment length and loan default rates. It helps determine whether borrowers with longer employment histories demonstrate stronger repayment performance and lower credit risk.

### VERIFICATION STATUS ANALYSIS

### Does borrower income verification influence loan repayment performance?

This analysis evaluates the relationship between income verification status and loan default rates. The objective is to determine whether verifying borrower information contributes to lower credit risk and improved repayment performance.

### LOAN DISTRIBUTION BY STATE

### Which states account for the highest lending activity?

This analysis examines the geographic distribution of loan application across states. The findings will help management identify key lending markets, monitor regional loan concentration, and support location-based lending strategies.

### MONTHLY LOAN TREND ANALYSIS

### How has the lending activity changed over time?

This analysis examines monthly trends in loan applications and loan amounts disbursed. The objective is to identify seasonal patterns, monitor business growth, and support forecasting and resource planning.

### ANNUAL INCOME ANALYSIS

### Does borrower annual income influence loan repayment performance?

This analysis evaluates the relationship between borrower's annual income and loan default rates. The objective is to determine whether income level is associated with credit risk and to identify income segments that may require different lending strategies.

### DEBT-TO-INCOME ANALYSIS

### Does a borrower's debt-to-income ratio influence loan repayment performance?

This analysis evaluates the relationship between borrower's debt-to-income (DTI) ratios and loan default rates. The objective is to determine whether higher debt burdens are associated with increased credit risk.

# PHASE 4 - BUSINESS RECOMMENDATION

Based on the analysis conducted on the bank loan portfolio, the following recommendations are proposed to improve lending performance, reduce credit risk, and support sustainable business growth.

#### Business Recommendations

1. Strengthen Credit Assessment for High-Risk Loan Grades

Loan grades E, F, and G recorded the highest default rates. Management should apply stricter credit evaluation, request additional documentation, or adjust pricing for these borrowers.

2. Improve Monitoring of High-Risk Loan Purposes

Loans issued for Small Business and Renewable Energy purposes exhibited higher default rates. These loan categories should receive closer monitoring and enhanced underwriting procedures.

3. Prioritize Debt-to-Income (DTI) in Credit Decisions

Borrowers with higher DTI ratios consistently recorded higher default rates. The institution should continue using DTI as a key credit risk indicator and establish appropriate lending thresholds.

4. Incorporate Income-Based Risk Assessment

The analysis shows that default rates decrease as borrower income increases. Annual income should remain an important component of the credit scoring process.

5. Closely Monitor High-Volume Lending Markets

California, New York, Florida, and Texas account for a significant proportion of loan applications. These markets should receive continuous portfolio monitoring to manage geographic concentration risk.

6. Prepare for Continued Business Growth

Monthly loan applications and total loan disbursements increased steadily throughout the year. Management should ensure sufficient funding, staffing, and operational capacity to support future growth.

7. Evaluate the Effectiveness of Income Verification

Verified borrowers recorded higher default rates than non-verified borrowers. Management should review the current verification process and evaluate whether additional risk indicators should complement income verification.

8. Adopt a Multi-Factor Credit Risk Model

No single borrower characteristic fully explains loan default. Lending decisions should combine multiple variables, including loan grade, DTI, annual income, loan purpose, and home ownership, to improve risk prediction


# PHASE 5 - EXECUTIVE SUMMARY

## Project Overview

This project analyzed a bank loan portfolio containing **38,578 loan records** to evaluate lending performance, identify key drivers of loan default, and generate actionable business insights. The analysis focused on borrower characteristics, loan performance, portfolio growth, and credit risk using Python for data cleaning, exploratory data analysis (EDA), and business intelligence.

## Key Findings

- The bank processed **38,578** loan applications with a total loan amount of **$435.75 million**, while receiving **$473.08 million** in repayments.
- Approximately **83.29%** of loans were fully repaid, **13.86%** were charged off, and **2.85%** remained current.
- Default rates increased significantly from **Grade A** to **Grade G**, confirming loan grade as a strong indicator of credit risk.
- **Small Business** loans recorded the highest default rate among major loan purposes, while **Wedding** and **Major Purchase** loans showed the lowest risk.
- Borrowers with **Mortgage** home ownership demonstrated slightly better repayment performance than renters.
- **Annual income** showed a strong inverse relationship with default risk, whereas **Debt-to-Income (DTI)** ratio showed a direct relationship with default risk.
- Loan applications and total loan disbursements increased steadily throughout the year, indicating consistent business growth.
- Lending activity was concentrated in **California, New York, Florida, and Texas**, highlighting the importance of monitoring geographic concentration risk.

## Conclusion

The analysis indicates that loan default is influenced by multiple borrower and loan characteristics rather than a single factor. Variables such as **loan grade, annual income, debt-to-income ratio, and loan purpose** play significant roles in repayment performance. By incorporating these factors into lending decisions and strengthening risk management practices, the institution can reduce credit losses while supporting sustainable portfolio growth.