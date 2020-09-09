> SQL UTC data conventions

```sql
SELECT 
  pa_date.timezone (to_timestamp('2020-03-29T03:00Z', 'yyyy-mm-dd"T"hh24:mi"Z"'), 'UTC', 'CET') Utc_Cet,
  pa_date.timezone (to_timestamp('2020-03-29T03:00', 'yyyy-mm-dd"T"hh24:mi'), 'CET', 'UTC') Cet_Utc
  FROM dual;
  -- 29-MAR-2020 05:00:00	29-MAR-2020 01:00:00
```

```java
Caused by: org.xml.sax.SAXException: Invalid DateFormat in Payload and should in Format:(yyyy-MM-dd'T'HH:mm). Unparseable date: "2020-03-29T02:00:00Z"
java.text.ParseException: Unparseable date: "2020-03-29T02:00:00Z"
SOL: dateFormat.setLenient(true);