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