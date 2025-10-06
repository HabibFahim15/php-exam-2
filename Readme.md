# Task Manager Database

This repository contains the SQL code for creating and managing a **Task Manager** database. The database is designed to store and manage users and their tasks, with various operations to interact with the data. Below is an overview of the database design, the relationships between the tables, and the SQL queries used for basic database operations.

## Database: `task_manager`

The **task_manager** database is designed to manage users and tasks with a 1:N relationship between the users and their tasks.

---

## Table Structure

### 1. **Users Table**
The `users` table stores information about each user.

| Column      | Type          | Description                                |
|-------------|---------------|--------------------------------------------|
| `id`        | INT           | Primary key, auto-incremented              |
| `name`      | VARCHAR(100)   | Name of the user                           |
| `email`     | VARCHAR(100)   | Unique email address of the user           |
| `created_at`| TIMESTAMP     | Timestamp of when the user was created     |

#### Sample Data:
- **Alex Johnson** - alex.j@example.com
- **Maria Sanchez** - maria.s@example.com
- **Kenji Tanaka** - kenji.t@example.com

---

### 2. **Tasks Table**
The `tasks` table stores information about tasks assigned to users.

| Column      | Type           | Description                                    |
|-------------|----------------|------------------------------------------------|
| `id`        | INT            | Primary key, auto-incremented                  |
| `user_id`   | INT            | Foreign key referencing the `users` table      |
| `title`     | VARCHAR(255)    | Title of the task                              |
| `description`| TEXT           | Detailed description of the task               |
| `status`    | ENUM           | Status of the task (Pending, In Progress, Completed, Cancelled) |
| `created_at`| TIMESTAMP      | Timestamp of when the task was created         |

#### Sample Data:
- **Task**: "Project Proposal Draft" assigned to **Alex Johnson**
- **Task**: "Design Landing Page Mockup" assigned to **Maria Sanchez**

---

## Relationships

The database follows a **1:N** (one-to-many) relationship between **users** and **tasks**. This means that one user can have many tasks, but each task is assigned to only one user. 

The `tasks` table has a `user_id` column which acts as a foreign key referencing the `id` column in the `users` table. 

**Foreign Key:**
```sql
ALTER TABLE `tasks`
  ADD CONSTRAINT `tasks_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE;
