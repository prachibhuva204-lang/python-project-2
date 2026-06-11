PR.2 Logic Box

## Objective
This program performs two tasks:

1. Generate a star (*) pattern based on the number of rows entered by the user.
2. Analyze a range of numbers by:
   - Determining whether each number is Even or Odd.
   - Calculating the sum of all numbers in the given range.

---

## Features

### 1. Generate a Pattern
- User enters the number of rows.
- Program displays a right-angle triangle star pattern.

Example:

*
**
***
****
*****

### 2. Analyze a Range of Numbers
- User enters the start and end values.
- Program identifies each number as Even or Odd.
- Program calculates the total sum of all numbers in the range.

Example:

Number 10 is Even
Number 11 is Odd
Number 12 is Even
Number 13 is Odd
Number 14 is Even
Number 15 is Odd

Sum of all numbers from 10 to 15 is: 75

---

## Algorithm

### Pattern Generator
1. Input number of rows.
2. Use nested loops.
3. Print stars from 1 to row number.
4. Display the pattern.

### Number Analyzer
1. Input start and end values.
2. Traverse all numbers in the range.
3. Check:
   - Even → number % 2 == 0
   - Odd → otherwise
4. Add each number to the sum.
5. Display total sum.

---

## Functions Used

### generatePattern()
Generates the star pattern.

### analyzeRange()
Checks Even/Odd numbers and calculates the sum.

### main()
Displays menu and controls program flow.

---

## Sample Output

Welcome to the Pattern Generator and Number Analyzer!

Select an option:
1. Generate a Pattern
2. Analyze a Range of Numbers
3. Exit

Enter your choice: 1

Enter the number of rows for the pattern: 5

Pattern:
*
**
***
****
*****

Enter your choice: 2

Enter the start of the range: 10
Enter the end of the range: 15

Number 10 is Even
Number 11 is Odd
Number 12 is Even
Number 13 is Odd
Number 14 is Even
Number 15 is Odd

Sum of all numbers from 10 to 15 is: 75

Enter your choice: 3

Exiting the program. Goodbye!

---

## Language Used
C++

## Author
prachi
