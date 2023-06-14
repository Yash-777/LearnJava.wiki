
#### [MySQL Workbench](https://dev.mysql.com/doc/workbench/en/)

#### Configuring MySQL Workbench

1. Open [MySQL Workbench](https://wiki.hostek.com/MySQL_Workbench) on your local machine

| Click on the (+) icon | Fill in the connection details and you can optionally store your password in the vault. |
| :-- | :-- |
| <img alt="Mysqlworkbench.png" src="https://wiki.hostek.com/images/1/13/Mysqlworkbench.png" width="350" height="232"> | <img alt="Mysqlworkbenchlogin.png" src="https://dev.mysql.com/doc/workbench/en/images/wb-getting-started-tutorial-setup-new-connection-final.png" width="450" height="250"> |

#### [Visual SQL Editor](https://dev.mysql.com/doc/workbench/en/wb-sql-editor.html)

<img src="https://dev.mysql.com/doc/workbench/en/images/wb-visual-sql-editor.png" width="450" height="250">

#### MySQL Table Editor [Main Editor Window]()

<img src="https://dev.mysql.com/doc/workbench/en/images/wb-table-editor-overview.png" width="450" height="250">

----


#### Database Design and Modeling [Reverse Engineering a Live Database](https://dev.mysql.com/doc/workbench/en/wb-reverse-engineer-live.html)

To reverse-engineer a live database, click `Database` and then `Reverse Engineer` from the menu.

Bug [100540](https://bugs.mysql.com/bug.php?id=100540) : _**ERROR: (0, 7) "My_Table" is not valid at this position for this server version, expecting an identifier**_

**SQL-MODE** = **`REAL_AS_FLOAT,PIPES_AS_CONCAT,IGNORE_SPACE,ONLY_FULL_GROUP_BY`** - Add this in `Reverse Engineer Database Wizard` `Connection Options` Advanced tab add SQL-Mode property value.



![](https://github.com/Yash-777/LearnJava/blob/master/Wiki_Images/MySQL%20EER%20Diagram.png)

<img alt="" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Dbd4_ss_simplemodel.png/220px-Dbd4_ss_simplemodel.png" width="220" height="176">

----

> [Error Code: 1175 You are using safe update mode](https://ivanderevianko.com/2019/11/fix-error-code-1175-you-are-using-safe-update-mode)

```sql
-- disable safe update mode
SET SQL_SAFE_UPDATES=0;
-- execute update statement
UPDATE table SET column='value';
-- enable safe update mode
SET SQL_SAFE_UPDATES=1;
```

> MySQL - SET FOREIGN_KEY_CHECKS - Check or Not Foreign Key Constraints

```sql
-- Specify to check foreign key constraints (this is the default)
SET FOREIGN_KEY_CHECKS = 1;
 
-- Do not check foreign key constraints
SET FOREIGN_KEY_CHECKS = 0;
SET GLOBAL FOREIGN_KEY_CHECKS=0;
```