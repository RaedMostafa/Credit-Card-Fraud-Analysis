# 💳 Credit Card Fraud Analysis Case Study

Data Source: [Kaggel](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
 [Portfoilo](https://github.com/RaedMostafa/Portfolio-Guide)

## 📌 Questions & Solutions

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
FROM creditcard;
````
**Answer:**

<img width="342" height="55" alt="Zero values" src="https://github.com/user-attachments/assets/6f4815cc-121e-4ab6-b616-c71ae7207b9e" />

 missing | 0 negative | 1,825 zero-amount transactions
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

Median fraud = 9.25 vs median legit = 22.00. Fraud's average is higher only because of a few large cases; most fraud is small.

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
### 9.  Which amount ranges have the highest fraud rate?

````sql
WITH TransactionRanges AS(
		SELECT
            CASE WHEN Amount = 0    THEN '1) $0'
            WHEN Amount <= 1   THEN '2) $0.01 - 1'
            WHEN Amount <= 10  THEN '3) $1.01 - 10'
            WHEN Amount <= 50  THEN '4) $10.01 - 50'
            WHEN Amount <= 100 THEN '5) $50.01 - 100'
            WHEN Amount <= 200 THEN '6) $100.01 - 200'
            WHEN Amount <= 500 THEN '7) $200.01 - 500'
            WHEN Amount <= 1000 THEN '8) $500.01 - 1000'
            ELSE '9) Over $1000' END AS Amount_Range,
			Class 
		FROM creditcard)

		SELECT 
			Amount_Range,
			COUNT(*) AS Transactions,
			SUM(TRY_CONVERT(BIGINT,Class)) AS Fraud_Cases,
			CAST(100.0 * SUM(TRY_CONVERT (BIGINT,Class)) / COUNT(*) AS DECIMAL(8,3)) AS Fraud_Rate_Percent
		FROM TransactionRanges
		GROUP BY Amount_Range
		ORDER BY Amount_Range;
````
**Answer:**

<img width="435" height="222" alt="AVG fraud" src="https://github.com/user-attachments/assets/bdf90c6e-1f3c-428b-9c4e-3f3a6d8debab" />


 $0        			1,825 txn   27 fraud   1.479%   <- highest (8.6x average)
--   $0.01 - 1    28,667 txn  154 fraud   0.537%   <- 3x average
--   $1.01 - 10   69,772 txn   68 fraud   0.097%
--   $10.01 - 50  90,781 txn   57 fraud   0.063%   <- safest range
--   $50.01 - 100 37,254 txn   56 fraud   0.150%
--   $100.01 - 200 27,671 txn  45 fraud   0.163%
--   $200.01 - 500 19,695 txn  50 fraud   0.254%
--   $500.01 - 1000 6,202 txn  26 fraud   0.419%   <- 2.4x average
--   Over $1000    2,940 txn    9 fraud   0.306%

-- Risk is highest at the two extremes: tiny amounts and large amounts.
***

***
### 10.  Do fraudsters repeat the same amounts? 

````sql
SELECT TOP 5 Amount,
       SUM(Class) AS Fraud_Cases,
       COUNT(*)   AS All_Transactions
FROM creditcard
GROUP BY Amount
HAVING SUM(Class) > 0
ORDER BY Fraud_Cases DESC;
````
**Answer:**

<img width="262" height="130" alt="Fraud 2" src="https://github.com/user-attachments/assets/82f1cd5b-3849-4bd9-a59a-1ba8ffddb189" />


$1.00 = 113 fraud (of 13,688 txn) | $0.00 = 27 (of 1,825) | $99.99 = 27 (of 330)
--         $0.76 = 17 (of 2,998) | $0.77 = 10 (of 1,443)
--         23% of all fraud is exactly $1.00 -> likely small "test" charges. (A hypothesis, not proof.)



***
### 11.  Is fraud higher on day 1 or day 2?

````sql
SELECT Time / 86400 + 1 AS Day_No,
       COUNT(*) AS Transactions,
       SUM(Class) AS Fraud_Cases,
       CAST(100.0 * SUM(Class) / COUNT(*) AS DECIMAL(8,3)) AS Fraud_Rate_Percent
FROM creditcard
GROUP BY Time / 86400 + 1
ORDER BY Day_No;
````
**Answer:**

<img width="385" height="90" alt="Fraud 3" src="https://github.com/user-attachments/assets/b576cf7c-58f9-4f43-86a1-14a97cd39846" />


  Day 1 = 144,786 txn, 281 fraud (0.194%) | Day 2 = 140,021 txn, 211 fraud (0.151%).
--         Only 2 days of data, so this is not enough to call a trend.
***

### 12.  Is fraud higher on day 1 or day 2?

````sql
SELECT Time / 86400 + 1 AS Day_No,
       COUNT(*) AS Transactions,
       SUM(Class) AS Fraud_Cases,
       CAST(100.0 * SUM(Class) / COUNT(*) AS DECIMAL(8,3)) AS Fraud_Rate_Percent
FROM creditcard
GROUP BY Time / 86400 + 1
ORDER BY Day_No;
````
**Answer:**
<img width="385" height="90" alt="Fraud 3" src="https://github.com/user-attachments/assets/b576cf7c-58f9-4f43-86a1-14a97cd39846" />


  Day 1 = 144,786 txn, 281 fraud (0.194%) | Day 2 = 140,021 txn, 211 fraud (0.151%).
--         Only 2 days of data, so this is not enough to call a trend.
***
