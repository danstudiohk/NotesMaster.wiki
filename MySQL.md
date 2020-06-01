### User-Defined Variables
``` sql
-- Defined Variables
SET @v1 = 100;
SET @v2 = 'ABC';

-- Print Variables
SELECT @v1 @v2;
+------+------+
| @v1  | @v2  | 
+------+------+
|   100|ABC   |
+------+------+
```

### WITH (Common Table Expressions)
``` sql
with subtable as (
select a, b, sum(amount) as tot_amt 
from raw_table 
group by a, b
)

select * from subtable 
where a in ('A','B','C')

```