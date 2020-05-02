```python
import numpy as np
import pandas as pd

np.__version__
pd,__version__
```
### numpy
```python
# integer array
np.array([1, 4, 2, 5, 3])

# zero array
np.zeros(10, dtype=int)

# like range()
a = np.arange(3) #array([0, 1, 2])

# random seed
np.random.seed(0)  
x1 = np.random.randint(10, size=6)  # One-dimensional array
x2 = np.random.randint(10, size=(3, 4))  # Two-dimensional array
x3 = np.random.randint(10, size=(3, 4, 5))  # Three-dimensional array
print("x3 ndim: ", x3.ndim) #3
print("x3 shape:", x3.shape) #(3,4,5)
print("x3 size: ", x3.size) #60
print("dtype:", x3.dtype) #int64

# array([[3, 5, 2, 4],
#        [7, 6, 8, 8],
#        [1, 6, 7, 7]])
x2[2, -1] #7

# Array Slicing
x[start:stop:step]

# Copy array
x1_copy = x1.copy()

# Concatenation
x = np.array([1, 2, 3])
y = np.array([3, 2, 1])
np.concatenate([x, y]) #array([1, 2, 3, 3, 2, 1])

# absolute
np.abs(x) 

# Bining
bins = np.linspace(-5, 5, 20) # array from -5 to 5 step 20 

# Sort
np.sort(x) #quicksort algorithm
np.argsort(x)
np.sort(X, axis=0) # sort each column of X
np.sort(X, axis=1) # sort each row of X

```
#### arithmetic operators implemented in NumPy 
| Operator                                  | Equivalent ufunc | Description                         |  
|-------------------------------------------|------------------|-------------------------------------|
| +                                         | np.add           | Addition (e.g., 1 + 1 = 2)          |   
| -                                         | np.subtract      | Subtraction (e.g., 3 - 2 = 1)       |   
| -                                         | np.negative      | Unary negation (e.g., -2)           |   
| *                                         | np.multiply      | Multiplication (e.g., 2 * 3 = 6)    |   
| /                                         | np.divide        | Division (e.g., 3 / 2 = 1.5)        |   
| //                                        | np.floor_divide  | Floor division (e.g., 3 // 2 = 1)   |   
| **                                        | np.power         | Exponentiation (e.g., 2 ** 3 = 8)   |  
| %                                         | np.mod           | Modulus/remainder (e.g., 9 % 4 = 1) |  

#### aggregation functions
| Function Name | NaN-safe Version | Description                               |  
|---------------|------------------|-------------------------------------------|
| np.sum        | np.nansum        | Compute sum of elements                   |  
| np.prod       | np.nanprod       | Compute product of elements               |   
| np.mean       | np.nanmean       | Compute mean of elements                  |  
| np.std        | np.nanstd        | Compute standard deviation                |   
| np.var        | np.nanvar        | Compute variance                          |  
| np.min        | np.nanmin        | Find minimum value                        |  
| np.max        | np.nanmax        | Find maximum value                        |  
| np.argmin     | np.nanargmin     | Find index of minimum value               |   
| np.argmax     | np.nanargmax     | Find index of maximum value               |  
| np.median     | np.nanmedian     | Compute median of elements                |  
| np.percentile | np.nanpercentile | Compute rank-based statistics of elements |   
| np.any        | N/A              | Evaluate whether any elements are true    |   
| np.all        | N/A              | Evaluate whether all elements are true    |  

#### operator
| Operator | Equivalent ufunc | Operator | Equivalent ufunc |
|----------|------------------|----------|------------------|
| ==       | np.equal         | !=       | np.not_equal     |
| <        | np.less          | <=       | np.less_equal    |
| >        | np.greater       | >=       | np.greater_equal |
| &        | np.bitwise_and   | \|       | np.bitwise_or    |
| ^        | np.bitwise_xor   | ~        | np.bitwise_not   |

### pandas
```python
# one dimension array -> Series
# create by list
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                 index=['a', 'b', 'c', 'd'])
data['b'] # 0.5
# create by dict
population_dict = {'California': 38332521,
                   'Texas': 26448193,
                   'New York': 19651127,
                   'Florida': 19552860,
                   'Illinois': 12882135}
population = pd.Series(population_dict)
population['California']  # 38332521

# two-dimensional object -> DataFrame
states = pd.DataFrame({'population': population,
                       'area': area})
states.columns
states['area'] # return area column

# return only value in array
data.values

# transpose data
data.T

#index
data.iloc[:3, :2] # using the implicit Python-style index
data.loc[:'Illinois', :'pop'] # using the explicit index and column names
data.ix[:3, :'pop'] # hybrid of iloc and loc

```
| Python Operator | Pandas Method(s)           |
|-----------------|----------------------------|
| +               | add()                      |
| -               | sub(), subtract()          |
| *               | mul(), multiply()          |
| /               | truediv(), div(), divide() |
| //              | floordiv()                 |
| %               | mod()                      |
| **              | pow()                      |

```python
# Missing Data  -> NaN 
#isnull(): Generate a boolean mask indicating missing values
data.isnull() # return Boolean 

#notnull(): Opposite of isnull()
data[data.notnull()] # return all not null record

#dropna(): Return a filtered version of the data
data.dropna() # same as data[data.notnull()]

#fillna(): Return a copy of the data with missing values filled or imputed
data.fillna(0) # fill with 0
data.fillna(method='ffill') # fill with previous value (forward-fill)
data.fillna(method='bfill') # fill with next value (back-fill)

# Concatenation
pd.concat([ser1, ser2]) # append series
pd.concat([df1, df2]) # append dataframe
df1.append(df2) # append dataframe
pd.concat([df3, df4], axis='col') # join dataframe by index
pd.concat([df5, df6], join='inner') # append only when both dataframe with same columns

# make duplicate indices
y.index = x.index 
pd.concat([x, y], ignore_index=True) # Ignoring the index when appending
pd.concat([x, y], keys=['x', 'y']) # MultiIndex keys

# Merge
pd.merge(df1, df2) # automatically joins using the column both have as a key.
pd.merge(df1, df3, left_on="employee", right_on="name").drop('name', axis=1) # if the key is not same
pd.merge(df6, df7, how='inner') # inner join  
pd.merge(df6, df7, how='outer') # outer join
pd.merge(df6, df7, how='left') # left join
pd.merge(df6, df7, how='right') # right join
pd.merge(df8, df9, on="name", suffixes=["_L", "_R"]) # only join on name and the rest column will rename as XX_L and XX_R

```
aggregation function
| Aggregation      | Description                     |
|------------------|---------------------------------|
| count()          | Total number of items           |
| first(), last()  | First and last item             |
| mean(), median() | Mean and median                 |
| min(), max()     | Minimum and maximum             |
| std(), var()     | Standard deviation and variance |
| mad()            | Mean absolute deviation         |
| prod()           | Product of all items            |
| sum()            | Sum of all items                |

```python
# group by 
df.groupby('key')['value'].sum() # return sum of value group by key
df.groupby('key').aggregate(['min', np.median, max])   # return min, median & max of value group by key
df.groupby('key').aggregate({'data1': 'min','data2': 'max'})   # return min, max of value group by key (but renamed by dict)

# Filtering
df.filter(df['value'] > 4) # same as where clause

# Transformation
df.groupby('key').transform(lambda x: x - x.mean()) # return subtracting the group-wise mean

# apply method
def norm_by_data2(x):
    # x is a DataFrame of group values
    x['data1'] /= x['data2'].sum()
    return x
df.groupby('key').apply(norm_by_data2) 

# Pivot a level
df.unstack()
df.pivot_table('value', index='sex', columns='class')
df.pivot_table(index='sex', columns='class',
                    aggfunc={'survived':sum, 'fare':'mean'} , margins=True)  # with sub total

# Bining
age = pd.cut(df['age'], [0, 18, 25, 35, 45, 55, 65])
```

string method
|          |              |              |              |
|----------|--------------|--------------|--------------|
| len()    | lower()      | translate()  | islower()    |
| ljust()  | upper()      | startswith() | isupper()    |
| rjust()  | find()       | endswith()   | isnumeric()  |
| center() | rfind()      | isalnum()    | isdecimal()  |
| zfill()  | index()      | isalpha()    | split()      |
| strip()  | rindex()     | isdigit()    | rsplit()     |
| rstrip() | capitalize() | isspace()    | partition()  |
| lstrip() | swapcase()   | istitle()    | rpartition() |
| sum()    |              |              |              |

| Method          | Description                                                       |
|-----------------|-------------------------------------------------------------------|
| match()    | Call re.match() on each element, returning a boolean.                 |
| extract()  | Call re.match() on each element, returning matched groups as strings. |
| findall()  | Call re.findall() on each element                                     |
| replace()  | Replace occurrences of pattern with some other string                 |
| contains() | Call re.search() on each element, returning a boolean                 |
| count()    | Count occurrences of pattern                                          |
| split()    | Equivalent to str.split(), but accepts regexps                        |
| rsplit()   | Equivalent to str.rsplit(), but accepts regexps                       |
| get()           | Index each element                                                |
| slice()         | Slice each element                                                |
| slice_replace() | Replace slice in each element with passed value                   |
| cat()           | Concatenate strings                                               |
| repeat()        | Repeat values                                                     |
| normalize()     | Return Unicode form of string                                     |
| pad()           | Add whitespace to left, right, or both sides of strings           |
| wrap()          | Split long strings into lines with length less than a given width |
| join()          | Join strings in each element of the Series with passed separator  |
| get_dummies()   | extract dummy variables as a dataframe                            |