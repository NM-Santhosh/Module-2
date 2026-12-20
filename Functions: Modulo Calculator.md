# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their *modulo* using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```python
def result(a, b):
    mod = a % b
    print(mod)
    return mod

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

result(a, b)
```

## Output
```text
Enter first number: 17
Enter second number: 5
2
```

## Result
The Python program successfully defines the `result(a, b)` function, computes the modulo using `%`, prints it, and returns the value.
