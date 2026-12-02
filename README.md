# Student Management System

A beginner-friendly full-stack student records application built with **Java 17, Spring Boot, Thymeleaf, Spring Data JPA, and MySQL**.

## Features
- Add student records (name, email, phone, course)
- View all students
- Edit student records
- Delete student records
- Responsive dashboard layout
- MySQL persistence through Spring Data JPA

## Requirements
- Java JDK 17 or later
- Maven 3.6+ (or use Maven wrapper from your IDE)
- MySQL Server
- IntelliJ IDEA, Eclipse, or VS Code

## Setup

1. Install and start MySQL Server.
2. Open MySQL Workbench or a MySQL terminal and create the database:

   ```sql
   CREATE DATABASE student_db;
   ```

3. Open `src/main/resources/application.properties`.
4. Replace `YOUR_MYSQL_PASSWORD` with your MySQL root password. If your MySQL username is not `root`, update that too.
5. Open the project folder in your IDE as a Maven project.
6. Run `StudentManagementApplication.java`, or run this command from the project folder:

   ```bash
   mvn spring-boot:run
   ```

7. Open your browser at http://localhost:8080

> Spring Boot will create/update the `students` table automatically because `spring.jpa.hibernate.ddl-auto=update` is enabled.

## GitHub submission

1. Create a new public GitHub repository named `StudentManagementSystem`.
2. Upload the contents of this project folder (not just the ZIP file).
3. Copy your repository URL, for example `https://github.com/YOUR-USERNAME/StudentManagementSystem`.
4. Paste that URL into the project submission page.

## Important
- Do not upload real passwords. Before publishing, replace your local database password with a placeholder such as `YOUR_MYSQL_PASSWORD`.
- This is a learning project. Add authentication and authorization before using it for real student data.
