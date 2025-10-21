# 💻 Digital Complaint Management System

## 📘 Overview
The **Digital Complaint Management System (DCMS)** is a Java-based web application designed to streamline the process of submitting, managing, and resolving complaints within an institution.  
It provides dedicated dashboards for students, admins, and department staff — ensuring efficient handling, transparency, and accountability.

---

## 🚀 Features
- 🧑‍🎓 **Student Portal:** File and track complaints easily.  
- 🧑‍💼 **Admin Dashboard:** Manage users, assign complaints, and monitor resolution rates.  
- 🏢 **Department Dashboards:** Each department can view and resolve assigned complaints.  
- 📊 **Analytics:** View complaint statistics and status reports with charts.  
- 🔐 **Secure Login:** Authentication for students, departments, and admins.  
- ⚙️ **Auto Department Routing:** Complaints are automatically sent to the relevant department.

---

## 🧱 Technology Stack
| Component | Technology |
|------------|-------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java 11 (Spring Boot) |
| Database | MySQL (via XAMPP Server) |
| Build Tool | Maven |
| IDE | IntelliJ IDEA / Eclipse |
| Connector | MySQL Connector (mysql-connector-j-9.4.0) |

---

## 🗂️ Project Folder Structure
\`\`\`
digital-complaint-system-full/
├── .vscode/
│   └── settings.json
├── backend/
│   ├── pom.xml
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/
│   │   │   │       └── dcs/
│   │   │   │           ├── DigitalComplaintSystemApplication.java
│   │   │   │           ├── config/
│   │   │   │           │   ├── DataInitializer.java
│   │   │   │           │   └── JdbcConnector.java
│   │   │   │           ├── controller/
│   │   │   │           │   ├── AdminController.java
│   │   │   │           │   ├── AuthController.java
│   │   │   │           │   ├── DepartmentController.java
│   │   │   │           │   ├── HomeController.java
│   │   │   │           │   └── StudentController.java
│   │   │   │           ├── model/
│   │   │   │           │   ├── Complaint.java
│   │   │   │           │   └── User.java
│   │   │   │           ├── repository/
│   │   │   │           │   ├── ComplaintRepository.java
│   │   │   │           │   └── UserRepository.java
│   │   │   │           └── service/
│   │   │   │               ├── ComplaintService.java
│   │   │   │               └── UserService.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       ├── database/
│   │   │       │   └── complaints.sql
│   │   │       ├── static/
│   │   │       │   ├── admin.html
│   │   │       │   ├── index.html
│   │   │       │   ├── login.html
│   │   │       │   ├── script.js
│   │   │       │   ├── student.html
│   │   │       │   └── styles.css
│   │   │       └── templates/
│   │   │           ├── admin_dashboard.html
│   │   │           ├── dept_dashboard.html
│   │   │           ├── login.html
│   │   │           ├── register.html
│   │   │           └── student_dashboard.html
│   │   └── test/
│   │       └── java/
│   └── target/
│       ├── digital-complaint-system-0.0.1-SNAPSHOT.jar
│       └── ...
└── database/
    └── (additional DB assets if any)
\`\`\`


## 🗃️ Database Details

**Database Name:** \`comp\`
