# Student Database Management System

## Project Overview
The Student Database Management System is a simple SQL-based project developed using MySQL. It is designed to store, manage, and retrieve student information efficiently.

## Technologies Used
- MySQL
- SQL

## Database Details
**Database Name:** StudentDB

**Table Name:** Students

### Table Columns
| Column Name | Data Type |
|---|---|
| student_id | INT (Primary Key) |
| name | VARCHAR(50) |
| age | INT |
| gender | VARCHAR(10) |
| department | VARCHAR(30) |
| email | VARCHAR(100) |
| marks | INT |

## Features
- Create a student database.
- Insert student details.
- Display all student records.
- Search students by name.
- Update student marks.
- Delete student records.
- Count the total number of students.
- Display department-wise student count.
- Sort students based on marks.

## SQL Concepts Used
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE
- WHERE
- ORDER BY
- GROUP BY
- COUNT()

## How to Run the Project
1. Install MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Copy the code from `student_management.sql`.
5. Execute the SQL queries.
6. View and manage student records.

## Project Structure
```text
Student-Database-Management-System/
│
├── student_management.sql
└── README.md
```

## Author
Developed as a beginner-level SQL mini project.

## License
This project is open-source and available for learning purposes.
