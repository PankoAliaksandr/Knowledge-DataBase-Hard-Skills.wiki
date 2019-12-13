# Sources
1. [Functions lead to poor performance](https://www.sqlservercentral.com/forums/topic/difference-between-udf-and-view)

2. [Stored Procedure VS Function in SQL Server](https://www.dotnettricks.com/learn/sqlserver/difference-between-stored-procedure-and-function-in-sql-server)

3. [Best practice in store procedures](https://www.c-sharpcorner.com/UploadFile/skumaar_mca/good-practices-to-write-the-stored-procedures-in-sql-server/)

# Article 1:
Both stored procedures and functions are database objects which contain a set of SQL statements to complete a task. In many ways, both are different from each other. In this article, we’re going to discuss the differences between stored procedures and functions.

## Stored Procedures
Stored Procedures are pre-compiled objects which are compiled for the first time and its compiled format is saved, which executes (compiled code) whenever it is called. For more about a stored procedure, please refer to the article Different types of Stored Procedure.

## Functions
* A function is compiled and executed every time whenever it is called. A function must return a value and cannot modify the data received as parameters. For more about functions, please refer to the article Different types of Functions.

* Basic Differences between Stored Procedure and Function in SQL Server
* The function must return a value but in Stored Procedure it is optional. Even a procedure can return zero or n values.

* Functions can have only input parameters for it whereas Procedures can have input or output parameters.

* Functions can be called from Procedure whereas Procedures cannot be called from a Function.

## Advance Differences between Stored Procedure and Function in SQL Server
* The procedure allows SELECT as well as DML(INSERT/UPDATE/DELETE) statement in it whereas Function allows only SELECT statement in it.

* Procedures cannot be utilized in a SELECT statement whereas Function can be embedded in a SELECT statement.

* Stored Procedures cannot be used in the SQL statements anywhere in the WHERE/HAVING/SELECT section whereas Function can be.

* Functions that return tables can be treated as another rowset. This can be used in JOINs with other tables.

* Inline Function can be though of as views that take parameters and can be used in JOINs and other Rowset operations.

* An exception can be handled by try-catch block in a Procedure whereas try-catch block cannot be used in a Function.

* We can use Transactions in Procedure whereas we can't use Transactions in Function.

## Summary
In this article, you learn the difference between Stored Procedure and Function. I hope after reading this article you will be able to understand BASIC as well as ADVANCE differences between Stored Procedure and Functions (UDF). Comments, criticism, and suggestions are always welcome.


# Article 2:
* Name objects meaningfully (like this CREATE PROCEDURE [dbo].**EmployeeSalaryCalculation**)
* Do not write the stored procedure name beginning with sp_. It is reserved for the system stored procedures in SQL Server and when the request comes to the SQL Server engine, it will be considerd to be a system stored procedure and looks for it in the master database. After it understands that this is a user defined stored procedure, it requires a bit more response time. So name the procedure name with another prefix such a proc_.
* Write the proper comments between the logics. So the others can understand quickly.
* To improve readability write all the SQL Server keywords in the CAPS letter (For example **SELECT, FROM and CREATE**) and use "pretty printer" approach. 
* Always try to declare the _DECLARATION_ and _initialization_ at the beginning of the stored procedure.
* It is not recommended to use more variables in the procedure. It will occupy more space in the memory.  
* Set the **SET NOCOUNT ON** option in the beginning of the stored procedure to avoid the unnecessary message like number of rows affected by the SQL Server.
* Try to avoid the temp table in the stored procedure. Stored procedures usually use a cached execution plan to increase the performance. When you use the temp table it will do the compilation every time.
* Do not use the select all columns (SELECT *) option; use only specific columns to query the result.
* Try to avoid the cursor in the stored procedure. It will consume more memories. It will degrade the performance of the stored procedure. Try to use the table variable and WHILE loop statement to iterate the query result set.
* Set the default value to the parameter and always set the size of the variable to be equivalent to or more than the table field column length. For example Name (10) in the table, but if you give Name(25) in the procedure then you will get the run time error time "string truncated  error".
* Use the _Try catch_ statement properly in the stored procedure to handle the errors in the runtime.
* Move the complex query into _views_.
* If you want to return the single column result then prefer to use the _output statement_ to return the result to the calling program rather than table result.
* Avoid the _sub-queries_ and use the **INNER JOIN**. Try to avoid the filtering condition in the where clause and it can be written in the joining time itself. When joins the table itself it will be filtered and it will filter again from the joined result table.
* Use the **SELECT TOP 1** in the exists condition checking.
* Do not do like this: **SELECT @name=name FROM employees WHERE name like '%rob%'**. This will give the run time error when returns more than one result. Use instead **SELECT TOP 1 @name=name FROM employees WHERE name like '%rob%'**. It is always recommended to use the TOP 1 in that case. The result may differ from what is  expected.
* Avoid the nested _IF _statements and ** use the CASE** statement. It will execute the matching part immediately.
* Dynamic Queries - Try to minimize the usage of dynamic queries. If you are using a dynamic query like: **SELECT * FROM mydb.dbo.emp where empid = @eid** then there is no problem. You can supply a value for the @eid parameter and there is no recompilation of the execution plan in the database cache.
* Use the **ORDER BY** and **DISTINCT**, **TOP** only when requires. The SQL Server engine will get the result first and it will do again the query execution for these operations.
* It is recommended to use a **Table variable** when the result set is small. It is always in the memory and when the limit exceeds it will be created as a table in the temp. But the temp table will be created on the temp database and that makes it slower.
* Use the **proper indexing** to the columns in the table. Do not create an index on the columns that are not used anywhere in the where clause. It will require an extra roundtrip to query the result.

## Advantages of the stored procedure:

* It will improve the execution. It will compile once and be stored as an object under the database. The same execution plan will be used for all the subsequent execution.
* It will reduce the network traffic. It will have only a few bytes of parameters. But the inline query will make more traffic.
* It will be stored in the SQL Server database and any number of applications which return in the multiple languages/application can utilizes the same stored procedure.
* The permission can be set to the stored procedure.
* The stored procedure can be changed the logics without redeploying the application in circumstances.
* The application developers can work in the front end and the SQL developers they can write the SQL Server. 


# Explanation of settings

## QUOTED_IDENTIFIER
This setting controls how quotation marks ".." are interpreted by the SQL compiler. When QUOTED_IDENTIFIER is ON then quotes are treated like brackets ([...]) and can be used to quote SQL object names like table names, column names, etc. When it is OFF (not recommended), then quotes are treated like apostrophes ('..') and can be used to quote text strings in SQL commands.

## ANSI_NULLS
This setting controls what happens when you try to use any comparison operator other than IS on NULL. When it is ON, these comparisons follow the standard which says that comparing to NULL always fails (because it isn't a value, it's a Flag) and returns FALSE. When this setting is OFF (really not recommended) you can sucessfully treat it like a value and use =, <>, etc. on it and get back TRUE as appropiate.

The proper way to handle this is to instead use the IS (ColumnValue IS NULL ..).

## CONCAT_NULL_YIELDS_NULL
This setting controls whether NULLs "Propogate" whn used in string expressions. When this setting is ON, it follows the standard and an expression like 'some string' + NULL .. always returns NULL. Thus, in a series of string concatenations, one NULL can cause the whole expression to return NULL. Turning this OFF (also, not recommended) will cause the NULLs to be treated like empty strings instead, so 'some string' + NULL just evaluates to 'some string'.

The proper way to handle this is with the COALESCE (or ISNULL) function: 'some string' + COALESCE(NULL, '') ...



# Function Example
```sql
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
-- =============================================
-- Author:  Panko Aliaksandr (paa)
-- Create date: 13.12.2019
-- Description: the output is a table, which contains the Relative (stock - benchmark) Returns (normal or log-returns) for a cash-adjusted timeseries. 
-- 
--  @ts_type: the ticker name like 'DTE GY Equity'
--  @indicatorid: the mnemonic, usually 'px_last'. The function calc.tvfBloombergAdjustedTimeseries uses this mnemonic to adjust the prices
--  @minDate: the first date we calculate the timeseries for (this date will not be returned)
--  @maxDate: the last date to be returned (this date will not be returned)
--  @useLogReturns: specifies which type of returns should be used (normal or log-returns)
--  @relativeTo: the benchmark name such as 'SMI Index' 
-- =============================================

ALTER FUNCTION [calc].[tvfBloombergReturnsTimeseriesNew]
(
   @ts_type        AS NVARCHAR (200) = 'DTE GY Equity',
   @indicatorId    AS NVARCHAR (80) = NULL,
   @minDate        AS DATE = NULL,
   @maxDate        AS DATE = NULL,
   @useLogReturns  AS BIT = 'false',
   @relativeTo nvarchar(50) = null
)
RETURNS TABLE
AS
RETURN 
/*
select * FROM tara.dbo.simtslookup lu inner join tara.dbo.SimTS ts
on lu.TS_ID=ts.ts_id where lu.simid=4413 and lu.ts_type = @relativeTo
*/
WITH stockAdjPrice AS
(
SELECT Datie,
	   DaysSinceMinDate,
	   RowNumber,
	   varAdjusted
FROM calc.tvfBloombergAdjustedTimeseries (@ts_type,
										  @indicatorId,
										  @minDate,
										  @maxDate,
										  0)
),
indexAdjValue AS
(
SELECT Datie,
	   DaysSinceMinDate,
	   RowNumber,
	   varAdjusted
FROM calc.tvfBloombergAdjustedTimeseries (@relativeTo,
										  @indicatorId,
										  @minDate,
										  @maxDate,
										  0)
),
joinedAdjPrice AS
(
SELECT ts1.Datie,
	   ts1.DaysSinceMinDate,
	   ts1.RowNumber,
	   ts1.varAdjusted AS priceTs,
	   ts2.varAdjusted AS priceTsLag1
FROM stockAdjPrice AS  ts1 INNER JOIN stockAdjPrice AS ts2 
ON ts1.RowNumber = ts2.RowNumber + 1
),
joinedAdjValue AS
(
SELECT ts1.Datie,
	   ts1.DaysSinceMinDate,
	   ts1.RowNumber,
	   ts1.varAdjusted AS priceTs,
	   ts2.varAdjusted AS priceTsLag1
FROM indexAdjValue AS  ts1 INNER JOIN indexAdjValue AS ts2 
ON ts1.RowNumber = ts2.RowNumber + 1
),
stockReturnsTable AS
(
SELECT Datie,
	   RowNumber,
	   DaysSinceMinDate,
	    CASE
		  WHEN @useLogReturns = 'false' THEN
			[priceTs] / [priceTsLag1]
		  ELSE
		    -- use log returns:  r = ln(R + 1)
			-- LOG() calculates natural logarithm 
			LOG (([priceTs] / [priceTsLag1]) + 1)
		  END [Return]

FROM joinedAdjPrice
),
indexReturnsTable AS
(
SELECT Datie,
	   RowNumber,
	   DaysSinceMinDate,
	    CASE
		  WHEN @useLogReturns = 'false' THEN
			[priceTs] / [priceTsLag1]
		  ELSE
		    -- use log returns:  r = ln(R + 1)
			-- LOG() calculates natural logarithm 
			LOG (([priceTs] / [priceTsLag1]) + 1)
		  END [Return]

FROM joinedAdjValue
),
joinedReturnsTable as
(
SELECT st.Datie,
	   st.RowNumber,
	   st.DaysSinceMinDate,
	   [StockReturn] = st.[Return],
	   [IndexReturn] = ind.[Return]
FROM stockReturnsTable AS  st INNER JOIN indexReturnsTable AS ind
ON st.Datie = ind.Datie
)
SELECT Datie,
	   RowNumber,
	   DaysSinceMinDate,
	   [StockRelativeReturn] = [StockReturn] - [IndexReturn]
FROM joinedReturnsTable
```