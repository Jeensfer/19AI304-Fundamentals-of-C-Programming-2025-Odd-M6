# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6 – Module 6 – FoC

## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.

## Ex.No: 26

**Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.**

| Input | Output |
|---|---|
| 1 | 101.25  201.50  301.75  402.00  502.75 |

**Date: 11/12/2026**

### Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3:

- Declare an integer variable input to store the user's number.
- Inside the function display(int n), declare a static float variable base and initialize it to 100.25.

Step 4: Read an integer from the user and store it in input.

Step 5: Call the function display(input) five times.

Step 6: Inside the display function, for each call:

- Calculate the sum of base and n.
- Display the value.
- Increase the value of base by 100.25.

Step 7: Repeat Step 6 for all function calls.

Step 8: Stop.

### Program:
```c
#include<stdio.h>

void display(int n)
{
    static float base = 100.25f;

    printf("%.2f ", base + n);

    base = base + 100.25f;
}

int main()
{
    int input, i;

    printf("Enter a number: ");
    scanf("%d", &input);

    for(i = 0; i < 5; i++)
    {
        display(input);
    }

    return 0;
}
```

### Output:
<img width="425" height="120" alt="image" src="https://github.com/user-attachments/assets/271d5294-b2fb-4ee6-87ea-44cf397960af" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 27

**Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.**

**Date: 11/12/2026**

### Aim:
To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Declare four functions to perform arithmetic operations:

- add(int a, int b)
- subtract(int a, int b)
- multiply(int a, int b)
- divide(int a, int b)

Step 4: Declare a function pointer int (*operation)(int, int) to point to any of the arithmetic functions.

Step 5: Input two integers from the user (num1 and num2).

Step 6: Display a menu for the user to choose an operation:

- Add
- Subtract
- Multiply
- Divide

Step 7: Read the user's choice.

Step 8: Use a switch statement to assign the function pointer operation to the appropriate function based on the user's choice.

- Step 8.1: If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.
- Step 8.2: If the choice is invalid, display an error and terminate.

Step 9: Call the function using the function pointer and store the result in a variable result.

Step 10: Display the result.

Step 11: Stop.

### Program:
```c
#include<stdio.h>

int add(int a, int b)
{
    return a + b;
}

int subtract(int a, int b)
{
    return a - b;
}

int multiply(int a, int b)
{
    return a * b;
}

int divide(int a, int b)
{
    return a / b;
}

int main()
{
    int num1, num2, choice, result;
    int (*operation)(int, int);

    printf("Enter two integers: ");
    scanf("%d%d", &num1, &num2);

    printf("1. Addition\n");
    printf("2. Subtraction\n");
    printf("3. Multiplication\n");
    printf("4. Division\n");

    printf("Enter your choice: ");
    scanf("%d", &choice);

    switch(choice)
    {
        case 1:
            operation = add;
            break;

        case 2:
            operation = subtract;
            break;

        case 3:
            operation = multiply;
            break;

        case 4:
            if(num2 == 0)
            {
                printf("Division by zero is not possible");
                return 0;
            }

            operation = divide;
            break;

        default:
            printf("Invalid choice");
            return 0;
    }

    result = operation(num1, num2);

    printf("Result = %d\n", result);

    return 0;
}
```

### Output:
<img width="419" height="219" alt="image" src="https://github.com/user-attachments/assets/2146472b-ec86-4b86-b321-63c56e332468" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 28

**Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.**

**Date: 11/12/2026**

### Aim:
To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Define a structure employee with the following members:

- eno (employee number).
- ename (employee name).
- salary (employee salary).

Step 4: Declare an array of structures to store details of multiple employees.

Step 5: Input the number of employees, n, and check whether it is between 1 and 100.

Step 6: For each employee (i = 0 to n-1), do the following:

- Step 6.1: Input employee number.
- Step 6.2: Input employee name (allow spaces).
- Step 6.3: Input employee salary.

Step 7: Initialize a variable high with the salary of the first employee.

Step 8: For each employee (i = 1 to n-1), do the following:

- Step 8.1: Compare employee salary with high.
- Step 8.2: If the salary is greater than high, update high with this salary.

Step 9: Print the details of employee(s) whose salary matches high:

- Step 9.1: Loop through all employees.
- Step 9.2: If employee salary equals high, print employee number, name, and salary.

Step 10: Stop.

### Program:
```c
#include<stdio.h>

struct employee
{
    int eno;
    char ename[100];
    float salary;
};

int main()
{
    struct employee e[100];
    int n, i;
    float high;

    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if(n <= 0 || n > 100)
    {
        printf("Invalid number of employees");
        return 0;
    }

    for(i = 0; i < n; i++)
    {
        printf("\nEnter employee %d details:\n", i+1);

        printf("Employee number: ");
        scanf("%d", &e[i].eno);

        printf("Employee name: ");
        scanf(" %99[^\n]", e[i].ename);

        printf("Employee salary: ");
        scanf("%f", &e[i].salary);
    }

    high = e[0].salary;

    for(i = 1; i < n; i++)
    {
        if(e[i].salary > high)
            high = e[i].salary;
    }

    printf("\nEmployee(s) with highest salary:\n");

    for(i = 0; i < n; i++)
    {
        if(e[i].salary == high)
        {
            printf("Employee number: %d\n", e[i].eno);
            printf("Employee name: %s\n", e[i].ename);
            printf("Salary: %.2f\n", e[i].salary);
        }
    }

    return 0;
}
```

### Output:
<img width="630" height="372" alt="image" src="https://github.com/user-attachments/assets/2def8461-c288-47b6-b259-8bccfb8f1c48" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 29

**Create a C program to calculate the present age of a person by passing structure as a reference.**

**Date: 11/12/2026**

### Aim:
To create a C program that uses a structure to store the current date and birth date, and to calculate the person's present age in years, months, and days by passing the structure as a reference.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Define a structure named date with members to store:

- Current date (c_date, c_month, c_year).
- Birth date (b_date, b_month, b_year).
- Calculated age (cal_date, cal_month, cal_year).

Step 4: Initialize a structure variable by reading the current date and birth date from the user.

Step 5: Pass the address of the structure variable to a function findAge().

Step 6: Inside findAge():

- Declare an integer array month[] to store the number of days in each month.
- If the birth day is greater than the current day, determine the previous month and its number of days.
- Account for leap years if the previous month is February.
- Borrow days from preceding months as necessary.
- If the birth month is greater than the current month, decrease the current year by 1 and add 12 to the current month.
- Calculate the age in days, months, and years by subtracting the corresponding birth values from the adjusted current values.

Step 7: Return the structure pointer containing the calculated age.

Step 8: Display the calculated age (years, months, and days) in the main() function.

Step 9: Stop.

### Program:
```c
#include<stdio.h>

struct date
{
    int c_date, c_month, c_year;
    int b_date, b_month, b_year;
    int cal_date, cal_month, cal_year;
};

struct date *findAge(struct date *p)
{
    int month[] = {31, 28, 31, 30, 31, 30,
                   31, 31, 30, 31, 30, 31};

    int d = p->c_date;
    int m = p->c_month;
    int y = p->c_year;
    int days;

    while(p->b_date > d)
    {
        m--;

        if(m == 0)
        {
            m = 12;
            y--;
        }

        days = month[m-1];

        if(m == 2 &&
           ((y % 4 == 0 && y % 100 != 0) ||
             y % 400 == 0))
        {
            days = 29;
        }

        d = d + days;
    }

    if(p->b_month > m)
    {
        y--;
        m = m + 12;
    }

    p->cal_date = d - p->b_date;
    p->cal_month = m - p->b_month;
    p->cal_year = y - p->b_year;

    return p;
}

int main()
{
    struct date d;
    struct date *p;

    printf("Enter current date (DD MM YYYY): ");
    scanf("%d%d%d", &d.c_date, &d.c_month, &d.c_year);

    printf("Enter birth date (DD MM YYYY): ");
    scanf("%d%d%d", &d.b_date, &d.b_month, &d.b_year);

    p = findAge(&d);

    printf("Present Age:\n");
    printf("%d Years\n", p->cal_year);
    printf("%d Months\n", p->cal_month);
    printf("%d Days\n", p->cal_date);

    return 0;
}
```

### Output:
<img width="536" height="226" alt="image" src="https://github.com/user-attachments/assets/8731c44c-71f1-4cc3-93e1-b1d8b4e4e7da" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 30

**Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.**

**Date: 11/12/2026**

### Aim:
To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Define a union abc with the following members:

- int a
- char b

Step 4: Declare a union variable var of type abc.

Step 5: Declare a pointer ptr of type union abc*.

Step 6: Assign the address of var to ptr.

Step 7: Store an integer value 90 in var.a.

Step 8: Access and print the value of a using the pointer ptr in integer format.

Step 9: Access the same integer value using the pointer ptr and display it in character format using %c.

Step 10: Stop.

### Program:
```c
#include<stdio.h>

union abc
{
    int a;
    char b;
};

int main()
{
    union abc var;
    union abc *ptr;

    ptr = &var;

    var.a = 90;

    printf("Integer value: %d\n", ptr->a);
    printf("Character value: %c\n", ptr->a);

    return 0;
}
```

### Output:
<img width="372" height="108" alt="image" src="https://github.com/user-attachments/assets/071a7513-ddd8-4ee8-a8b8-7772ba090c1a" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.
