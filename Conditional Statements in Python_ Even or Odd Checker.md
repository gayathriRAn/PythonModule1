# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.
# 🧾 Program
```a=int(input("enter a number:"))
if a%2==0:
   print("EVEN")
else:
   print("ODD")   
```
## Output
```enter a number: 20
EVEN
enter a number: 3
ODD
```
## Result 
```
when a number divisible by 2 whose remainder is zero - it is even
when a number divisible by 2 whose remainder is one - it is odd
```


