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
-- LIMIT 0 , 30 « Start row: 0, Number of rows: 30 
select DISTINCT salary from Emp order by salary DESC LIMIT 1,1; // 3,1 for 4th highest

select MAX(salary) from Emp where salary NOT IN (select MAX(salary) from Emp)
```

![](http://kosmiktechnologies.com/wp-content/uploads/2016/12/Joins-Tableau-custom-SQL-and-Alteryx.png)

----

 * [GROUP BY clause](http://srinivasgorantla.blogspot.com/2015/07/select-statement.html)

A short description of GROUP BY Clause

The GROUP BY clause can be used in a SELECT statement to collect data across multiple records and group the results by one or more columns. The aggregate function columns are not included in GROUP BY cluse, I mean to say the columns that used the aggregate function is not included in the GROUP BY cluse.

The HAVING cluse is used to filters the GROUP BY cluse.

Example:

```sql
SELECT columns1, columns2, SUM(columns3)
FROM Mytable
GROUP BY columns1, columns2
HAVING columns1>0
```

* [SQL CASE Statements](https://stackoverflow.com/a/63480/5081877) is the closest to IF in SQL and is supported on all versions of SQL Server

```sql
SELECT CASE <variable> 
            WHEN <value>      THEN <returnvalue>
            WHEN <othervalue> THEN <returnthis>
                              ELSE <returndefaultcase>
       END AS <newcolumnname>
FROM <table>
-- (OR ) To cast for appropriate type
SELECT CAST(CASE <variable> 
            WHEN <value>      THEN <returnvalue>
            WHEN <othervalue> THEN <returnthis>
            ELSE <returndefaultcase>
       END AS columnType) as <newcolumnname>
FROM <table>
```
---

> Get data form three tables.

Project_Module:

| P_ID | M_ID |
| :-- | :-- |
| 1 | 2 |
| 7 | 1 |

Project:

| P_ID | Name |
| :-- | :-- |
| 1 | Loing |
| 7 | Check Out |

Module:

| M_ID | Name |
| :-- | :-- |
| 2 | Possitive |
| 1 | Negative |

Outer Join [`example`](https://stackoverflow.com/a/18861438/5081877)
```sql
SELECT pm.`M_ID` , p.`NAME` , m.`NAME` 
FROM
`Project_Module` pm
JOIN  `Project`  p   ON ( pm.`P_ID` = p.`P_ID` ) 
JOIN  `Module`   m   ON ( pm.`M_ID` = m.`M_ID` ) 
WHERE pm.`P_ID` = 7
```

DUMP

```

SELECT `dom` FROM `objectTable` WHERE `pagename` = 'alstate' and `projectid` = '7' and `addedby` = '7' and `version` = (SELECT MAX(`version`) as maxvalue FROM `objectTable` WHERE `pagename` = 'alstate') LIMIT 0, 1


UPDATE `objectTable`, (SELECT `dom` as id FROM `objectTable` WHERE `pagename` = 'alstate' and `projectid` = '7' and `addedby` = '7' and `version` = (SELECT MAX(`version`) as maxvalue FROM `objectTable` WHERE `pagename` = 'alstate') LIMIT 0, 1) as crosscheck SET `dom` = '12121' WHERE crosscheck.id = '0' AND `pagename` = 'alstate'



UPDATE `objectTable`, 
(SELECT MAX(`version`) as maxvalue FROM `objectTable` WHERE `pagename` = 'alstate') as version ,
(SELECT `dom` as id FROM `objectTable` WHERE `pagename` = 'alstate' and `projectid` = '7' and `addedby` = '7' and `version` =  (SELECT MAX(`version`) as maxvalue FROM `objectTable` WHERE `pagename` = 'alstate') ) as crosscheck SET `dom` = '12121' WHERE crosscheck.id = '12121' AND `pagename` = 'alstate' AND `version` = version.maxvalue

UPDATE `objectTable`, (SELECT MAX(`version`) as maxvalue FROM `objectTable` WHERE `pagename` = ? ) as version, (SELECT `dom` as id FROM `objectTable` WHERE `pagename` = ? and `projectid` = ? and `addedby` = ? and `version` =  (SELECT MAX(`version`) as maxvalue FROM `objectrepository_temp` WHERE `pagename` = ?) ) as crosscheck SET `dom` = ? WHERE crosscheck.id = '0' AND `pagename` = ? AND `version` = version.maxvalue

```

#### SQL Statement using [Where clause with multiple values](https://stackoverflow.com/q/10012695/5081877)

```
 PersonName      SongName    Status 
 Holly           Highland    Complete
 Holly           Mech        Complete 
 Ryan            Highland    Complete
```


```sql
select songName from t where personName in ('Ryan', 'Holly') group by songName having count(distinct personName) = 2

select songName from t where personName in ('Ryan', 'Holly') and status = 'Complete'
```