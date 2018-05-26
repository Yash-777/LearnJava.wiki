 * Select
```sql
SELECT * FROM TABLENAME WHERE column in ('val1','val2','val3')
SELECT * FROM TABLENAME WHERE column like '%val1'
```

 * Update with Select

```sql
UPDATE TABLE_NAME,
  ( SELECT MAX(versionColumn) as max from TABLE2 where column='Someval') as outcome
  SET
  columnChange = 'val'
  WHERE
  version = outcome.max and id = 7
```

 * Second Highest salary

```sql
select salary from Emp order by DEC LIMIT 1,1; // 3,1 for 4th highest

select MAX(salary) from Emp where salary NOT IN (select MAX(salary) from Emp)
```

![](http://kosmiktechnologies.com/wp-content/uploads/2016/12/Joins-Tableau-custom-SQL-and-Alteryx.png)