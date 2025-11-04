# Design of a Standard Calculator

## AIM : 
To develop a simple calculator using Python that can perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM:
1. Start the program

2. Display the list of operations:
   Addition, Subtraction, Multiplication, Division, Exit

3. Ask the user to enter their choice

4. If the choice is not Exit:

       Get two numbers from the user

       Perform the selected operation using if-else conditions

       Display the result

5. If the choice is Exit, stop the program

6. End

## PROGRAM :
~~~
# Simple Calculator Program in Python

def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y == 0:
        return "Error! Division by zero."
    else:
        return x / y

while True:
    print("\nSelect operation:")
    print("1. Addition")
    print("2. Subtraction")
    print("3. Multiplication")
    print("4. Division")
    print("5. Exit")

    choice = input("Enter choice (1/2/3/4/5): ")

    if choice == '5':
        print("Exiting calculator. Goodbye!")
        break

    if choice in ('1', '2', '3', '4'):
        try:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))
        except ValueError:
            print("Invalid input! Please enter numeric values.")
            continue

        if choice == '1':
            print("Result:", add(num1, num2))
        elif choice == '2':
            print("Result:", subtract(num1, num2))
        elif choice == '3':
            print("Result:", multiply(num1, num2))
        elif choice == '4':
            print("Result:", divide(num1, num2))
    else:
        print("Invalid Input! Please choose between 1-5.")

~~~

## SAMPLE OUTPUT:
Select operation:
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Exit

Enter choice (1/2/3/4/5): 1
Enter first number: 10
Enter second number: 5
Result: 15.0

Select operation:
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Exit

Enter choice (1/2/3/4/5): 4
Enter first number: 8
Enter second number: 2
Result: 4.0

Enter choice (1/2/3/4/5): 5
Exiting calculator. Goodbye!
## OUTPUT:
<img width="1024" height="1536" alt="cb7a68cf-1285-4d15-9133-fd7ab5138261" src="https://github.com/user-attachments/assets/533ec9d5-8def-4354-a8ab-268c41a492cc" />



## RESULT:
The program for designing a standard calculator using python program is executed successfully.
