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

### Procedure
``` sql
CREATE Procedure Procedure_Name
 (
 //Parameters
 )
 AS
 BEGIN
 SQL statements in stored procedures to update/retrieve records
 END
```

### Slowly Changing Dimensions
To track data changes
- Type 0 - The passive method
- Type 1 - Overwriting the old value
- Type 2 - Creating a new additional record (with version no OR start_date/end_date OR Current_flag
- Type 3 - Adding a new column (org_catergory and current_catergory)
- Type 4 - Using historical table (table with current value only and history table for changing data capture)
- Type 6 - Combine approaches of types 1,2,3 (1+2+3=6)