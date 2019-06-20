Tomcat JDBC: [As a Resource](https://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html#As_a_Resource) in `context.xml`.

#### [Database URLs and Database Specifiers](https://docs.oracle.com/cd/B28359_01/java.111/b31224/urls.htm#BEIJFHHB)

Database URLs are strings. The complete URL syntax is:
```
jdbc:oracle:driver_type:[username/password]@database_specifier
jdbc:mysql://localhost:3306/myDBName
```
The first part of the URL specifies which JDBC driver is to be used. The supported driver_type values are thin, oci, and kprb.

#### [Database Specifiers](https://docs.oracle.com/cd/B28359_01/java.111/b31224/urls.htm#BEIDHCBA)

 * _Oracle Net connection descriptor_ support `thin` driver.

```java
String url="jdbc:oracle:thin:@(DESCRIPTION=
	  (LOAD_BALANCE=on)
	(ADDRESS_LIST=
	  (ADDRESS=(PROTOCOL=TCP)(HOST=host1) (PORT=1521))
	 (ADDRESS=(PROTOCOL=TCP)(HOST=host2)(PORT=1521)))
	 (CONNECT_DATA=(SERVICE_NAME=service_name)))"
```

 * Thin-style service name
```java
"jdbc:oracle:thin:scott/tiger@//myhost:1521/myservicename"
```

---

[SID](https://docs.oracle.com/cd/B19306_01/network.102/b14213/tnsnames.htm#sthref755): Use the parameter SID to identify the Oracle8 database instance by its Oracle System Identifier (SID). If the database is Oracle9i or Oracle8, **use the SERVICE_NAME parameter rather than the SID parameter**.

Embed this parameter under the CONNECT_DATA parameter.

Example
```
net_service_name= 
 (DESCRIPTION=
   (ADDRESS=...)
   (ADDRESS=...)
   (CONNECT_DATA=
    (SID=sales)))
```
---


---

>> [accessToUnderlyingConnectionAllowed](http://tomee.apache.org/datasource-config.html#accessToUnderlyingConnectionAllowed)

```xml
<Resource name="jdbc/dbName" type="javax.sql.DataSource"
    username="scott" password="tiger" 
    url="jdbc:oracle:thin:@(DESCRIPTION=(ENABLE=BROKEN)
        (ADDRESS=(PROTOCOL=tcp)(PORT=1521)(HOST=host))(CONNECT_DATA=(SID=service_id_applets)))"
    driverClassName="oracle.jdbc.driver.OracleDriver" maxTotal="20" maxIdle="10"
    maxWaitMillis="5000" minEvictableIdleTimeMillis="300000"
    timeBetweenEvictionRunsMillis="600000" validationInterval="600000"
    validationQuery="select 1 from dual" testOnBorrow="true" auth="Container"
    accessToUnderlyingConnectionAllowed="true" />
```

If true the raw physical connection to the database can be accessed using the following construct:
```java
Connection conn = ds.getConnection();
Connection rawConn = ((DelegatingConnection) conn).getInnermostDelegate();
...
conn.close()
```
Default is false, because misbehaving programs can do harmfull things to the raw connection shuch as closing the raw connection or continuing to use the raw connection after it has been assigned to another logical connection. Be careful and only use when you need direct access to driver specific extensions.

> NOTE: Do NOT close the underlying connection, only the original logical connection wrapper.
