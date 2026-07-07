# Employee Management System

A C++ console-based Employee Management System that manages employee records and models employee relationships using graph algorithms. The project demonstrates the use of Object-Oriented Programming (OOP), file handling, data structures, and graph algorithms.

---

## Features

- Add a new employee
- Remove an existing employee
- Display all employees
- Connect employees with weighted relationships
- Disconnect employees
- Find the shortest distance between two employees (Dijkstra's Algorithm)
- Perform Breadth First Search (BFS)
- Perform Depth First Search (DFS)
- Find the Minimum Spanning Tree (Prim's Algorithm)
- Display the total number of employees
- Load employee data from a CSV file

---

## Technologies Used

- C++
- Object-Oriented Programming
- File Handling
- Graph Data Structure
- STL (Vector, Queue, Deque, Stringstream)
- CSV Data Processing

---

## Data Structures Used

- Arrays
- Adjacency Matrix
- Queue
- Stack (implemented using `deque`)
- Vector

---

## Algorithms Implemented

### 1. Breadth First Search (BFS)
Traverses employee connections level by level.

### 2. Depth First Search (DFS)
Traverses employee connections using a stack-based approach.

### 3. Dijkstra's Algorithm
Finds the shortest weighted path between two employees.

### 4. Prim's Algorithm
Generates the Minimum Spanning Tree (MST) of the employee network.

---

## Project Structure

```
EmployeeManagementSystem/
│
├── include/
│   ├── Employee.hpp
│   ├── EmployeeManagementSystem.hpp
│   └── utils.hpp
│
├── src/
│   ├── EmployeeManagementSystem.cpp
│   ├── utils.cpp
│   └── main.cpp
│
├── data.csv
├── README.md
└── Makefile (optional)
```

---

## Employee Information

Each employee contains the following details:

- Registration Number
- Age
- Gender
- Education Level
- Job Title
- Years of Experience
- Salary

---

## Menu Options

```
1. Print Employees
2. Add Employee
3. Remove Employee
4. Connect Employees
5. Disconnect Employees
6. Shortest Distance Between Employees
7. Perform BFS Traversal
8. Perform DFS Traversal
9. Find Minimum Spanning Tree
10. Total Number of Employees
11. Exit
```

---

## Input Data Format

The project reads employee information from a CSV file.

Example:

```csv
EMP001,25,Male,B.Tech,Software Engineer,2,50000
EMP002,30,Female,M.Tech,Data Analyst,5,70000
EMP003,28,Male,MCA,Backend Developer,4,65000
```

---

## How to Compile

Using g++:

```bash
g++ src/main.cpp src/EmployeeManagementSystem.cpp src/utils.cpp -o EmployeeManagementSystem
```

Run the program:

```bash
./EmployeeManagementSystem
```

---

## Sample Output

```
========== Main Menu ==========
1. Print Employees
2. Add Employee
3. Remove Employee
4. Connect Employees
5. Disconnect Employees
6. Shortest Distance Between Employees
7. Perform BFS Traversal
8. Perform DFS Traversal
9. Find Minimum Spanning Tree
10. Total No. of Employees
11. Exit
===============================
Enter your choice:
```

---

## Concepts Demonstrated

- Object-Oriented Programming (OOP)
- Dynamic Memory Allocation
- File Handling
- Graph Representation using Adjacency Matrix
- Queue and Stack Operations
- Graph Traversal Algorithms
- Shortest Path Algorithms
- Minimum Spanning Tree
- Standard Template Library (STL)

---

## Future Improvements

- Store employee records in a database.
- Add employee search functionality.
- Update employee details.
- Password-based authentication.
- GUI using Qt or C++/CLI.
- Replace adjacency matrix with adjacency list for better scalability.
- Export employee reports.
- Better exception handling and input validation.

---

## Learning Outcomes

This project helped in understanding:

- C++ Object-Oriented Programming
- Graph Data Structures
- BFS and DFS Traversal
- Dijkstra's Shortest Path Algorithm
- Prim's Minimum Spanning Tree Algorithm
- File Handling with CSV
- Dynamic Memory Management
- STL Containers

---

## Author

**Teja Mutyala**

B.Tech Engineering Physics

Built as a Data Structures and Algorithms (DSA) project using C++.
