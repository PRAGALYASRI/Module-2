# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
a = int(input("Enter first integer: "))
b = int(input("Enter second integer: "))

f = lambda a, b: a + b
print(f(a, b))

## Output
Enter first integer: 10
Enter second integer: 25
35

## Result
The lambda function f takes two integer inputs a and b, computes their sum, and prints the result (for example, 10 + 25 gives 35).
