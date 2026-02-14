# simpleform

A minimal PHP + MySQL CRUD example for managing employees. This project is designed to run on a local XAMPP (or similar) environment and demonstrates create, read, update and delete operations using core PHP.

## Prerequisites
- XAMPP (Apache + MySQL) or another PHP + MySQL stack
- PHP 7.4+ and MySQL

## Installation
1. Place the `simpleform` folder inside your web root (for XAMPP: `htdocs`).
2. Start Apache and MySQL from the XAMPP control panel.
3. Create the database and table (example SQL below).
4. Open your browser and visit: `http://localhost/simpleform/`

### Example database setup
Run the following SQL in phpMyAdmin or the MySQL CLI to create the database and `employee` table:

```sql
CREATE DATABASE IF NOT EXISTS simpleform;
USE simpleform;

CREATE TABLE IF NOT EXISTS employees (
	id INT AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(100) NOT NULL,
	email VARCHAR(150) NOT NULL,
	phone VARCHAR(50),
	created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Usage
- `index.php` : List all employees and links to add/edit/delete.
- `create-new-employee.php` : Form to add a new employee.
- `edit-employee.php` : Form to edit an existing employee.
- `delete-employee.php` : Endpoint to delete an employee.

Open `http://localhost/simpleform/index.php` after starting Apache and MySQL.

## Files
- `index.php` — main listing page
- `create-new-employee.php` — create form and handler
- `edit-employee.php` — edit form and handler
- `delete-employee.php` — delete handler

## Notes
- This is intentionally a small, educational example. For production use, add input validation, prepared statements (to avoid SQL injection), and proper error handling.

## License
This example is provided as-is for learning purposes.
