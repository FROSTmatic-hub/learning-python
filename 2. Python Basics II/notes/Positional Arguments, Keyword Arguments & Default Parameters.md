# What are Positional Arguments, Keyword Arguments & Default Parameters in Python?
## Positional Arguments
- Positional arguments are arguments where the position/order matters.
```py
def say_hello(name, emoji):
    print(f"Hello {name} {emoji}")
say_hello("Andre", "😊")

# Andre goes to name variable
# 😊 goes to emoji variable
# if the order is wrong, python will still run the function but the values will be assigned incorrectly
```
## Keyword Arguments
- Keyword arguments let you explicitly specify which parameter should receive which value.
```py
def say_hello(name, emoji):
    print(f"Hello {name} {emoji}")
say_hello(emoji="😊", name="Bebe")
# here order does not matter, we are providing the keyword for python
```
## Default Parameters
- A default parameter is a parameter that already has a value assigned when the function is defined.
```py
def say_hello(name="Darth Vader", emoji="😡"):
    print(f"Hello {name} {emoji}")
say_hello()
# Hello Darth Vader 😡
# Because we didn't provide any arguments, so Python uses the default values.
say_hello("Bebe")
# here we gave the name variable "bebe" so "Darth Vader" changes to "bebe" but the emoji remains default
```


