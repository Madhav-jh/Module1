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
<img width="252" height="126" alt="Screenshot 2026-12-20 211549" src="https://github.com/user-attachments/assets/e45233ca-cb5f-4e20-8df5-6d241d044ba3" />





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
<img width="216" height="173" alt="Screenshot 2026-12-20 211625" src="https://github.com/user-attachments/assets/413bc885-a308-41db-bbf2-6763856e5db2" />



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
<img width="460" height="190" alt="Screenshot 2026-12-20 211632" src="https://github.com/user-attachments/assets/5ce014c0-a7d8-4e35-aa7f-c81315d68bf5" />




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
<img width="526" height="176" alt="Screenshot 2026-12-20 211641" src="https://github.com/user-attachments/assets/144b5d8b-4c2a-470b-b700-e17667ec2c32" />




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
<img width="696" height="213" alt="Screenshot 2026-12-20 211648" src="https://github.com/user-attachments/assets/1bdd4768-2c22-4817-b9aa-124e402c6475" />



## Result
Successfully wrote a Python program to find the smallest among three integer numbers.
