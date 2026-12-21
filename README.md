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

### 6. What is the number and percentage of the active user base who have logged blood glucose measurements?

````sql
SELECT
  measure,
  COUNT(DISTINCT id) AS unique_blood_glucose_user,
  ROUND(100 * COUNT(DISTINCT id)::NUMERIC / SUM(COUNT(DISTINCT id)) OVER (),2) AS blood_glucose_percentage
FROM health.user_logs
GROUP BY measure;
````
**Answer:**

<img width="750" alt="image" src="https://user-images.githubusercontent.com/81607668/128626812-8358e599-6025-41ca-81ea-31679997a922.png">

There are 325 users or 40% of user base who have logged blood glucose measurements.
***
### 7. What is the number and percentage of the active user base who have at least 2 types of measurements?

````sql
WITH measure_more_than_2 AS (
SELECT *
FROM user_measure_count
WHERE unique_measure_count >= 2)

SELECT
  COUNT(DISTINCT m.id) AS unique_user,
  ROUND(100 * COUNT(DISTINCT m.id)::numeric / COUNT(DISTINCT u.id),2) AS unique_user_percentage
FROM user_measure_count AS u
LEFT JOIN measure_more_than_2 AS m
  ON u.id = m.id;
````

**Answer:**

<img width="423" alt="image" src="https://user-images.githubusercontent.com/81607668/128656551-59b2ef0e-e35b-477f-9fa3-4ff4424e6d2e.png">

Out of 554 active users, 204 users have at least 2 types of measurements making up 37% of total active user base.
***
### 8. What is the number and percentage of the active user base who have all 3 measures - blood glucose, weight and blood pressure?

- First thing we will do is to create a `CTE` with results filtered to users with all measures.
- Then, we perform a `LEFT JOIN` on the user_measure_count and all_measures `CTE` meaning, we will retrieve all records in user_measure_count and matching records from all_measures `CTE`. 

````sql
WITH all_measures AS (
SELECT *
FROM user_measure_count
WHERE unique_measure_count = 3)

SELECT
  COUNT(DISTINCT m.id) AS unique_user,
  ROUND(COUNT(DISTINCT m.id)::numeric / COUNT(DISTINCT u.id),2) AS unique_user_percentage
FROM user_measure_count AS u
LEFT JOIN all_measures AS m
  ON u.id = m.id;
````
**Answer:**

<img width="434" alt="image" src="https://user-images.githubusercontent.com/81607668/128656575-ac81483f-2716-4820-8cf2-8acd35053278.png">

Out of 554 active users, 50 users have taken all 3 measures making up 9% of total active user base.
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
