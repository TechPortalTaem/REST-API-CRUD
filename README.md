# Java Login System Application

## Overview

This is a simple Java Swing application that implements user registration and login functionality with MySQL database integration.

---

## Features

- User registration (name, login, password, email)
- User login authentication
- Check for existing usernames
- List all users
- Delete users
- Simple navigation between login and signup screens

---

## Technologies Used

- Java 8+
- Swing (GUI)
- MySQL Database
- JDBC (Database connectivity)

---

## Setup and Running

1. **Set up MySQL database:**

   - Install MySQL server if you haven’t already.
   - Create a database called `loginbd`.
   - Run the following SQL to create the `usuario` table:

   ```sql
   CREATE TABLE usuario (
       codigo INT AUTO_INCREMENT PRIMARY KEY,
       nome VARCHAR(100) NOT NULL,
       login VARCHAR(50) UNIQUE NOT NULL,
       senha VARCHAR(100) NOT NULL,
       email VARCHAR(100) NOT NULL
   );
Configure database connection:

Edit connection/Connect.java to update your MySQL credentials:

java
 
private static final String url = "jdbc:mysql://localhost:3306/loginbd?zeroDateTimeBehavior=convertToNull";
private static final String user = "root";  // your MySQL username
private static final String password = "your_password";  // your MySQL password
Run the application:

Open the project in your preferred IDE (IntelliJ IDEA, Eclipse, etc.)

Run the main class: login.ScreenLogin

Use the GUI to register and login users.

Project Structure
login — GUI screens for login and signup

DAO — Data Access Objects for database operations

entity — User entity class (Usuario)

connection — Database connection class

Notes
Passwords are currently stored in plain text — consider adding password hashing (e.g., BCrypt) for better security.

Error handling is minimal; you may want to improve exception management.

You can extend this project by adding features like password reset, profile editing, etc.