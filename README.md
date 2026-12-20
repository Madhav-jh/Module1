# Module 1: Python Programming Lab

A single, deployment-ready README containing the **aim, procedure (algorithm), Python program, sample output, and result** for all five Module 1 exercises.

> **Note:** The five exercise pages in this repository provide aims and algorithms, but their program/output sections are empty. The executable code and sample outputs below are completed examples aligned with those descriptions. Outputs for input-based programs are illustrative.

## Contents
1. [Boolean Expression Evaluation](#1-boolean-expression-evaluation)
2. [Character Literals](#2-character-literals)
3. [Complex Number Creation](#3-complex-number-creation)
4. [Read and Print a String](#4-read-and-print-a-string)
5. [Even or Odd Checker](#5-even-or-odd-checker)

## Requirements and execution
- Python 3
- Copy a program to a `.py` file and run `python filename.py` (or `python3 filename.py`, depending on your system).
- No third-party packages are needed.

---

## 1. Boolean Expression Evaluation

### Aim
To write a Python program that evaluates and prints the results of Boolean comparisons and arithmetic expressions involving `True` and `False`.

### Procedure / Algorithm
1. Evaluate `0 == True` and store the result in `a`.
2. Evaluate `False == False` and store the result in `b`.
3. Evaluate `True + True` and store the result in `c`.
4. Evaluate `False + 9` and store the result in `d`.
5. Display all four results with labels.

### Program
```python
a = (0 == True)
b = (False == False)
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

### Sample Output
```text
a is False
b is True
c: 2
d: 9
```

### Result
Boolean comparisons and arithmetic expressions were evaluated and displayed successfully.

---

## 2. Character Literals

### Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

### Procedure / Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.
3. End the program.

### Program
```python
print('T')
print('a')
```

### Sample Output
```text
T
a
```

### Result
The specified characters were displayed successfully.

---

## 3. Complex Number Creation

### Aim
To write a Python program that reads two integers, creates a complex number, and displays the complex number along with its real and imaginary parts.

### Procedure / Algorithm
1. Read an integer `a` to use as the real part.
2. Read an integer `b` to use as the imaginary part.
3. Create the complex number using `complex(a, b)` and store it in `x`.
4. Display `x`.
5. Display `x.real` and `x.imag`.

### Program
```python
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)
print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

### Sample Output
```text
Enter the real part: 3
Enter the imaginary part: 4
Complex number: (3+4j)
Real part: 3.0
Imaginary part: 4.0
```

### Result
A complex number was created from the given integers, and its components were displayed successfully.

---

## 4. Read and Print a String

### Aim
To write a Python program that reads a string from the user and prints it.

### Procedure / Algorithm
1. Create a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string into this variable.
3. Print the stored string.

### Program
```python
men_stepped_on_the_moon = input("Enter a string: ")
print(men_stepped_on_the_moon)
```

### Sample Output
```text
Enter a string: Apollo 11
Apollo 11
```

### Result
The user's string was read and printed successfully.

---

## 5. Even or Odd Checker

### Aim
To write a Python program to check whether a given integer is even or odd using an `if...else` statement.

### Procedure / Algorithm
1. Read a number from the user.
2. Convert it to an integer and store it in `a`.
3. Test whether `a % 2 == 0`.
4. If the condition is true, print `EVEN`.
5. Otherwise, print `ODD`.
6. End the program.

### Program
```python
a = int(input("Enter an integer: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

### Sample Output (even input)
```text
Enter an integer: 8
EVEN
```

### Sample Output (odd input)
```text
Enter an integer: 7
ODD
```

### Result
The program correctly identified the given integer as even or odd.

---

## Conclusion
These five exercises demonstrate Python Boolean expressions, character/string literals, complex numbers, user input, and conditional statements.

## Source exercises
The exercises follow the five Markdown files in the [Module1 repository](https://github.com/Madhav-jh/Module1). This README provides filled-in implementation and sample output sections rather than claiming the original files already contained them.
