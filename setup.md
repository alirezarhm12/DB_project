# Setup Guide – Student Management System

## 1. Introduction

This project is a **Student Management System** that provides features such as student registration, course management, grade entry, GPA calculation, and report generation.  
It is built using **MySQL** for the database, **PHP** for backend, and a web-based interface with HTML, CSS, and JavaScript.

## 2. Prerequisites

Before starting, make sure you have the following installed on your system:

- **PHP** 7.4 or higher
- **MySQL** 5.7 or higher
- **Web server** (Apache or Nginx)
- **phpMyAdmin** (optional, but recommended for easier DB management)
- Web browser (Chrome or Firefox)

## 3. Database Setup

### Step 1 – Create the Database

1. Open MySQL:
   ```bash
   mysql -u root -p
   ```
2. Create a new database:
   ```sql
   CREATE DATABASE student_management;
   ```

### Step 2 – Import Tables and Data

The project contains the following SQL files:

- `data.sql` (table creation & initial data)
- `procedure.sql` (stored procedures)
- `function.sql` (functions)
- `triggers.sql` (triggers)

Import them in the following order:

```bash
mysql -u root -p student_management < data.sql
mysql -u root -p student_management < procedure.sql
mysql -u root -p student_management < function.sql
mysql -u root -p student_management < triggers.sql
```

## 4. Project Configuration

### Step 1 – Place student_management File in Web Server Directory

- Apache → `/var/www/html/`
- XAMPP → `htdocs/`

### Step 2 – Configure Database Connection

Edit `config.php` (or similar file) with your database credentials:

```php
define('DB_SERVER', 'localhost');
define('DB_USERNAME', 'root');
define('DB_PASSWORD', 'your_password');
define('DB_DATABASE', 'student_management');
```

## 5. Running the Project

1. Start your web server (Apache/Nginx) and MySQL.
2. Open a browser and go to:
   ```
   http://localhost/student_management
   ```
3. Login with test credentials:
   - **Professor:** `2290000101 / 1234`
   - **Admin:** `2290000201 / 1234`
   - **Student:** `2290000301 / 1234`

## 6. Testing the System

After logging in, you can:

- Register a new student
- Add courses and sections
- Enter grades and check automatic GPA calculation
- View reports (low-enrollment courses, faculty statistics, student transcripts)
