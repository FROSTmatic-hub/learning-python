# What are Arguments & Keyword Arguments in Python?
## *args — Any Number of Positional Arguments
- Normally, a function parameter accepts a specific number of arguments:
```py
def super_func(args):
    ...
```
- Calling `super_func(1, 2, 3, 4, 5)` causes an error because the function only has one parameter. 
-  To allow any number of positional arguments, use `*args`:
```py
def super_func(*args):
    print(args)
super_func(1, 2, 3, 4, 5)
# (1, 2, 3, 4, 5)
```
> Important: `args` is actually a tuple containing all positional arguments.
```py
def super_func(*args):
    return sum(args)

print(super_func(1, 2, 3, 4, 5))
# output 15
```
## **kwargs — Any Number of Keyword Arguments
- `**kwargs` allows a function to accept any number of keyword arguments.
```py
def super_func(**kwargs):
    print(kwargs)

super_func(num1=5, num2=10)
# output {'num1': 5, 'num2': 10}
```
> `kwargs` becomes a dictionary
## Using *args and **kwargs Together
- A function can accept both:
```py
def super_func(*args, **kwargs):
    ...
super_func(1, 2, 3, num1=5, num2=10)
```
- Python collects them separately:
    - `args → (1, 2, 3)`
    - `kwargs → {'num1': 5, 'num2': 10}`
```py
def super_func(*args, **kwargs):
    total = sum(args)
    for item in kwargs.values():
        total += item
    return total
print(super_func(1, 2, 3, num1=5, num2=10))
# output 21
```

