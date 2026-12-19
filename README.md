# Student Database Management

A desktop CRUD application for managing student records. The application uses Python's Tkinter library for the graphical interface and MySQL for persistent storage.

## Features

- Insert a student record
- Update an existing student record
- Delete a student record
- Fetch a student by ID
- Display student IDs and names in a list

## Prerequisites

- Python 3
- MySQL Server
- Tkinter support from your Python installation

The Python MySQL connector is also required:

```bash
pip install mysql-connector-python
```

## Database Setup

Start MySQL and create the database and table used by the application:

```sql
CREATE DATABASE `python-tkinter`;

USE `python-tkinter`;

CREATE TABLE student (
    id VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    phn VARCHAR(20) NOT NULL
);
```

## Configuration

The MySQL connection settings are currently defined in `stud_crud_operations.py`. Update the `mysql.connect(...)` calls if your MySQL host, username, password, or database name differ from the defaults.

For a local MySQL installation, the relevant settings are:

```python
host="localhost"
user="root"
database="python-tkinter"
```

## Run the Application

From the repository directory, run:

```bash
python stud_crud_operations.py
```

The application window includes fields for **ID**, **Name**, and **Phone Number**, along with buttons for **Insert**, **Delete**, **Update**, and **Get**.

## Usage

1. Enter the student ID, name, and phone number.
2. Use **Insert** to add the record.
3. Enter an ID and use **Get** to retrieve a record.
4. Modify the retrieved name or phone number and use **Update** to save changes.
5. Enter an ID and use **Delete** to remove the record.

The list on the right is refreshed after successful insert, update, and delete operations.
