# Initial version
Let's assume you have long and complicated query is there any way to make it more readable and easy-to-maintain? Yes!

```sql
SELECT r.Datie,
       r.RowNumber,
       r.DaysSinceMinDate,
       [Return] = r.[varAdjusted] / p.[varAdjusted]
FROM (SELECT *
        FROM calc.tvfBloombergAdjustedTimeseries ('DTE GY Equity',
                                                'px_last',
                                                '2018-05-17',
                                                '2019-05-18',
                                                0)) r
    INNER JOIN (SELECT *
                    FROM calc.tvfBloombergAdjustedTimeseries ('DTE GY Equity',
                                                'px_last',
                                                '2018-05-17',
                                                '2019-05-18',
                                                0)) p
        ON r.rownumber = p.rownumber + 1

```

# Improved version
```sql
WITH adjTs1 AS
(
SELECT Datie,
       DaysSinceMinDate,
       RowNumber,
       varAdjusted
FROM calc.tvfBloombergAdjustedTimeseries ('DTE GY Equity',
					  'px_last',
					  '2018-05-17',
					  '2019-05-18',
					  0)
),
joinedAdjTs AS
(
SELECT  ts1.Datie,
        ts1.DaysSinceMinDate,
	ts1.RowNumber,
	ts1.varAdjusted AS returnsTs,
	ts2.varAdjusted AS returnsTsLag1
FROM adjTs1 AS  ts1 INNER JOIN adjTs1 AS ts2 
ON ts1.RowNumber = ts2.RowNumber + 1
)
SELECT  joinedAdjTs.Datie,
	joinedAdjTs.RowNumber,
	joinedAdjTs.DaysSinceMinDate,
	[Return] = [returnsTs] / [returnsTsLag1]
	-- same as: returnsTs / returnsTsLag1 as 'Return'
FROM joinedAdjTs
```
# What has been improved?
1. Don't use *, instead use only required field names
2. Use **WITH** alis_name **AS** (select statement) - this significantly improves readability
3. Pay attention to this construction **[Return] = [returnsTs] / [returnsTsLag1]**. It allows to use names which are keywords in sql as well as spaces in names. Moreover, this construction is even more intuitive than  **returnsTs / returnsTsLag1 as 'Return'**

**Note:** This can be also used in user-defined functions

Moreover, **WITH** allows you to splite difficult calculations into smaller parts and later just select from several tables like this:
```sql
WITH stockAdjPrice AS......
....main part....,
	[power] AS
	(
		-- [power] = 1/number of years in a holding period = 1/allDays/365 = 365/allDays
		SELECT 365.0 / MAX(DaysSinceMinDate) AS [power] FROM stockReturnsTable
	),
	totalReturn AS
	(
		--EXP(SUM(LOG())) is the same as prod() = (1 + total_return)
		SELECT EXP(SUM(LOG(1 + [return]))) AS totalReturn FROM stockReturnsTable
	)
SELECT [date], [DaysSinceMinDate], POWER(totalReturn, [power]) - 1
FROM stockReturnsTable, [power], totalReturn
```