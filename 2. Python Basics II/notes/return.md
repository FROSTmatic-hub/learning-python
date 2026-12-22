# What is the return statement in Python?
- The `return` keyword is one of the most important concepts when working with functions. 
- It allows a function to send a value back to the place where it was called.
## Functions Without return
- Example:
```py
def sum(num1, num2):
    num1 + num2
# if we call
print(sum(4, 5))
# we will get None
```
- If a function doesn't explicitly use `return`, Python automatically returns `None`.
## Using return
```py
def sum(num1, num2):
    return num1 + num2
print(sum(4, 5))
# output 9
```
- `return` does two important things:
    - Returns a value from the function.
    - Exits the function immediately.
## Returning a Value to a Variable
- The returned value can be stored in a variable:
```py
def sum(num1, num2):
    return num1 + num2
total = sum(10, 5)
print(total)
# 15
```
## return Immediately Exits the Function
- Anything after a return in the same function won't execute.
```py
def test():
    return 5
    print("Hello")
# hello will not be printed, because python will exit the function as soon as it reaches return
```
## Nested Functions
- Python also allows a function to be defined inside another function.
```py
def some():
    def another(num1, num2):
        return num1 + num2
    return another
```
- Here, `another()` is only defined, not executed. If some() returns another, you receive the function itself rather than its result. To actually execute it, you need to call it:
```py
total = some()(10, 20)
print(total)
# 30
```



