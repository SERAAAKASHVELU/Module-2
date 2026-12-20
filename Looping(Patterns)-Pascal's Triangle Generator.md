
# 🔺 Looping (Patterns): Pascal’s Triangle Generator in Python

This program generates Pascal’s Triangle using the number of rows provided by the user.

---

## 🎯 Aim

To write a Python program that generates Pascal’s Triangle. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop through each row, from 0 to the number of rows minus 1.
4. For each row:
   - Print spaces to shape the triangle.
   - Calculate each value using the formula:
     `C(n, k) = n! / (k! × (n - k)!)`
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program

```python
from math import comb

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    print(" " * (rows - n - 1), end="")

    for k in range(n + 1):
        print(comb(n, k), end=" ")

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

The program successfully generates Pascal’s Triangle for the number of rows entered by the user.
