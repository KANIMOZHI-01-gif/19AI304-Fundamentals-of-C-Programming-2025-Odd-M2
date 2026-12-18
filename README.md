# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
## 3. Implementation of programs using conditional statements.
## 4. Implementation of programs using various control statements.
# Ex.No:6
  Build a C program to input a student’s marks in three subjects (Math, Science, and English). Calculate the average marks and determine the grade using nested if-else statements with safe floating-point comparisons based on the following grading criteria:
    
  A: 90 and above
  
  B: 75 to 89.99
  
  C: 50 to 74.99
  
  F: below 50
  
  The program should display the average marks up to two decimal places and the corresponding grade. 
  
# Date : 
# Aim:
 To build a C program that receives inputs for a student’s marks in three subjects, calculates the average, and determines the grade using nested if-else statements with safe floating-point comparisons.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare float variables math, science, english to store marks of each subject.
### Step 4: 
  Declare a float variable average to store the average marks.
### Step 5: 
  Prompt the user to enter marks for Math, Science, and English.
### Step 6: 
  Read the input marks.
### Step 7: 
  Calculate the average marks using the formula:
   
  average=(math + science + english​)/3.0f
### Step 8: 
  Check if average is greater than or equal to 90.0f

  If yes, print Grade A.

  Else, proceed to Step 9.  
### Step 9:
  Check if average is greater than or equal to 75.0f

  If yes, print Grade B.

  Else, proceed to Step 10.
### Step 10:
  Check if average is greater than or equal to 50.0f

  If yes, print Grade C.

  Else, print Grade F.
### Step 11:
  Stop
# Program:
#include <stdio.h>
#include <math.h>

#define EPSILON 1e-6

int main() {
    double m1, m2, m3, average;
    char grade;

    // 1. Read marks for three subjects
    printf("Enter marks for three subjects (0 to 100): ");
    if (scanf("%lf %lf %lf", &m1, &m2, &m3) != 3) {
        printf("Error: Invalid input. Please enter numeric values.\n");
        return 1;
    }

    // 2. Validate that marks fall within 0 to 100 (using EPSILON tolerance)
    if (m1 < -EPSILON || m1 > 100.0 + EPSILON ||
        m2 < -EPSILON || m2 > 100.0 + EPSILON ||
        m3 < -EPSILON || m3 > 100.0 + EPSILON) {
        printf("Error: Marks must be between 0 and 100.\n");
        return 1;
    }

    // 3. Calculate the average
    average = (m1 + m2 + m3) / 3.0;

    // 4. Determine grade using nested if-else with safe floating-point comparison
    if (average >= 60.0 - EPSILON) {
        if (average >= 80.0 - EPSILON) {
            if (average >= 90.0 - EPSILON) {
                grade = 'A';
            } else {
                grade = 'B';
            }
        } else {
            if (average >= 70.0 - EPSILON) {
                grade = 'C';
            } else {
                grade = 'D';
            }
        }
    } else {
        grade = 'F';
    }

    // 5. Display the results
    printf("Average Marks: %.2f\n", average);
    printf("Grade: %c\n", grade);

    return 0;
}

# Output:
<img width="1792" height="931" alt="image" src="https://github.com/user-attachments/assets/901033c2-c201-4aa4-a24f-e62f0e4c0a18" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:7
  Develop a C program to display the multiplication table of a given number (15) up to 10.
# Date : 
# Aim:
 To develop a C program that prints the multiplication table of the number 15 up to 10 using a for loop.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare an integer variable number and initialize it with 15.
### Step 4: 
  Declare another integer variable i to use as a loop counter.
### Step 5: 
  Use a for loop to iterate from i = 1 to i = 10.
  
  In each iteration:
  
  a. Multiply number by i.
  
  b. Print the result in the format: number x i = result.
### Step 6: 
  Stop

# Program:
#include <stdio.h>

int main() {
    int number = 15;

    printf("Multiplication Table of %d:\n", number);

    for (int i = 1; i <= 10; i++) {
        printf("%d x %2d = %d\n", number, i, number * i);
    }

    return 0;
}

# Output:
<img width="1367" height="725" alt="image" src="https://github.com/user-attachments/assets/07e50197-a330-4be6-a302-fe2193360447" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:8
  Develop a C program to check whether a given number is prime or not.
# Date : 
# Aim:
 To develop a C program that determines whether an input number is a prime number using a while loop.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables:
  
  n to store the number entered by the user.
  
  i to use as a counter (initialize to 2).
  
  f as a flag to indicate whether the number is divisible (initialize to 0).
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Use a while loop to iterate while i <= n-1:
  
  Check if n % i == 0:

  If yes, set f = 1 (number is not prime) and break the loop.
  
  Increment i by 1.
### Step 6: 
  After the loop:
  
  If f == 0, print that the number is prime.
  
  Else, print that the number is not prime.
### Step 7:   
  Stop
# Program:
#include <stdio.h>
#include <stdbool.h>

int main() {
    int num;
    int i = 2;
    bool isPrime = true;

    // 1. Read input from the user
    printf("Enter a positive integer: ");
    if (scanf("%d", &num) != 1) {
        printf("Error: Invalid input. Please enter an integer.\n");
        return 1;
    }

    // 2. Numbers less than or equal to 1 are not prime
    if (num <= 1) {
        isPrime = false;
    } else {
        // 3. Check divisibility up to sqrt(num) using a while loop
        while (i * i <= num) {
            if (num % i == 0) {
                isPrime = false;
                break; // Exit early once a factor is found
            }
            i++;
        }
    }

    // 4. Display the result
    if (isPrime) {
        printf("%d is a prime number.\n", num);
    } else {
        printf("%d is not a prime number.\n", num);
    }

    return 0;
}

# Output:
<img width="1247" height="680" alt="image" src="https://github.com/user-attachments/assets/c01ecac2-f745-45f5-9ef4-e9bfb53d20db" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:9
  Generate the C code to display the pattern below.  
 ``` 
 12345  
 2   4  
 3   3  
 4   2  
 54321
 ```
# Date : 
# Aim:
 To build a C program that prints the required numeric pattern for a given value of n using nested loops.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables i, j, n, and k.
### Step 4: 
  Read the value of n from the user.
### Step 5: 
  Set i = 1.
### Step 6:  
  Repeat the following steps until i > n:
  
  Step 6.1: For j from i to n, print j if i == 1 or j == i, otherwise print a space.
  
  Step 6.2: Set k = j - 2.
  
  Step 6.3: For j from 1 to i - 1, print k if i == n or j == i - 1, otherwise print a space.
  
  Step 6.4: Decrease k after each print.
  
  Step 6.5: Move to the next line.
  
### Step 7: 
  Increase i and repeat Step 6.
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main() {
    int n;

    // 1. Read the number of rows
    printf("Enter the number of rows (n): ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Error: Please enter a positive integer.\n");
        return 1;
    }

    // 2. Outer loop controls the rows
    for (int i = 1; i <= n; i++) {
        // 3. Inner loop prints numbers from 1 up to the current row number
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        printf("\n"); // Move to the next line after each row
    }

    return 0;
}

# Output:
<img width="1292" height="672" alt="image" src="https://github.com/user-attachments/assets/b9ff02ac-08a6-4e1d-88e5-2c8043560ddd" />

# Result: 
  Thus, the program was implemented and executed successfully, and the required output was obtained.

  
# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M2
# IAPR-2- Module 2 - FoC
# Ex.No:10
  Generate the C code to display the pattern below.  
  
 0
 
 7  0  7
 
 6  7  0  7  6
 
 5  6  7  0  7  6  5
 
 4  5  6  7  0  7  6  5  4
 
 3  4  5  6  7  0  7  6  5  4  3
 
 2  3  4  5  6  7  0  7  6  5  4  3  2
 
 1  2  3  4  5  6  7  0  7  6  5  4  3  2  1

# Aim: 
  To formulate a C program to print a symmetric numeric pattern in which each row contains an increasing sequence of numbers from the row value up to 7, followed by 0 in the center, and then a decreasing sequence of numbers back to the row value.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare integer variables i and j.
### Step 4: 
  Print 0 on the first line.
### Step 5:
  Set i = 7.
### Step 6:
   Repeat Steps 6.1 to 6.4 while `i >= 1`:

   Step 6.1: For `j = i` to `7`, print `j`.

   Step 6.2: Print `0` in the center.

   Step 6.3: For `j = 7` down to `i`, print `j`.

   Step 6.4: Move to the next line.
### Step 7:
  Decrease i by 1 and go back to Step 6.
### Step 8:
  Stop
  #include <stdio.h>

int main() {
    int start_row;

    // 1. Read the starting row value (1 to 7)
    printf("Enter the starting row value (1 to 7): ");
    if (scanf("%d", &start_row) != 1 || start_row < 1 || start_row > 7) {
        printf("Error: Please enter an integer between 1 and 7.\n");
        return 1;
    }

    // 2. Outer loop iterates from start_row up to 7
    for (int i = start_row; i <= 7; i++) {
        
        // Leading spaces for symmetric pyramid alignment
        for (int s = 1; s < i; s++) {
            printf("  ");
        }

        // Left side: increasing sequence from row value (i) up to 7
        for (int j = i; j <= 7; j++) {
            printf("%d ", j);
        }

        // Center element: 0
        printf("0 ");

        // Right side: decreasing sequence from 7 back down to row value (i)
        for (int j = 7; j >= i; j--) {
            printf("%d ", j);
        }

        printf("\n");
    }

    return 0;
}
<img width="1332" height="672" alt="image" src="https://github.com/user-attachments/assets/cdfc51e9-a077-4148-a155-74f888299ebc" />

# Result:
  Thus, the program was implemented and executed successfully, and the required output was obtained.

