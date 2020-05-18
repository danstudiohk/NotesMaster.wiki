### Basics SAS code
```sas
libname dat "//drive/path/";

data a;
set b;
if val >= 100;
run;

proc sql;
create table c as
select * 
from d
where e = f
group by g
having h >= 1 
;quit;

proc freq data = x;
table a*b nocum;
run;

proc sort data = y out = z nodupkey;
by col;
run;

%macro summary(a,b);
   /* code */
%mend;
%summary('year', 20);


%let dt1 = '01Jan2020'd
data _null_;
   call symput('dt2','01Jan2020'd);
run;
%put &dt1.  %dt2.;

```

### SAS vs python
- Simple SAS Data step tasks such as merging, sorting, and others work in the Python environment.

| sas                                                                                                                                                          | python                                                                                                                                                                                                           |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| %let myString = hello world ;                                                                                                                                | myString = "hello world"                                                                                                                                                                                         |
| %let myStringL = %length(&myString);                                                                                                                         | myStringL = len(myString)                                                                                                                                                                                        |
| %macro msg (name= ) ;<br> %put Hello World, my name is &name ;<br>%mend ;                                                                                    | def msg (name = ""):<br>    print ('Hello World, my name is " + name)                                                                                                                                            |
| myString = 'hello world' ;<br>ex1 = strip(myString) ;<br>ex2 = upcase(myString) ;<br>ex3 = find(myString, 'world') ;                                         | myString = 'hello world'<br>ex1 = myString.strip()<br>ex2 = myString.upper()<br>ex3 = myString.find('world')                                                                                                     |
| proc format ;<br> value $mymap 'M' = 'Male' 'F' = 'Female' ;<br>run ;<br>data test ;<br> sex1 = 'M' ;<br> sex = put (sex1, $mymap.) ;<br> put sex ;<br>run ; | mymap = {'M':'Male' , 'F':'Female'}<br>sex1 = mymap['M']<br>print (sex1)                                                                                                                                         |
| data two ; set one ; run ;                                                                                                                                   | df2 = df                                                                                                                                                                                                         |
| data sdtmct2 ;<br> set sdtmct ;<br> keep code codelistitem decode ;<br>run;                                                                                  | sdtmct2 = sdtmct[['Code','CodeListItem','Decode']] <br> sdtmct2 = sdtmct.drop(['Code','CodeListItem'], axis=1)<br>sdtmct2 = sdtmct.rename(columns={'Code':'SubmissionValueCode','CodeListItem':'SubmissionValue'}) |
| data c141663 ; <br> set sdtmct ; <br> if codelistcode eq 'C141663' ; <br>run;                                                                                | c141663 = sdtmct[sdtmct['CodeListCode'] == 'C141663']                                                                                                                                                            |
| data c141663 ; <br> set sdtmct ; <br> where find(codelistitem,'STR01')>0;<br>run;                                                                            | c141663 = sdtmct[sdtmct['CodeListItem'].str.find('STR01')>0]                                                                                                                                                     |
| proc sort data=AE ; <br> by USUBJID descending AETERM ; <br>run ;                                                                                            | AE.sort_values(by=['USUBJID','AETERM'],ascending=[False,True])                                                                                                                                                   |
| proc sort nodupkey data=VS out=vs2;<br> by usubjid vstestcd ;<br>run;                                                                                        | vs2=vs.drop_duplicates(subset=['usubjid','vstestcd'])                                                                                                                                                            |
| data ae2 ;<br> merge ae(in=inae) <br>       suppae(in=insupp where=(qnam eq 'qnam1')) ;<br> by usubjid ;<br> if inae ;<br>run;                               | ae2=pd.merge(ae,suppae[suppae['qnam']=='qnam1'],how='left',on='usubjid')                                                                                                                                                                                                                                                                                              



### Conversion of SAS Dataset to Dataframe in Python

```python
#Export Dataframe to SAS dataset
import saspy
# Create SAS session
sas = saspy.SASsession()
# Create SAS library
sas.saslib('test', path="C:/test")
# Convert Dataframe to SAS dataset
sas.dataframe2sasdata(df=sasdt, table='test2', libref='test') 
```

### replace value for multiple columns

```python
#replace 'No internet service' to No for the following columns
replace_cols = [ 'OnlineSecurity', 'OnlineBackup', 'DeviceProtection',
                'TechSupport','StreamingTV', 'StreamingMovies']
for i in replace_cols : 
    telcom[i]  = telcom[i].replace({'No internet service' : 'No'})
    
#replace values
telcom["SeniorCitizen"] = telcom["SeniorCitizen"].replace({1:"Yes",0:"No"})
```

### proc format with range
```python
#Tenure to categorical column
def tenure_lab(telcom) :
    
    if telcom["tenure"] <= 12 :
        return "Tenure_0-12"
    elif (telcom["tenure"] > 12) & (telcom["tenure"] <= 24 ):
        return "Tenure_12-24"
    elif (telcom["tenure"] > 24) & (telcom["tenure"] <= 48) :
        return "Tenure_24-48"
    elif (telcom["tenure"] > 48) & (telcom["tenure"] <= 60) :
        return "Tenure_48-60"
    elif telcom["tenure"] > 60 :
        return "Tenure_gt_60"
telcom["tenure_group"] = telcom.apply(lambda telcom:tenure_lab(telcom),
                                      axis = 1)
```

### data overview 

```python
print ("Rows     : " ,telcom.shape[0])
print ("Columns  : " ,telcom.shape[1])
print ("\nFeatures : \n" ,telcom.columns.tolist())
print ("\nMissing values :  ", telcom.isnull().sum().values.sum())
print ("\nUnique values :  \n",telcom.nunique())

```

https://www.pharmasug.org/proceedings/2019/AP/PharmaSUG-2019-AP-212.pdf

