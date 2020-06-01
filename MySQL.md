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