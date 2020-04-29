### Data Types
```python
n = 100
s = "ABC"
l = [1, "a", 40]

# slicing
# string[a:b] / list[a:b] 
# from position a (included) to position b (excluded)
```



### Control Flow
```python
# if-elif-else
x = int(input("Please enter an integer: "))
if x < 0:
    x = 0
    print('Negative changed to zero')
elif x == 0:
    print('Zero')
elif x == 1:
    print('Single')
else:
    print('More')
```
```python
for i in range(5):
    print(i)
# 0
# 1
# 2
# 3
# 4
range(0, 10, 3)  
#   0, 3, 6, 9
a = ['Mary', 'had', 'a', 'little', 'lamb']
for i in range(len(a)):
    print(i, a[i])
# 0 Mary
# 1 had
# 2 a
# 3 little
# 4 lamb

break # breaks out of the innermost for or while loop
continue # for next iteration of the loop
pass # do nothing
```

### Function
```python
def func(var1, var2=100, *arguments, **keywords):
    """
    docstring
    """
    for arg in arguments:
        print(arg)
    print("-" * 40)
    for kw in keywords:
        print(kw, ":", keywords[kw])

print(func.__doc__) # show docstring
```

### Lambda Expressions
```python
def make_incrementor(n):
    return lambda x: x + n
f = make_incrementor(42)
f(0)
# 42
```

### List function
```python
list.append(x) # append another list
list.insert(i, x) # i is the position start from 0
list.remove(x) # remove item
list.pop([i]) # remove by position; list.pop() returns the last item in the list.
list.index(x[, start[, end]])
list.count(x) # Return the number of times x appears in the list.
list.sort()
list.copy() 
# List Comprehensions
squares = [x**2 for x in range(10)]
```

### Tuples
```python
# immutable sequence data
t = 12345, 54321, 'hello!'
```

### Sets
```python
# unordered collection with no duplicate elements
basket = {'apple', 'orange', 'apple', 'pear', 'orange', 'banana'}
basket = () # empty set
```

### Dictionaries
```python
tel = {'jack': 4098, 'sape': 4139}
tel['jack']
# 4098
dic = {} # empty dictionary
dict([('sape', 4139), ('guido', 4127), ('jack', 4098)])
dict(sape=4139, guido=4127, jack=4098)
# looping in dict
knights = {'gallahad': 'the pure', 'robin': 'the brave'}
for k, v in knights.items():
    print(k, v)
# gallahad the pure
# robin the brave
```

### Handling Exceptions
```python
while True:
    try:
        x = int(input("Please enter a number: "))
        break
    except ValueError:
        print("Oops!  That was no valid number.  Try again...")
```

### Classes
```python
class classname:
    def __init__(self, name):
        self.name = name

classname('Dan')
```


ref to https://docs.python.org/3/tutorial/index.html