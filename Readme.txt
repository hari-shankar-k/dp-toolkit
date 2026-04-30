# Dynamic Programming Toolkit (C++)

CCC Project for 4th SEM 2nd year 
Section: 'S'
SRM AP University

## Project Overview

The **Dynamic Programming Toolkit** is a comprehensive, menu-driven C++ application developed as part of a B.Tech Computer Science and Engineering academic project. The primary objective of this project is to demonstrate the practical implementation of key Dynamic Programming (DP) algorithms while emphasizing clarity, modularity, and real-world relevance.

Dynamic Programming is a fundamental algorithmic paradigm used to solve optimization and decision-making problems by breaking them into smaller overlapping subproblems and storing intermediate results to improve efficiency.

This toolkit serves both as a learning resource and as a functional demonstration of how DP techniques can be applied to a wide range of computational problems.

---

## Objectives

* To implement core Dynamic Programming algorithms using both top-down and bottom-up approaches
* To provide clear explanations of recurrence relations, optimal substructure, and overlapping subproblems
* To visualize DP tables for better understanding of algorithm execution
* To demonstrate real-world applications of each problem
* To build a structured, user-friendly, menu-driven console application

---

## Features

* Menu-driven interface for easy navigation between problems
* Modular implementation with separate functions for each algorithm
* Input validation to ensure robustness
* Step-by-step output including DP table visualization
* Backtracking to reconstruct optimal solutions where applicable
* Display of time and space complexity for each algorithm
* Real-world context provided for conceptual understanding

---

## Algorithms Implemented

### 1. Fibonacci Sequence

* Implemented using recursion, memoization, and tabulation
* Demonstrates overlapping subproblems and performance improvement

### 2. 0/1 Knapsack Problem

* Solves optimization problem using tabulation
* Includes item selection traceback

### 3. Longest Common Subsequence (LCS)

* Computes length and reconstructs subsequence
* Commonly used in file comparison and bioinformatics

### 4. Longest Increasing Subsequence (LIS)

* Identifies longest increasing subsequence in an array
* Includes reconstruction of sequence

### 5. Matrix Chain Multiplication

* Determines optimal parenthesization to minimize computation cost

### 6. Coin Change Problem (Minimum Coins)

* Finds the minimum number of coins required to form a given amount

### 7. Coin Change Problem (Number of Ways)

* Counts the number of distinct ways to make a given amount

### 8. Edit Distance (Levenshtein Distance)

* Calculates minimum operations required to convert one string to another

### 9. Rod Cutting Problem

* Maximizes profit by determining optimal way to cut a rod

---

## Technical Details

* Programming Language: C++
* Paradigm: Dynamic Programming (Top-Down and Bottom-Up)
* Complexity: Each problem includes analysis of time and space complexity
* Structure: Single-file modular implementation with reusable helper functions

---

## Real-World Applications

* Financial optimization (Knapsack problem)
* Bioinformatics and DNA sequence alignment (LCS, Edit Distance)
* Compiler design and expression optimization (Matrix Chain Multiplication)
* Natural Language Processing (Edit Distance)
* Resource allocation and decision-making systems

---

## How to Compile and Run

```bash
g++ -std=c++11 -o dp_toolkit dp_toolkit.cpp
./dp_toolkit
```

For Windows:

```bash
dp_toolkit.exe
```

---

## Team Members

* K. Hari Shankar (AP24110011263)
* Ch. Jagath Kamalesh (AP24110011312)
* Prava Lalith Surya (AP24110011214)
* Bommisetty Shanmukha(AP24110011317)

Section: S

---

## Conclusion

This project provides a structured and comprehensive implementation of Dynamic Programming techniques. It not only demonstrates algorithmic efficiency but also serves as a practical educational tool for understanding complex computational problems through systematic optimization strategies.

---

## Future Enhancements

* Integration of file handling to store results
* Addition of graphical user interface
* Inclusion of advanced DP problems such as Bellman-Ford and Floyd-Warshall
* Performance comparison between recursive, memoized, and tabulated approaches
