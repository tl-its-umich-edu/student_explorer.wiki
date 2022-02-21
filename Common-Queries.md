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
```

3. Get the student explorer tool usage data for cohorts, based on event pattern of '/students/<student_uniqname>/':
```
select 
	se_usage.usage_count, mc.code, mc.`group`, mc.description 
from 
	management_cohort mc,
	(
		SELECT 
			count(*) as usage_count, YEAR(te.`timestamp`), ms.cohort_id as cohort_code
		FROM 
			tracking_event te, management_studentcohortmentor ms
		where 
			name='PageViewed'
			and note like '/students/%/'
			and note not like '%/class_sites/%'
			and replace(replace(note, '/students/', ''), '/', '') = ms.student_id 
			and YEAR(te.`timestamp`) = 2021
		GROUP BY YEAR(te.timestamp),
		-- , Month(te.timestamp), 
		ms.cohort_id
		order by usage_count desc
	) se_usage
where 
	mc.code  = se_usage.cohort_code
order by 
	se_usage.usage_count desc
```
4. average daily usage number per advisor user, group by cohort group

```
select avg(event_usage.event_count) as avg_daily_usage, year(event_date), mc.group
from management_cohort mc,
(
select count(*) as event_count, date(timestamp) as event_date, te.user_id as user_id, 
ms.cohort_id as cohort_id
from tracking_event te, management_studentcohortmentor ms
		where
			name='PageViewed'
			and note like '/students/%/'
			and note not like '%/class_sites/%'
			and replace(replace(note, '/students/', ''), '/', '') = ms.student_id
		group by date(timestamp), te.user_id, ms.cohort_id 
) event_usage
where mc.code = event_usage.cohort_id
group by year(event_date), mc.group 
order by year(event_date), mc.group

```

5. monthly usage data group by cohort group:
```
SELECT
	count(*) as usage_count, YEAR(te.`timestamp`), MONTH(te.`timestamp`)
	-- , DAY(te.`timestamp`) ,ms.cohort_id as cohort_code
FROM
	tracking_event te, management_studentcohortmentor ms
where
	name='PageViewed'
	and note like '/students/%/'
	and note not like '%/class_sites/%'
	and replace(replace(note, '/students/', ''), '/', '') = ms.student_id
	and YEAR(te.`timestamp`) >= 2016
GROUP BY YEAR(te.timestamp),
	Month(te.timestamp)
	-- ,ms.cohort_id
order by YEAR(te.timestamp),
	Month(te.timestamp)
```