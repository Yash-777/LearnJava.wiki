```
https://stackoverflow.com/questions/12890967/show-all-dates-data-between-two-dates-if-no-row-exists-for-particular-date-then


select tr.created_date as date,sum(case when tr.is_trip_closed = 'false' then 1 else 0 end) opentrips,
                                                       sum(case when tr.is_trip_closed = 'true' then 1 else 0 end) closedtrips,
													   count(tr.is_trip_closed) as totalcount  from trip_details tr JOIN vehicle_details v
													   ON v.id = tr.vehicle_id 
													   WHERE v.rc_number = 'AP16XJ2318'  AND date_trunc('day',tr.created_date) >= to_date('10-06-2010','DD-MM-YYYY')
													   AND date_trunc('day',tr.created_date) <= to_date('27-07-2010','DD-MM-YYYY') group by tr.created_date
```

----

```
https://www.oasis-open.org/committees/download.php/16790/wss-v1.1-spec-os-SOAPMessageSecurity.pdf
https://en.wikipedia.org/wiki/WS-Security

https://ws.apache.org/wss4j/config.html
https://www.w3.org/TR/xmldsig-core/#sec-Signature


https://www.researchgate.net/figure/WSS-SOAP-Message-Example_fig1_237436947
http://www.herongyang.com/Web-Services/WS-Security-Use-XML-Signature-and-Encryption.html

https://gist.github.com/RevenueGitHubAdmin?page=1
https://github.com/skrusche63/WSS-Client-for-Android
https://github.com/DinoChiesa/ApigeeEdge-Java-WsSec-Signature
https://github.com/tilln/jmeter-wssecurity
https://github.com/dhval/sample-ws-security-wss4j

https://www.soapui.org/docs/soapui-projects/ws-security/
```