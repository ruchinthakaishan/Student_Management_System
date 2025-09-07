# Student Management System (Java + JDBC + MySQL)

## Description
A simple console-based Student Management System in Java 11 using JDBC to connect to a MySQL database. It demonstrates CRUD operations on a `students` table and includes a search feature by student name.

## Features
- Add new student
- View all students
- Update student by ID
- Delete student by ID
- Search students by name
- Uses PreparedStatement to prevent SQL injection
- Proper resource management with try-with-resources

## Setup Instructions

### Prerequisites
- Java 11 (JDK 11)
- MySQL 8+
- MySQL Connector/J JDBC Driver
- Java IDE or command-line tools

### Database Setup
1. Start your MySQL server.
2. Create the database and table by running these SQL commands:
3. Update the database connection settings in `Database.java` with your MySQL username and password.

### Build and Run
1. Add the MySQL Connector/J driver JAR to your project classpath.
2. Compile the Java source files. Example using `javac` on command line:
3. Run the program with:
4. Use the console menu to navigate CRUD operations and search functionality.

## Assumptions and Notes
- The project assumes a local MySQL server on default port 3306.
- The database user has proper permissions for creating databases and CRUD operations.
- This project is for learning and demonstration purposes with a console interface.
- The program uses package `com.example.sms`; ensure your folder structure matches this package.




