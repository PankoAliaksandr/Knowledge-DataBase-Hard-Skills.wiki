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