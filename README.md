Student Management System

A simple console-based Java application that manages student records using SQLite as the database.
This project demonstrates CRUD operations, JDBC, OOP concepts, and modular Java design—perfect for college submission.


---

🚀 Features

Add new student

View all students

Search by ID

Search by name

Update student details

Delete student

Data stored using SQLite Database

Clean console interface

Maven-based project structure



---

🛠 Tech Stack

Java 11+

SQLite (Embedded database)

Maven (Build tool)

JDBC



---

📂 Project Structure

student-management-system/
├─ src/main/java/com/example/sms/
│  ├─ model/Student.java
│  ├─ dao/StudentDAO.java
│  ├─ util/DBConnection.java
│  └─ App.java
├─ src/main/resources/
│  └─ schema.sql
├─ pom.xml
├─ .gitignore
└─ README.md


---

📦 How to Run the Project

1️⃣ Clone the repository

git clone https://github.com/<your-username>/student-management-system.git
cd student-management-system

2️⃣ Build the project using Maven

mvn clean package

This will generate a runnable JAR file in the target/ folder:

student-management-system-1.0-jar-with-dependencies.jar

3️⃣ Run the application

java -jar target/student-management-system-1.0-jar-with-dependencies.jar


---

🗄 Database

The project uses an embedded SQLite file:

students.db

Automatically created at runtime—no setup needed.

SQL schema is available at:

src/main/resources/schema.sql


---

🎯 Usage (Console Menu)

You will see a menu like:

=== Student Management ===
1. Add student
2. View all students
3. Search student by ID
4. Search student by name
5. Update student
6. Delete student
7. Exit


Add Student

View Students

👨‍💻 Author

Ajay
B.tech  Vivekananda global university


---

