
``` SQL
SELECT ... FROM ... WHERE ...   
INSERT INTO ... VALUES ...  
UPDATE ... SET ... WHERE ...  
DELETE FROM ... WHERE ...  
```

| SQL                                          | pandas                                |
|----------------------------------------------|---------------------------------------|
| select * from df                             | df                                    |
| select * from df limit 3                     | df.head(3)                            |
| select distinct id from df                   | df.id.unique()   OR df.drop_duplicates()   |
| select id from df <br> where sex= 'M'             | df[df.sex == 'M'].id                  |
| select id, type from df <br> where sex= 'M'       | df[df.sex == 'M']['id','type']        |
| select id, type from df <br> where a = 'A' <br> and b= 100 | df[(df.a == 'A') & (df.b== 100)]['id','type']  |
| select id, type from df <br> where a = 'A' <br> order by type desc | df[df.a == 'A'].sort_values('type',ascending=False) 
| select * from df <br> where a in ('A', 'B')       | df[df.a.isin(['A', 'B'])] |
| select * from df <br> where a not in ('A', 'B')   | df[~df.a.isin(['A', 'B'])] |
| select * from df <br> where a >= b | df[df.A > df.B] <br> df.query('A > B') |
| select id, sex, count(*) from df <br> group by id, sex | df.groupby(['id', 'sex']).size() |
| select id from df <br> order by size desc limit 20 offset 10 | df.nlargest(20, columns='size').tail(10) |
| select max(size ), min(size ), avg(size ), median(size ) from df | df.agg({'size ': ['min', 'max', 'mean', 'median']}) |
| select * from df_a join df_b on a.id = b.id | df_a.merge(df_b, left_on='id', right_on='id', how='inner')
| select * from df_a left join df_b on a.id = b.id | df_a.merge(df_b, left_on='id', right_on='id', how='left')
| select * from df_a right join df_b on a.id = b.id | df_a.merge(df_b, left_on='id', right_on='id', how='right')
| select * from df_a outer join df_b on a.id = b.id | df_a.merge(df_b, left_on='id', right_on='id', how='outer ')
| select * from df_a union all select * from df_b | pd.concat(df_a, df_b) |
| row number() over(partition by customer_id order by order_date) | orders.groupby(['Customer ID'])['Order Date'].rank(method='first')  |
| rank() over(partition by customer_id order by order_date)| orders.groupby(['Customer ID'])['Order Date'].rank(method='min') |
| dense_rank() over(partition by customer_id order by order_date) | orders.groupby(['Customer ID'])['Order Date'].rank(method='dense') |
| SUM(...) over(partition by ... order by .. rows unbounded preceding) | orders.groupby(['Customer ID', 'Order Month'])['Amount Paid (£)'].cumsum() |
|avg(amount_paid) over(partition by customer_id, order_month) | orders.groupby(['Customer ID', 'Order Month'])['Amount Paid (£)'].transform('mean').round(1) |
|lag(adj_close, 1) over(partition by symbol order by date)|stocks.groupby('Symbol')['Adj Close'].shift(-1)|
|lag(adj_close, 7) over(partition by symbol order by date)|stocks.groupby('Symbol')['Adj Close'].shift(-7)|
|[(Adj Close / Lag1) - 1] x 100 as chg|stocks.groupby('Symbol')['Adj Close'].pct_change(-1).round(2)|

