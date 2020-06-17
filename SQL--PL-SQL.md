#### Oracle Basics

```sql
alter session set nls_date_format = 'DD-MON-YYYY HH24:MI:SS';
-- ORA-01810: format code appears twice :: MM is for month, MI is for minute

-- DB_Name/SERVICE NAME/instance_name [XE]
-- https://docs.oracle.com/cd/B12037_01/java.101/b10979/urls.htm
-- jdbc:oracle:thin:@<server_host>:1521:<instance_name>
select name from V$database;  -- DB Name
select instance_name from v$instance; --
select sys_context('userenv','instance_name') from dual; -- Current Instance DB Name
select sys_context('userenv','db_name') from dual;

select ora_database_name from dual;
select * from global_name;

-- server_host
select sys_context('userenv', 'server_host') from dual;

-- User Instance
select user from dual;  -- User Name of Current User Instance

-- port : (ADDRESS=(PROTOCOL=TCP)(HOST=10.55.72.14)(PORT=1521))
select * from v$listener_network;

SELECT sys_context('USERENV', 'SID') FROM DUAL;
```

---


#### Procedures and Functions:

```sql
variable i number;
variable dbname varchar2(30);
begin
    :i:=dbms_utility.get_parameter_value('db_name',:i,:dbname);
  end;
-- PL/SQL procedure successfully completed.
print dbname;
```

```sql
-- Package Interface
create or replace
PACKAGE PA_SAMPLE
IS
TYPE ref_cur IS  REF  CURSOR;

FUNCTION function_test( cur_ref IN OUT ref_cur )   RETURN NUMBER;
PROCEDURE procedure_test(id IN NUMBER, cur_ref IN OUT ref_cur);	
END PA_SAMPLE;

-- Package Implementation of Interface
create or replace
PACKAGE BODY PA_SAMPLE
IS
FUNCTION function_test( cur_ref  IN OUT ref_cur) RETURN NUMBER
IS
  returnVal PLS_INTEGER         := 1;
  duplicateCount number;
    select count(*) into duplicateCount from YASH_INFO where name like %test%;
    
	if duplicateCount<>0 then 
	  OPEN cur_ref FOR SELECT ID, MSG FROM TABLE_TIME;
	else 
	  OPEN cur_ref for select null, null from dual;
	end if;
  
  RETURN returnVal;           
EXCEPTION
WHEN OTHERS THEN
  RETURN 0;  
END;

PROCEDURE procedure_test ( id IN NUMBER, cur_ref IN OUT ref_cur) 
AS
BEGIN
  OPEN test_OUT FOR SELECT ID, MSG FROM TABLE_TIME;
  -- CLOSE test_OUT;
END;

END PA_SAMPLE;  -- Package spec
```

> Load File form Local Path [`C:/Yash/MyServer.p12`]

```sql
update YASH_INFO t set t.name = 'MyServer.p12', t.BLOBFILE = empty_blob() where ID = 3;
commit;

-- PROCEDURE
DECLARE
   p_parameter_name   VARCHAR2 (100 BYTE) := 'MyServer.p12';
   src_file           BFILE;
   dst_temp_file           BLOB;
   lgh_file           BINARY_INTEGER;
BEGIN
  -- ORA-22285: non-existent directory or file for FILEOPEN operation
   src_file := BFILENAME ('C:/Yash/', p_parameter_name);
   SELECT t.BLOBFILE INTO dst_temp_file FROM YASH_INFO t WHERE t.name = p_parameter_name FOR UPDATE;
   -- open the file
   DBMS_LOB.fileopen (src_file, DBMS_LOB.file_readonly);
   -- determine length
   lgh_file := DBMS_LOB.getlength (src_file);
   -- read the file
   DBMS_LOB.loadfromfile (dst_temp_file, src_file, lgh_file);
   -- update the blob field
   UPDATE YASH_INFO t SET t.BLOBFILE = dst_temp_file WHERE t.name = p_parameter_name;
   -- close file
   DBMS_LOB.fileclose (src_file);
   COMMIT;
END;
/
```

----

#### [JPublisher](https://docs.oracle.com/cd/B12037_01/java.101/b10983/intro.htm)


This section illustrates a sample JPublisher translation of a simple object type. At this point, do not worry about the details of the code JPublisher generates. You can find more information about JPublisher input and output files, options, datatype mappings, and translation later in this chapter.

Create the object type employee:
```sql
CREATE TYPE employee AS OBJECT
(
    name       VARCHAR2(30),
    empno      INTEGER,
    deptno     NUMBER,
    hiredate   DATE,
    salary     REAL
);
```

The integer, number, and real types are all stored in the database as NUMBER types, but after translation, they have different representations in the Java program, based on your choice for the value of the -numbertypes option.

 * [JPublisher Examples](https://docs.oracle.com/cd/B10501_01/java.920/a96658/sampcode.htm)
 * [JPublisher Translations with Different Mappings](https://docs.oracle.com/cd/A87860_01/doc/java.817/a81357/sampcod1.htm)
 * [Unmarshalling an XML document to Oracle Object Type using JAXB annotations](https://stackoverflow.com/q/18779057/5081877)

------------

#### [Oracle / PLSQL: Creating a View](https://docs.oracle.com/cd/B19306_01/server.102/b14200/statements_8004.htm#i2102873):

```sql
CREATE OR REPLACE FORCE EDITIONABLE VIEW emp_view AS 
   SELECT last_name, salary*12 annual_salary
   FROM employees 
   WHERE department_id = 20;
   
DROP VIEW "emp_view";
```

> [What is a VIEW in Oracle?](https://www.techonthenet.com/oracle/views.php#:~:text=The%20syntax%20for%20the%20DROP,that%20you%20wish%20to%20drop.)
An Oracle VIEW, in essence, is a virtual table that does not physically exist. Rather, it is created by a query joining one or more tables.

#### [Granting Object Privileges](https://docs.oracle.com/cd/B19306_01/server.102/b14200/statements_9013.htm)

Use the GRANT statement to grant:
 * System privileges to users and roles.

 * CREATE USER and CREATE ROLE for definitions of local, global, and external privileges
 * Oracle Database Security Guide for information about other authorization methods and for information about [privileges](https://docs.oracle.com/cd/B19306_01/network.102/b14266/authoriz.htm#DBSEG124)
    <br />There are six major categories of privileges, some with significant subcategories:
	 * System, Schema Object, Table, View, Procedure, Type Privileges
 * REVOKE for information on revoking grants



```sql
SQL>GRANT GRANT ANY OBJECT PRIVILEGE TO u1; 
SQL> CONNECT u1/u1 
Connected. 
SQL> GRANT SELECT ON scott.t2 TO u2; 
SQL> SELECT GRANTEE, OWNER, GRANTOR, PRIVILEGE, GRANTABLE FROM DBA_TAB_PRIVS 
 WHERE TABLE_NAME = 'employees'; 

GRANTEE                        OWNER 
------------------------------ ------------------------------ 
GRANTOR                        PRIVILEGE                                GRA 
------------------------------ ---------------------------------------- --- 
U2                             SCOTT 
SCOTT                          SELECT                                   NO  
```

We can only 'execute' Functions/Procedures, Views are handled like tables. <sup>[StackPost ORA-02204](https://stackoverflow.com/a/4920758/5081877)</sup>


```sql
GRANT SELECT on "PMC_TDT_V_APLICACION_EMAIL" to "PMC_TDT_ROL_USR";

GRANT EXECUTE ON SCHEMA.DB_Object_NAME    TO "USER_ROLE";

GRANT DEBUG   ON SCHEMA.PACKAGE_NAME TO "USER_ROLE";
GRANT EXECUTE ON SCHEMA.PACKAGE_NAME TO "USER_ROLE";

-- ORA-02204: ALTER, INDEX and EXECUTE not allowed for views
GRANT SELECT  ON SCHEMA.VIEW_NAME TO "USER_ROLE";
```

------

> [How do I get textual contents from BLOB in Oracle SQL](https://stackoverflow.com/a/59753405/5081877)

Note: This is because, Oracle will not be able to handle the conversion of BLOB that is more than length 2000.

```sql
SELECT utl_raw.cast_to_varchar2(dbms_lob.substr(<YOUR_BLOB_FIELD>,2000,1)) as Blob2000Chars FROM <YOUR_TABLE>;

CREATE OR REPLACE FORCE EDITIONABLE VIEW <YOUR_TABLE_VIEW> ("Blob2000Chars", "ID")
AS
  SELECT
	UTL_RAW.CAST_TO_VARCHAR2(DBMS_LOB.SUBSTR(<YOUR_BLOB_FIELD>,2000,1)) as Blob2000Chars, ID
  FROM <YOUR_TABLE> where FILE_TYPE = 'xml'; -- txt,xml,
```

 