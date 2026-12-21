# 👩🏻‍⚕️ Credit Card Fraud Analysis Case Study

## 📌 Solution

### 1. what is the accuracy percentage of credit card transaction?

````sql
SELECT Class, COUNT(*) AS number_of_transaction,
       CAST(100.0 * COUNT(*) / (SELECT COUNT(*) FROM creditcard) AS DECIMAL(6,3)) AS pct,
       ROUND(SUM(Amount),0) AS total_amount
FROM creditcard GROUP BY Class;
````
**Answer:**

<img width="447" height="90" alt="Fraud Pct" src="https://github.com/user-attachments/assets/1d45c8a5-f277-481b-baa3-e9a3da1ec269" />


There are 284,315 accurate transaction with represent 99.828% of total transactions.

***

### 2. What time period does the data cover?

````sql
SELECT 
	MIN(TRY_CONVERT(BIGINT,Time)) AS First_Second,
	MAX(TRY_CONVERT(BIGINT,Time)) AS Last_Second,
	MAX(TRY_CONVERT(BIGINT,Time))/3600 AS Hours_Covered
FROM creditcard;
````

**Answer:**

<img width="307" height="57" alt="Hours Covered" src="https://github.com/user-attachments/assets/2a37d9b0-bc07-449a-a61e-bc5e98eafb3b" />

 0 to 172,792 seconds = about 47 hours (2 days).
***

### 3. Is there missing or suspicious data?
````sql
SELECT
	SUM(CASE WHEN Amount IS NULL 
	THEN 1
	ELSE 0
	END) AS Missing_Values,
	SUM(CASE WHEN Amount < 0
	THEN 1
	ELSE 0
	END) AS Negative_values,
	SUM(CASE WHEN Amount = 0
	THEN 1
	ELSE 0
	END) AS Zero_Values
FROM creditcard;;
````
**Answer:**

<img width="342" height="55" alt="Zero values" src="https://github.com/user-attachments/assets/6f4815cc-121e-4ab6-b616-c71ae7207b9e" />

The median measurement per user is 2. 

***

### 4. Are there duplicate rows?

````sql
SELECT 
	(SELECT COUNT(*)
FROM creditcard)  AS All_Rows,

(SELECT 
	COUNT(*) 
FROM (SELECT DISTINCT * 
FROM creditcard)d) AS Unique_rows;

````
**Answer:**

<img width="185" height="50" alt="unique rows" src="https://github.com/user-attachments/assets/e9d12a01-05be-4854-8996-aa2232038856" />

284,807 rows vs 283,726 unique 

***

### 5. How much money is involved, and how much of it is fraud?

````sql
SELECT 
	ROUND(SUM(Amount),0) AS total_amount,
	SUM(CASE WHEN Class = 1
	THEN Amount
	ELSE 0
	END) AS Fraud_amount,
	CAST (100.0 *SUM(CASE WHEN Class = 1
	THEN Amount
	ELSE 0
	END)/ SUM(Amount) AS decimal(6,3))AS Fraud_pct
FROM creditcard;
````
**Answer:**

<img width="267" height="47" alt="Fraud" src="https://github.com/user-attachments/assets/b2831d32-4c1a-4fb9-942a-e97397c5b1d2" />

 Total = 25,162,590.01 | Fraud = 60,127.97 | Fraud = 0.239% of total value
 
***

### 6.Are fraud transactions bigger or smaller than normal ones?

````sql
SELECT 
	ROUND(AVG(Amount),2) AS AVG_Amount,
	ROUND(MIN(Amount),2) AS Min_Amount,
	ROUND(MAX(Amount),2) AS Max_Amount
FROM creditcard
GROUP BY Class;

````
**Answer:**

<img width="317" height="75" alt="Fraud1" src="https://github.com/user-attachments/assets/73c2f893-4832-4dcf-ab1d-4fa7eefc5ee2" />

Average: fraud 122.21 vs legit 88.29 | Largest: fraud 2,125.87 vs legit 25,691.16
Fraud is NOT mostly large transactions

***
### 7. What is the median amount for fraud vs legit?

````sql
SELECT DISTINCT Class,
	PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Amount) OVER(PARTITION BY Class) AS Median
FROM creditcard;
````

**Answer:**

<img width="121" height="70" alt="Median" src="https://github.com/user-attachments/assets/6d46cd98-a79c-4e7a-b0a3-0880f6f3abed" />

Median fraud = 9.25 vs median legit = 22.00.

***
### 8. What are the biggest 10 fraud losses?


````sql
SELECT 
	TOP 10 Time,
	Amount
FROM creditcard
WHERE Class =1
ORDER BY Amount DESC;
````
**Answer:**

<img width="155" height="242" alt="Top 10" src="https://github.com/user-attachments/assets/a21f9b8a-04b9-41af-8fc1-eed2ce798f17" />

Largest: 2,125.87, then 1,809.68, 1,504.93, 1,402.16, 1,389.56

***
### 9. For users that have blood pressure measurements, what is the median systolic/diastolic blood pressure values?

- First, we filter results to users with blood pressure measurements.
- Then, we find the median of systolic and diastolic measurements.

````sql
SELECT
  'blood_pressure' AS measure_name,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY systolic) AS systolic_median,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY diastolic) AS diastolic_median
FROM health.user_logs
WHERE measure = 'blood_pressure';
````
**Answer:**

<img width="721" alt="image" src="https://user-images.githubusercontent.com/81607668/128656051-4743b034-0170-40ee-9c1a-38025652c55e.png">

The median for systolic and diastolic are 126 and 79.

***
