Here is the list of frequently used queries for Student Explorer data:

1. The monthly count of certain event:

```
SELECT Count(te.name), Date(te.timestamp) 
FROM tracking_event te 
where name='PageViewed'
GROUP BY YEAR(te.timestamp), Month(te.timestamp) 
```