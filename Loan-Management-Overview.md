****Loan Management System****

Overview of the Project: The Loan Management System is an internal application designed to track the lifecycle of personal and business loans. It provides visibility into credit scores, interest rates, and approval statuses while maintaining clear records of EMI amounts and tenure.

****Business Rules****
* All loan applications must include a valid **customer_id** and **credit_score**.
* Interest rates are assigned based on credit risk and tenure.
* Monthly **emi_amount** is calculated based on the total loan amount and interest rate.
* Status updates (Pending/Approved) must be recorded with a corresponding date.

****Data Schema****
| Field Name | Data Type | Description |
|---|---|---|
| loan_id | INT| Unique identifier for each loan record. |
| customer_id | INT| Unique identifier for the borrower. |
| customer_name | VARCHAR| Full name of the applicant. |
 account_number | VARCHAR(20)| unique identifier assigned to specific account
| credit_score | INT| Borrower's credit rating at time of application. |
loan_type | VARCHAR|Category of the loan
| loan_amount | DECIMAL(15,2)| Total principal amount requested. |
| interest-rate | DECIMAL(5,2)| The annual percentage rate (APR). |
| tenure_years | INT| The duration of the loan in years. |
| emi_amount | DECIMAL(15,2)| The calculated monthly installment. |
| loan_status | VARCHAR(20)| Current state (e.g., Pending, Approved, Rejected). |
| applied_date | DATE| The date the application was submitted. |
approved_date |DATE| The date the application was approved