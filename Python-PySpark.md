```python
import findspark
findspark.init()

from pyspark.sql import SQLContext
from pyspark.sql import SparkSession
sqlContext = SQLContext(sc)



sc.stop()
```