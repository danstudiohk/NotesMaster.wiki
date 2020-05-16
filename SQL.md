### Basic

| SQL                                          | pandas                                |
|----------------------------------------------|---------------------------------------|
| select * from df                             | df                                    |
| select * from df limit 3                     | df.head(3)                            |
| select id from df where sex= 'M'             | df[df.sex == 'M'].id                  |
| select id, type from df where sex= 'M'       | df[df.sex == 'M']['id','type']        |
| select distinct id from df                   | df.id.unique()                        |
| select id, type from df <br> where a = 'A' <br> and b= 100 | df[(df.a == 'A') & (df.b== 100)]['id','type']  |