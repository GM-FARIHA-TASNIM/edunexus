# EduNexus

### National Education & Student Analytics Platform

![Project Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB)
![Backend](https://img.shields.io/badge/Backend-Express.js-000000)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1)
![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E)

## 📌 Project Overview

EduNexus is a centralized, multi-institution education management and student analytics platform designed to connect schools, colleges, and universities through a unified web-based system.

The platform aims to streamline academic and administrative activities, including student admissions, enrollment, curriculum management, teacher allocation, attendance, examinations, grading, financial records, scholarships, and educational analytics.

EduNexus is being developed as an individual academic project for both Database Management Systems (DBMS) and Software Engineering (SE) courses.

## 🎯 Project Objectives

- Develop a unified platform for schools, colleges, and universities.
- Design a well-structured and normalized relational database.
- Centralize academic and administrative information.
- Ensure data integrity, security, and consistency.
- Automate educational management workflows.
- Provide meaningful student and institutional analytics.
- Implement secure role-based access control.
- Develop a modern, responsive, and user-friendly application.

## ✨ Planned Features

| Module                 | Features                                                                         |
| ---------------------- | -------------------------------------------------------------------------------- |
| Institution Management | Institution registration, campuses, departments, and academic configuration      |
| User Management        | Authentication, authorization, roles, and permissions                            |
| Admission & Enrollment | Student applications, admission approval, and enrollment history                 |
| Academic Management    | Programs, subjects, courses, curricula, and prerequisites                        |
| Teacher Management     | Teacher profiles, course allocation, and class scheduling                        |
| Attendance Management  | Daily attendance, course attendance, and absence tracking                        |
| Examination & Grading  | Assessments, marks, grading, GPA, CGPA, and result publication                   |
| Finance Management     | Fees, invoices, payments, and scholarships                                       |
| Education Analytics    | Student performance, enrollment trends, attendance, and institutional statistics |
| Communication          | Announcements, notifications, academic alerts, and audit logs                    |

## 👥 User Roles

- **Super Admin:** Platform-wide institution management and educational analytics.
- **Institution Admin:** Institution-specific academic and administrative management.
- **Teacher:** Assigned courses, attendance, assessments, and student performance.
- **Student:** Academic information, attendance, results, financial records, and personal analytics.

## 🛠️ Technology Stack

| Category              | Technology                  |
| --------------------- | --------------------------- |
| Frontend              | React.js, Vite              |
| UI/UX                 | Tailwind CSS, shadcn/ui     |
| Animation             | Framer Motion               |
| Backend               | Node.js, Express.js         |
| Database              | MySQL                       |
| Programming Languages | JavaScript, SQL             |
| Database Driver       | mysql2                      |
| API Architecture      | REST API                    |
| Data Visualization    | Recharts                    |
| API Testing           | Postman                     |
| Database Management   | MySQL Workbench, phpMyAdmin |
| Diagram Design        | Draw.io                     |
| Version Control       | Git, GitHub                 |

## 🗄️ Database Design

EduNexus will use a relational database architecture with more than 40 interconnected tables. The current proposed schema contains 57 tables, subject to final ER/EER design validation.

The database will demonstrate:

- Entity-Relationship (ER) Modeling
- Enhanced Entity-Relationship (EER) Modeling
- Strong and Weak Entities
- Specialization and Generalization
- Cardinality and Participation Constraints
- ER-to-Relational Mapping
- Primary, Foreign, and Composite Keys
- Database Normalization up to 3NF
- SQL Joins and Subqueries
- Aggregate Functions
- Views
- Stored Procedures
- Triggers
- Transactions
- Indexing and Query Optimization
- Referential Integrity

The ER/EER diagram, relational schema, database implementation, and application functionality will be maintained consistently throughout development.

## 🏗️ Proposed System Architecture

```text
React.js Frontend
        |
        | REST API
        |
Node.js + Express.js Backend
        |
        | mysql2
        |
    MySQL Database
```

## 📂 Proposed Project Structure

```text
edunexus/
├── frontend/
├── backend/
├── database/
│   ├── schema/
│   ├── seeds/
│   ├── migrations/
│   ├── views/
│   ├── triggers/
│   ├── procedures/
│   └── queries/
├── documentation/
│   ├── ERD/
│   ├── Relational-Schema/
│   ├── Normalization/
│   ├── SRS/
│   ├── UML/
│   └── Testing/
├── .gitignore
└── README.md
```

## 📋 Software Development Methodology

The project will follow an incremental and iterative software development approach. Each functional module will be designed, implemented, integrated, and tested progressively.

## 🚀 Development Roadmap

- [ ] Requirement Analysis
- [ ] Project Proposal
- [ ] Entity and Attribute Identification
- [ ] ER/EER Diagram Design
- [ ] ER-to-Relational Mapping
- [ ] Database Normalization
- [ ] MySQL Database Implementation
- [ ] Backend Development
- [ ] Authentication and Authorization
- [ ] Frontend Development
- [ ] Functional Module Integration
- [ ] Analytics Dashboard Development
- [ ] Software and Database Testing
- [ ] Project Deployment
- [ ] Final Documentation

## 🔒 Security and Data Integrity

The system will implement secure authentication, role-based authorization, institution-specific data isolation, input validation, database constraints, and appropriate transaction management.

Sensitive credentials and personal information will not be stored in the public repository. Synthetic academic data will be used for development and testing.

## 📊 Project Status

**Currently under development.**

This repository will be updated progressively with source code, database scripts, documentation, and development milestones.

## 🎓 Academic Information

- **Project Type:** Individual Academic Project
- **Courses:** Database Management Systems & Software Engineering
- **Department:** Computer Science and Engineering
- **University:** Bangladesh Army International University of Science and Technology (BAIUST)

## 👩‍💻 Developer

**Fariha Tasnim**

B.Sc. in Computer Science and Engineering  
Bangladesh Army International University of Science and Technology (BAIUST)

[GitHub Profile](https://github.com/GM-FARIHA-TASNIM)

---

**EduNexus — Connecting Education, Empowering Insights.**
