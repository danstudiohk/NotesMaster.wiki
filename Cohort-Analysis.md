Cohort Analysis is a technique to see how variables change in different groups given different starting conditions (a cohort).

![](https://github.com/danstudiohk/NotesMaster/blob/master/img/cohort%20analysis.png)

### Table needed:
1. users level [id, timestamp]
2. activities level (transactions) [id, timestamp]


### get signup month
```sql
-- (user_id, cohort_month), each 
with cohort_items as (
  select
    date_trunc('month', U.timestamp)::date as cohort_month,
    id as user_id
  from users U
  order by 1, 2
)
```


### join transaction table to signup month
```sql
WITH user_activities as (
  select
    A.user_id,
    MONTH_DIFF(
      date_trunc('month', A.timestamp)::date,
      C.cohort_month
    ) as month_number
  from public.activities A
  left join cohort_items C ON A.user_id = C.user_id
  group by 1, 2
)
```

### get signup month customer size
```sql
-- (cohort_month, size)
with cohort_size as (
  select cohort_month, count(1) as num_users
  from cohort_items
  group by 1
  order by 1
)
```

### Full SQL code
```sql
-- (cohort_month, month_number, cnt)
with retention_table as (
  select
    C.cohort_month,
    A.month_number,
    count(1) as num_users
  from user_activities A
  left join cohort_items C ON A.user_id = C.user_id
  group by 1, 2
)
-- our final value: (cohort_month, size, month_number, percentage)
select
  B.cohort_month,
  S.num_users as total_users,
  B.month_number,
  B.num_users::float * 100 / S.num_users as percentage
from retention_table B
left join cohort_size S ON B.cohort_month = S.cohort_month
where B.cohort_month IS NOT NULL
order by 1, 3
```

![](https://github.com/danstudiohk/NotesMaster/blob/master/img/cohort_diagram.png)
