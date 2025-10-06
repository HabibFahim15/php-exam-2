🛠️ Task Manager Database Assignment
This project delivers a complete solution for the "Task Manager" MySQL assignment, covering database creation, schema design, data population, and execution of complex SQL queries.

📦 Repository Contents
This repository contains two essential files:

task_manager.sql: The single, complete SQL script. It creates the database, defines both tables, populates the sample data, and executes every required analytical query (Joins, Aggregation, etc.). This file serves as the database export (Requirement 6).

README.md: This documentation file (Requirement 7).

💾 Database Structure (Requirements 1, 2, 3)
Database Name: task_manager
Schema Overview
Table

Purpose

Primary Key

Foreign Key

users

Stores employee names and contact information.

id

-

tasks

Stores task details and is linked to the user.

id

user_id (References users.id)

Relationship
The database enforces a One-to-Many (1:N) relationship where one user can be assigned multiple tasks. This relationship is implemented via the user_id foreign key in the tasks table, referencing the users.id.

⚙️ SQL Operations Executed (Requirement 5)
The task_manager.sql script runs a series of queries against the populated sample data (3 users and 9 resulting tasks).

1. Basic CRUD and Sorting
Operation

Description

SELECT

Retrieves all task details, including the assigned user's name via an INNER JOIN.

UPDATE

Modifies the status of a specific task (e.g., Task ID 3 is set to 'In Progress').

DELETE

Removes a specific task (Task ID 10 is permanently removed).

ORDER BY / LIMIT

Demonstrates pagination by selecting the 5 newest tasks, sorted by created_at in descending order.

2. Advanced Queries
Query Type

Functions Used

Aggregation

Uses COUNT, SUM, and MAX with GROUP BY to calculate total tasks, completed tasks, and the date of the most recent task for each user.

Joins

Executes explicit examples of INNER JOIN, LEFT JOIN, and RIGHT JOIN to illustrate different data retrieval scenarios between the two tables.