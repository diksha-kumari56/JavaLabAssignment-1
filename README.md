# Student-Record-Management-System

This is a simple **console-based Student Record Management System** written in Java.
It allows users to add student information, calculate grades automatically, and display all stored student records.

---

## 📌 Features

* **Add Student**

  * Enter roll number, name, course, and marks.
  * Validates marks (must be between 0–100).
  * Automatically assigns grade:

    * `A` → 90–100
    * `B` → 75–89
    * `C` → 50–74
    * `D` → below 50

* **Display All Students**

  * Shows complete details using `toString()` method.

* **Object-Oriented Structure**

  * `Person` (Parent class)
  * `Student` (Child class)
  * `StudentRecordSystem` (Main class)

---

## 🧠 How It Works

### Class Structure

* **Person**

  * Contains basic information like `name`.

* **Student**

  * Inherits `name` from Person.
  * Contains `rollNo`, `course`, `marks`, `grade`.
  * Methods:

    * `inputDetails()` – takes input from user.
    * `displayDetails()` – prints student info.
    * `calculateGrade()` – assigns grade based on marks.
    * `setMarks()` – validates and sets marks.

* **StudentRecordSystem**

  * Contains the main menu-driven program.
  * Stores students in an `ArrayList<Student>`.

---

## ▶️ How to Run

1. Copy all the code into a file named **StudentRecordSystem.java**
2. Compile using:

   ```
   javac StudentRecordSystem.java
   ```
3. Run using:

   ```
   java StudentRecordSystem
   ```

---

## 📂 Sample Output

```
===== Student Record Menu =====
1. Add Student
2. Display All Students
3. Exit
Enter your choice: 1

Enter Roll No: 101
Enter Name: Diksha
Enter Course: B.Tech CSE
Enter Marks (0-100): 92

Student Added Successfully!
```
