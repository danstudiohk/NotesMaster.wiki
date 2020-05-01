```python
import pandas as pd
import random
import findspark
findspark.init()
import pyspark
from pyspark import SparkConf
from pyspark.sql import SparkSession, SQLContext

sc = pyspark.SparkContext(appName="app")
sqlContext = SQLContext(sc)

# calcuate pi
num_samples = 10000000
def inside(p):     
  x, y = random.random(), random.random()
  return x*x + y*y < 1

count = sc.parallelize(range(0, num_samples)).filter(inside).count()

pi = 4 * count / num_samples
print(pi)

# Dataframe
d = [{'name': 'Alice', 'age': 1},{'name': 'Bob', 'age': 5}]
sdf = sqlContext.createDataFrame(d)
sdf.show() 

pdf = pd.DataFrame(d)
pdf.head()
sc.stop()

```