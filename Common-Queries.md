Here is the list of frequently used queries for Student Explorer data:

1. The monthly count of certain event:

```
SELECT Count(te.name), Date(te.timestamp) 
FROM tracking_event te 
where name='PageViewed'
GROUP BY YEAR(te.timestamp), Month(te.timestamp) 
```

2. Get assignment data count for Math courses:
```
SELECT count(*) AS assignment_count, dcs.CLASS_SITE_DES 
FROM CNLYR002.FC_STDNT_CLASS_ASSGN fsca, CNLYR002.DM_CLASS_SITE dcs
WHERE lower(dcs.CLASS_SITE_DES) LIKE '%math%' 
AND fsca.CLASS_SITE_KEY = dcs.CLASS_SITE_KEY 
GROUP BY dcs.CLASS_SITE_DES 
ORDER BY dcs.CLASS_SITE_DES DESC2
```