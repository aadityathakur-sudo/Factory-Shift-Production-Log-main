# Factory Shift Production Log

## Introduction
Factory Shift Production Log is a simple C++ console-based project. It is used to maintain production records of a small factory.

It stores details about production, rejected products and machine downtime.

## Project Features
1. Add shift details.
2. Save production records in a file.
3. Display production reports.
4. Calculate rejection percentage.
5. Find the best production shift.
6. Handle invalid records using exception handling.

## Information Stored
- Line Number
- Units Produced
- Units Rejected
- Downtime Minutes

## Concepts Used
- C++ Programming
- Structures
- Arrays
- Functions
- File Handling
- Exception Handling

## Formulas

**Good Units:**

Produced Units - Rejected Units

**Rejection Percentage:**

(Rejected Units / Produced Units) × 100

## How to Run the Project

1. Download or clone the repository.
2. Open the project in VS Code.
3. Open the terminal.
4. Compile the program:

   `g++ main.cpp -o main`

5. Run the program:

   `main.exe`

## Files
- main.cpp – C++ source code.
- production.txt – Stores production records.
- README.md – Project documentation.

## Conclusion

This project helps maintain factory production records and calculate production performance using basic C++ concepts.