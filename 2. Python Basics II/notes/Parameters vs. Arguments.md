# What are Parameters vs. Arguments in Python?
## Parameters
- A parameter is a variable defined inside the function's parentheses.
```py
def say_hello(name, emoji):
    print(f"Hello {name} {emoji}")
# here name is a variable
# emoji is a variable
```
- Parameters act like variables that the function can use inside its code.
## Arguements
- An argument is the actual value we provide when calling the function.
```py
say_hello("Andre", "😜")
# Andre is an arguement
# emoji is an arguement
```
- Example:
```python
def say_hello(name, emoji):
    print(f"Hello {name} {emoji}")

say_hello("Dan", "😊")
say_hello("Emily", "😂")
#Output:
# Hello Dan 😊
# Hello Emily 😂
```

