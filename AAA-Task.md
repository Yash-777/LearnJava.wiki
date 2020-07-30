```
https://stackoverflow.com/questions/12890967/show-all-dates-data-between-two-dates-if-no-row-exists-for-particular-date-then


select tr.created_date as date,sum(case when tr.is_trip_closed = 'false' then 1 else 0 end) opentrips,
                                                       sum(case when tr.is_trip_closed = 'true' then 1 else 0 end) closedtrips,
													   count(tr.is_trip_closed) as totalcount  from trip_details tr JOIN vehicle_details v
													   ON v.id = tr.vehicle_id 
													   WHERE v.rc_number = 'AP16XJ2318'  AND date_trunc('day',tr.created_date) >= to_date('10-06-2010','DD-MM-YYYY')
													   AND date_trunc('day',tr.created_date) <= to_date('27-07-2010','DD-MM-YYYY') group by tr.created_date
```