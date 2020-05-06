### Comment Block
- using Better Comments
``` python
"""A module-level docstring

Notice the comment above the docstring specifying the encoding.
Docstrings do appear in the bytecode, so you can access this through
the ``__doc__`` attribute. This is also what you'll see if you call
help() on a module or any other Python object.
"""

# Explanation statement
# * Important information is highlighted 
# ! Deprecated method, do not use
# ? Should this method be exposed in the public API?
# TODO: need to confirm with user on the logic
```

### Naming Rules
* Avoid using names that are too general or too wordy
* Constant names must be fully capitalized e.g. INDEX = 1.7
* Function names should be all lower case e.g. check_5_digits
* Class names should follow the UpperCaseCamelCase convention e.g. ExtractData
* Non-public method should begin with a single underscore e.g. _check_str


### Code Layout
```python
# Surround top-level functions and classes with two blank lines.
class MyFirstClass:
    # Surround method definitions inside classes with a single blank line. I
    def first_method(self):
        return None

    def second_method(self):
        return None


class MySecondClass:
    pass


def top_level_function():
    return None
```

* lines should be limited to 79 characters
* avoiding line wrapping

```python
total = (first_variable
         + second_variable
         - third_variable)

from mypkg import example1, \
    example2, example3
```


reference: https://realpython.com/python-pep8/
