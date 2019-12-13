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
* 1. Use proper indentation for the statements in SQL Server. It will improve the readability.
* 1. Write the proper comments between the logics. So the others can understand quickly.
* 1. Write all the SQL Server keywords in the CAPS letter. For example SELECT, FROM and CREATE.
* 1. Write the stored procedure name with full qualified names.

* 1. CREATE PROCEDURE [dbo].EmployeeSalaryCalculation
* 1.  
* 1. Always try to declare the DECLARATION and initialization at the beginning of the stored procedure.
* 1. It is not recommended to use more variables in the procedure. It will occupy more space in the memory.
* 1.  
* 1. Do not write the stored procedure name beginning with sp_. It is reserved for the system stored procedures in SQL Server and when the request comes to the SQL Server engine, it will be considerd to be a system stored procedure and looks for it in the master database. After it understands that this is a user defined stored procedure, it requires a bit more response time. So name the procedure name with another prefix such a proc_.
* 1. Set the SET NOCOUNT ON option in the beginning of the stored procedure to avoid the unnecessary message like number of rows affected by the SQL Server.
* 1. Try to avoid the temp table in the stored procedure. Stored procedures usually use a cached execution plan to increase the performance. When you use the temp table it will do the compilation every time.
* 1. Do not use the select all columns (SELECT *) option; use only specific columns to query the result.
* 1. Try to avoid the cursor in the stored procedure. It will consume more memories. It will degrade the performance of the stored procedure. Try to use the table variable and WHILE loop statement to iterate the query result set.
* 1. Set the default value to the parameter and always set the size of the variable to be equivalent to or more than the table field column length. For example Name (10) in the table, but if you give Name(25) in the procedure then you will get the run time error time "string truncated  error".
* 1. Use the Try catch statement properly in the stored procedure to handle the errors in the runtime.
* 1. Move the complex query into views.
* 1. If you want to return the single column result then prefer to use the output statement to return the result to the calling program rather than table result.
* 1. Avoid the sub-queries and use the INNER JOIN. Try to avoid the filtering condition in the where clause and it can be written in the joining time itself. When joins the table itself it will be filtered and it will filter again from the joined result table.
* 1. Use the SELECT TOP 1 in the exists condition checking.
* 1. Do not do like this:

* 1. SELECT @name=name FROM employees WHERE name like '%rob%'

* 1. This will give the run time error when returns more than one result.

* 1. SELECT TOP 1 @name=name FROM employees WHERE name like '%rob%'

* 1. It is always recommended to use the TOP 1 in that case. The result may differ from what is  expected.
* 1. Avoid the nested IF statements and use the CASE statement. It will execute the matching part immediately.
* 1. Dynamic Queries - Try to minimize the usage of dynamic queries. If you are using a dynamic query like: 

* 1. SELECT * FROM mydb.dbo.emp where empid = @eid then there is no problem.

* 1. You can supply a value for the @eid parameter and there is no recompilation of the execution plan in the database cache. But if you are using a SQL query like SELECT * FROM emp where empid = " + @eid and supply a parameter.
* 1.  
* 1. Use the ORDER BY and DISTINCT, TOP only when requires. The SQL Server engine will get the result first and it will do again the query execution for these operations.
* 1. It is recommended to use a Table variable when the result set is small. It is always in the memory and when the limit exceeds it will be created as a table in the temp. But the temp table will be created on the temp database and that makes it slower.
* 1. Use the proper indexing to the columns in the table. Do not create an index on the columns that are not used anywhere in the where clause. It will require an extra roundtrip to query the result.
* 1. Advantages of the stored procedure

* 1. It will improve the execution. It will compile once and be stored as an object under the database. The same execution plan will be used for all the subsequent execution.
* 1. It will reduce the network traffic. It will have only a few bytes of parameters. But the inline query will make more traffic.
* 1. It will be stored in the SQL Server database and any number of applications which return in the multiple languages/application can utilizes the same stored procedure.
* 1. The permission can be set to the stored procedure.
* 1. The stored procedure can be changed the logics without redeploying the application in circumstances.
* 1. The application developers can work in the front end and the SQL developers they can write the SQL Server. 