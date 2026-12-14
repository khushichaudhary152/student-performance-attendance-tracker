<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF00CC,50:7B2FF7,100:00C9FF&height=200&section=header&text=STUDENT%20TRACKER&fontSize=42&fontColor=FFFFFF&fontAlignY=38&animation=twinkling&desc=Performance%20%7C%20Attendance%20%7C%20Grades&descAlignY=60&descSize=18" width="100%" />
<img src="https://readme-typing-svg.demolab.com?font=Comic+Sans+MS&weight=900&size=24&pause=900&color=FF1493&center=true&vCenter=true&width=700&lines=Welcome+to+MySQL+Project!+%F0%9F%8E%93;Manage+Students+%F0%9F%91%A9%E2%80%8D%F0%9F%8E%93;Track+Attendance+%F0%9F%93%8A;Analyze+Grades+%F0%9F%8C%9F" />
<br>
</div>



## 📌 Project Overview

The Student Performance & Attendance Tracker is a MySQL-based database project designed to manage student records, courses, enrollments, attendance, and academic performance efficiently.

It uses SQL queries to organize data, monitor attendance, and generate academic reports.

## 🗄️ Database Schema

Database Name: `student_tracker`

| Table Name | Description |
|---|---|
| Departments | Stores department details |
| Students | Stores student information |
| Faculty | Stores faculty details |
| Courses | Manages course information |
| Enrollments | Tracks student course enrollments |
| Attendance | Records student attendance |
| Grades | Stores student marks and grades |


## 📊 Entity Relationship Diagram

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : has
    DEPARTMENTS ||--o{ FACULTY : has
    FACULTY o|--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : includes
    STUDENTS ||--o{ ATTENDANCE : maintains
    COURSES ||--o{ ATTENDANCE : records
    STUDENTS ||--o{ GRADES : receives
    COURSES ||--o{ GRADES : contains
```


## 📚 SQL Concepts Covered

| Category | Concepts |
|---|---|
| Basic SQL | CREATE, INSERT, UPDATE, DELETE |
| Filtering | WHERE, AND, OR, NOT, LIMIT |
| Sorting & Grouping | ORDER BY, GROUP BY, HAVING |
| Aggregate Functions | COUNT, SUM, AVG, MIN, MAX |
| Joins | INNER, LEFT, RIGHT, FULL OUTER JOIN |
| Subqueries | Nested Queries, EXISTS |
| Functions | Date, Time, String Functions |
| Advanced SQL | Window Functions, RANK, CASE |
| Constraints | PRIMARY KEY, FOREIGN KEY, UNIQUE |


## 🔄 Project Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Create Database]
    B --> C[Create Tables]
    C --> D[Insert Records]
    D --> E[Manage Student Data]
    E --> F[Track Attendance]
    F --> G[Manage Grades]
    G --> H[Execute SQL Queries]
    H --> I[Generate Reports]
    I --> J([End])
```

## ✨ Key Features

- Student and Faculty Management
- Department and Course Management
- Student Enrollment Tracking
- Attendance Monitoring
- Grade Management
- Academic Performance Analysis
- SQL-Based Reports

## 📑 Quick Navigation

| Table | Description |
|---|---|
| [Departments](#departments) | Department Records |
| [Students](#students) | Student Information |
| [Faculty](#faculty) | Faculty Details |
| [Courses](#courses) | Course Records |
| [Enrollments](#enrollments) | Student Enrollments |
| [Attendance](#attendance) | Attendance Records |
| [Grades](#grades) | Student Grades |

## 📸 Database Table Screenshots

### 1. Departments Table
<img width="1672" height="225" alt="department  table" src="https://github.com/user-attachments/assets/b5162408-301a-426c-82de-2497f32044b9" />


### 2. Students Table

<img width="1672" height="292" alt="student table" src="https://github.com/user-attachments/assets/e1fb44f2-2c87-4d73-a606-1206bc59d3ac" />


### 3. Faculty Table

<img width="1675" height="262" alt="faculty table" src="https://github.com/user-attachments/assets/0a2a3ee5-48d4-4f1e-829e-e7f0fb4cecbf" />


### 4. Courses Table

<img width="1401" height="260" alt="course table" src="https://github.com/user-attachments/assets/3958373c-d100-41e4-bc21-80f47530ba29" />


### 5. Enrollments Table

<img width="1632" height="317" alt="enrollment table" src="https://github.com/user-attachments/assets/15e245c1-d2cf-4376-9bd9-697f7a3ebc7d" />


### 6. Attendance Table

<img width="1667" height="402" alt="attendance table" src="https://github.com/user-attachments/assets/ce63b748-876b-45c5-a1d6-0ee17036c33a" />


### 7. Grades Table

<img width="1676" height="336" alt="grade table" src="https://github.com/user-attachments/assets/b1eb4d1c-33b5-4e86-bab0-ecf3f3a7e27c" />



## 👩‍💻 Author

**Khushi Chaudhary**

Computer Engineering | B.Tech Student

Passionate about Python, SQL, Artificial Intelligence & Machine Learning.

---

<div align="center">

### ✨ Thank You for Visiting! 

**Made with ❤️ and MySQL**

</div>



