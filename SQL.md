### Basic

| SQL                                          | pandas                                |
|----------------------------------------------|---------------------------------------|
| select * from df                             | df                                    |
| select * from df limit 3                     | df.head(3)                            |
| select id from df <br> where sex= 'M'             | df[df.sex == 'M'].id                  |
| select id, type from df <br> where sex= 'M'       | df[df.sex == 'M']['id','type']        |
| select distinct id from df                   | df.id.unique()                        |
| select id, type from df <br> where a = 'A' <br> and b= 100 | df[(df.a == 'A') & (df.b== 100)]['id','type']  |
| select id, type from df <br> where a = 'A' <br> order by type desc | df[df.a == 'A'].sort_values('type',ascending=False) |
| select * from df <br> where a in ('A', 'B')       | df[df.a.isin(['A', 'B'])] |
| select * from df <br> where a not in ('A', 'B')   | df[~df.a.isin(['A', 'B'])] |