### import offline data to dataframe
```python
df = pd.read_pickle("data.pkl")
df = pd.read_csv('data.csv')
df = pd.read_excel('data.xlsx',sheet_name='data',header=1)
```

### pandasql
```python
from pandasql import sqldf
q="""SELECT DISTINCT tenure FROM df;"""
pysqldf = lambda q: sqldf(q, globals())
a_df = pysqldf(q)
```

### sqlalchemy (connect with query)
```python
import sqlalchemy as db
engine = db.create_engine('dialect+driver://user:pass@host:port/db')
connection = engine.connect()
metadata = db.MetaData()
census = db.Table('census', metadata, autoload=True, autoload_with=engine)
print(census.columns.keys())
print(repr(metadata.tables['census']))

query = db.select([census])
ResultProxy = connection.execute(query)
ResultSet = ResultProxy.fetchall()
df = pd.DataFrame(ResultSet)
df.columns = ResultSet[0].keys()

db.select([census]).where(census.columns.sex == 'F')
db.select([census.columns.state, census.columns.sex]).where(census.columns.state.in_(['Texas', 'New York']))
db.select([census]).where(db.and_(census.columns.state == 'California', census.columns.sex != 'M'))
db.select([census]).order_by(db.desc(census.columns.state), census.columns.pop2000)
db.select([db.func.sum(census.columns.pop2008)])
db.select([db.func.sum(census.columns.pop2008).label('pop2008'), census.columns.sex]).group_by(census.columns.sex)
db.select([census.columns.state.distinct()])

female_pop = db.func.sum(db.case([(census.columns.sex == 'F', census.columns.pop2000)],else_=0))
total_pop = db.cast(db.func.sum(census.columns.pop2000), db.Float)
db.select([female_pop/total_pop * 100])
select([census.columns.pop2008, state_fact.columns.abbreviation])
```


### sqlite3
```python
import sqlite3
conn = sqlite3.connect("database.db")
sqlite_db = create_engine('sqlite:///:memory:') # in-memory database
cur = conn.cursor()
#cur.execute("select * from airlines limit 5;")
#results = cur.fetchall()
#print(results)
#cur.close()
#conn.close()
df = pd.read_sql_query("select * from table limit 5;", conn)
```

### MySQL
```python
import pymysql
db = pymysql.connect("localhost","testuser","test123","TESTDB" )
cursor = db.cursor()
cursor.execute("SELECT VERSION()")
data = cursor.fetchone()
print ("Database version : %s " % data)
db.close()
```

### MongoDB
```python
from pymongo import MongoClient
client = MongoClient('<<MongoDB URL>>’)
db = client.business
db.reviews.find_one({'rating': 5})
```