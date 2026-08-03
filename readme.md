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
## Data Cleaning Objectives

The objective of this phase is to assess and improve the quality of the loan dataset before analysis. This involves identifying and resolving missing values, duplicate records, inconsistent formatting, incorrect data types, invalid values, and other data quality issues that may affect the accuracy and reliability of business insights. The goal is to produce a clean, consistent, and analysis-ready dataset while documenting every transformation for transparency and reproducibility.

| Step | Issue Found | Impact | Action Taken | Status |
| ---- | ------- | ---------- | ---------- | -------- |
| 1 | Dataset imported | None | Loaded Successfully | ✅ |
| 2 | Dataset dimension recorded | Documentation | Recorded shape | ✅ |
| 3 | Data types inspected | Quality assessment | Completed | ✅ |
| 4 | Missing values assessed | Data completeness | Identify missing values and calculated percentages | ✅ |
| 5 | Missing values identified | May affect analysis | *emp_title* retained as missing; rows with with missing *annual income* accounts for 0.22% of the column total, therefore, will be replaced by the median. | ✅ |

### MISSING VALUE ASSESSMENT
The first data quality check focuses on identifying missing values within the dataset. Missing values can reduce the accuracy of the analyses, introduce bias, and affect business decisions. This assessment identifies the columns affected and the extent of missing data before deciding on the most appropriate treatment method.

### HANDLING MISSING VALUES
The missing value assessment identified two affected columns. Missing values in *emp_title* were retained because the field is not required for the analysis defined in the Business Requirements Document. Missing values in *annual_income* represented only 0.22% of the dataset and were filled with the median value to preserve the integrity of analysis involving borrowers income.