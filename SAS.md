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