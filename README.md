Student Coursework Grading System

Overview

The Student Coursework Grading System is a Python-based application developed using Jupyter Notebook. It automates student information collection, coursework score calculations, grade classification, and result management.

The program calculates overall student performance using weighted coursework marks and determines the appropriate grade category based on a predefined grading chart.

Features

- Student information collection and validation
- Two-digit student ID validation
- Duplicate student ID prevention
- Automatic age calculation from date of birth
- Coursework score validation (0–100)
- Weighted overall score calculation
- Automatic grade classification
- Supports up to three students per run
- Saves student records in CSV format
- Generates formatted results in a text file

Assessment Weighting

Assessment| Weight
Coursework 1| 10%
Coursework 2| 20%
Coursework 3| 30%
Final Coursework| 40%
Total| 100%

Technologies Used

- Python
- Jupyter Notebook
- CSV module
- Datetime module
- Tabulate library

Installation

Install the required library:

pip install tabulate

How to Run

1. Download or clone this repository.
2. Open the ".ipynb" file using Jupyter Notebook.
3. Install the required library.
4. Run all notebook cells.
5. Enter student information and coursework marks when prompted.
6. View the generated results.

Output Files

- "students.csv" – Stores student records for future use.
- "students.txt" – Generates a formatted report of the current run.

Project Purpose

This project demonstrates the use of Python functions, loops, conditional statements, input validation, file handling, data processing, and modular programming to develop a student grading application.