# 1. Datatypes-Boolean Assignment in Python

## 🎯 Aim
To write a Python program to assign `True` to a variable and print it.

## 🧠 Algorithm
1. Assign the value `True` to the variable `a`.
2. Print the value of `a`.
3. End the program.

## 🧾 Program
```py
a=True
print(a)
```

## Output
(Paste your output screenshot here)

## Result
Successfully wrote a Python program to assign a boolean value to a variable and print it.


# 2. Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `1 == True`.
2. Set variable `b` to the result of the expression `0 == False`.
3. Set variable `c` to the result of the expression `True + 5`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 🧾 Program
```py
a=(1==True)
b=(0==False)
c=True+5
d=False+9
print("a is",a)
print("b is",b)
print("c:",c)
print("d:",d)
```

## Output
(Paste your output screenshot here)

## Result
Successfully wrote a Python program that evaluates and prints the results of boolean and arithmetic expressions.


# 3. Rate of Interest Calculation in Python

## 🎯 Aim
To write a Python program to find the rate of interest based on the user given principle, time and simple interest.

## 🧠 Algorithm
1. Read the principle amount from the user and store it in `a`.
2. Read the time from the user and store it in `b`.
3. Read the simple interest from the user and store it in `c`.
4. Calculate the rate of interest using the formula `d = (c * 100) / a / b`.
5. Print the rate of interest rounded to 2 decimal places.
6. End the program.

## 🧾 Program
```py
a=float(input())
b=float(input())
c=float(input())
d=(c*100/a/b)
print(f"Rate of Interest : {d:.2f}")
```

## Output
(Paste your output screenshot here)

## Result
Successfully wrote a Python program to find the rate of interest using principle, time and simple interest.


# 4. Maximum of Two Numbers in Python

## 🎯 Aim
To write a Python program to find the maximum of two integer numbers using conditional statements.

## 🧠 Algorithm
1. Read the first integer from the user and store it in `a`.
2. Read the second integer from the user and store it in `b`.
3. Check if `a > b`.
   - If true, print `a` as the maximum.
   - Else, print `b` as the maximum.
4. End the program.

## 🧾 Program
```py
a=int(input())
b=int(input())
if a>b:
    print("The maximum of",a,"and",b,"is",a)
else:
    print("The maximum of",a,"and",b,"is",b)
```

## Output
(Paste your output screenshot here)

## Result
Successfully wrote a Python program to find the maximum of two integer numbers.


# 5. Smallest of Three Numbers in Python

## 🎯 Aim
To write a Python program to find the smallest among three integer numbers.

## 🧠 Algorithm
1. Read the first integer from the user and store it in `a`.
2. Read the second integer from the user and store it in `b`.
3. Read the third integer from the user and store it in `c`.
4. Find the smallest of the three using `min(a,b,c)` and store it in `smallest`.
5. Print the smallest number with the message.
6. End the program.

## 🧾 Program
```py
a=int(input())
b=int(input())
c=int(input())
smallest=min(a,b,c)
print(f"The Smallest  of the three a= {a} b= {b} c= {c} is {smallest}")
```

## Output
(Paste your output screenshot here)

## Result
Successfully wrote a Python program to find the smallest among three integer numbers.
