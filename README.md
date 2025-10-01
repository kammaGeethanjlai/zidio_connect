ZIDIO CONNECT - Backend

ZIDIO CONNECT is a web portal designed to connect students with recruiters, managing internships and job opportunities efficiently. This repository contains the backend code built with Java Spring Boot and MySQL.

Key Features

Authentication: Role-based login for Students, Recruiters, and Admins

Student Dashboard: Profile management, resume upload, apply & track applications

Recruiter Dashboard: Post jobs/internships, manage applications, shortlist/reject candidates

Admin Panel: User management, content moderation, analytics

Job/Internship Management: Listing, search/filter, notifications, bookmarks

Tech Stack

Backend: Java Spring Boot

Database: MySQL

Tools: Postman, Git/GitHub

Setup Instructions

Clone the repository

git clone https://github.com/yourusername/zidio-connect-backend.git
cd zidio-connect-backend


Configure MySQL Database

Create a database, e.g., zidio_connect_db

Update application.properties with your credentials:

spring.datasource.url=jdbc:mysql://localhost:3306/zidio_connect_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update


Run the Application

mvn clean install
mvn spring-boot:run


Test APIs

Use Postman or similar tools to test endpoints like:

POST /api/auth/register → Register user

POST /api/auth/login → Login user

GET /api/students/{id} → Fetch student profile

Folder Structure
zidio-connect-backend/
├── src/main/java/com/zidio/
│   ├── controller/       # REST API controllers
│   ├── dto/              # Data Transfer Objects
│   ├── model/            # Entity models
│   ├── repository/       # Spring Data JPA repositories
│   ├── service/          # Business logic
│   └── ZidioConnectApplication.java
├── src/main/resources/
│   └── application.properties
├── pom.xml               # Maven dependencies
└── README.md
