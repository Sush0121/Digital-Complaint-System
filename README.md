# Digital-Complaint-System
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
