🛠️ Task Manager Database Assignment SolutionThis repository provides the complete solution for the MySQL assignment, fulfilling all requirements by demonstrating the database creation, data structure, and complex query execution.📦 Repository Filestask_manager.sql: The single, complete SQL script. This file creates the entire schema, inserts the data, and executes all required analytical queries. This file also serves as the database export (Requirement 6).README.md: This documentation file (Requirement 7).💾 Database Creation and Structure (Requirements 1, 2, 3)Create task_manager databaseCREATE DATABASE IF NOT EXISTS task_manager;
Select the databaseUSE task_manager;
Create users tableThis table stores user information and uses id as the Primary Key.CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Create tasks table and Define RelationshipThe tasks table includes a FOREIGN KEY (user_id) referencing users(id), establishing the required One-to-Many (1:N) relationship. The status uses an ENUM for restricted values.CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status ENUM('Pending','In Progress','Completed','Cancelled') DEFAULT 'Pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
📝 Data Insertion (Requirement 4)Insert sample users (3)INSERT INTO users (name, email) VALUES
('Alex Johnson', 'alex.j@example.com'),
('Maria Sanchez', 'maria.s@example.com'),
('Kenji Tanaka', 'kenji.t@example.com');
Insert sample tasks (Multiple tasks per user)INSERT INTO tasks (user_id, title, description, status) VALUES
(1, 'Develop API Endpoints', 'Build CRUD services for task management', 'Completed'),
(1, 'Database Schema Review', 'Final check on table normalization and indexing', 'In Progress'),
(1, 'Integrate Authentication', 'Set up token-based user login/logout', 'Pending'),
(2, 'Design Landing Page', 'Create responsive design for marketing page', 'Completed'),
(2, 'Write Unit Tests', 'Cover critical backend functions with tests', 'Pending'),
(2, 'Host Weekly Standup', 'Lead meeting and assign tasks for the week', 'Completed'),
(3, 'Prepare Client Demo', 'Assemble a working demo environment for Friday', 'In Progress'),
(3, 'Research New UI Library', 'Evaluate React vs. Vue frameworks', 'Pending'),
(3, 'Refactor Legacy Code', 'Clean up older module code', 'Pending'),
(3, 'Document Deployment Steps', 'Write step-by-step guide for server setup', 'Cancelled');
⚙️ SQL Query Execution (Requirement 5)Select all tasks (with assigned user's name)SELECT 
    t.id AS task_id, 
    u.name AS assigned_user, 
    t.title, 
    t.status 
FROM tasks t
JOIN users u ON t.user_id = u.id;
Update a task’s statusUpdating Task ID 3 status from 'Pending' to 'In Progress'.UPDATE tasks SET status = 'In Progress' WHERE id = 3;
Delete a taskDeleting Task ID 10 (which was 'Document Deployment Steps').DELETE FROM tasks WHERE id = 10;
Show tasks with Sorting and Limit/PaginationRetrieving the 5 newest tasks in the system.SELECT * FROM tasks 
ORDER BY created_at DESC 
LIMIT 5;
Use Aggregator Functions (COUNT, SUM, MAX)Displays task counts and latest activity for each user.SELECT 
    u.name AS user_name,
    COUNT(t.id) AS total_tasks,
    SUM(CASE WHEN t.status = 'Completed' THEN 1 ELSE 0 END) AS completed_tasks,
    MAX(t.created_at) AS most_recent_task_date
FROM users u
LEFT JOIN tasks t ON u.id = t.user_id
GROUP BY u.id, u.name
ORDER BY total_tasks DESC;
Perform Inner JoinOnly returns rows where there is a task assigned to a user (i.e., matches in both tables).SELECT u.name, t.title, t.status 
FROM users u 
INNER JOIN tasks t ON u.id = t.user_id;
Perform Left JoinReturns all users and their matched tasks. Users with no tasks (if any existed) would still be listed with NULL task data.SELECT u.name, t.title 
FROM users u 
LEFT JOIN tasks t ON u.id = t.user_id;
Perform Right JoinReturns all tasks and their matched user. (Since all tasks are assigned to a user, the result is identical to the Inner Join in this data set).SELECT u.name, t.title 
FROM users u 
RIGHT JOIN tasks t ON u.id = t.user_id;
