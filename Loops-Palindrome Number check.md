## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a palindrome using a loop.

## 🧠 Algorithm
1. Get an integer from the user and assign it to `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize `rev` to `0` to store the reversed number.
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. Compare `rev` with `num`:
   - If they are equal, print that the number is a palindrome.
   - Otherwise, print that it is not a palindrome.

## 🧾 Program
```python
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a palindrome.")
else:
    print(num, "is not a palindrome.")
```

## Output
```text
Enter a number: 121
121 is a palindrome.
```

## Result
The program reverses the digits of the entered number using a `while` loop and checks whether the number is a palindrome.
