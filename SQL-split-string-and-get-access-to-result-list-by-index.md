The problem here that **STRING_SPLIT** function does not allow to address value by index

```SQL
WITH split_res_list as
( 
    SELECT value FROM STRING_SPLIT('part1 part2 part3', ' ')
),
split_res_list_with_index as 
(
    SELECT [value],
           ROW_NUMBER() OVER (ORDER BY [value] ASC) as [RowNumber]
    FROM split_res_list
)
SELECT * FROM split_res_list_with_index WHERE RowNumber = 2
```

Now you can work separately with each part!