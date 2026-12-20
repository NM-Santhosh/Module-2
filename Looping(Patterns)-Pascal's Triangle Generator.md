# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from `0` to `n - 1` (where `n` is the number of rows).
4. For each row `i`:
   - Print appropriate leading spaces to center-align the triangle.
   - Compute and print values using the combination formula:
     $$C(i, k) = \frac{i!}{k!(i-k)!}$$
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program

```python
import math

n = int(input("Enter the number of rows: "))

for i in range(n):
    print(" " * (n - i - 1), end="")
    for k in range(i + 1):
        val = math.comb(i, k)
        print(val, end=" ")
    print()
```

## Sample Output

```text
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1 
```

## Result

The Python program successfully generates **Pascal's Triangle** for the user-specified number of rows using nested loops and the combination formula.
