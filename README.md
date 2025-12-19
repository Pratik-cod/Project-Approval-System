# Student Project Approval & Notification System

A web-based application designed to streamline the student project submission and approval process within an academic environment. The system allows students to submit project details and abstracts, while HODs can review, approve, or reject submissions and notify students accordingly.

---

## Features

### Student Module

* Student registration and login
* Project submission with abstract upload
* View project status: Pending, Approved, Rejected
* Receive approval or rejection notifications

### HOD Module

* HOD registration and login
* View all student project submissions
* Download project abstracts
* Approve or reject projects with remarks

### General Features

* Role-based authentication and authorization
* Secure password hashing
* File upload handling
* Dashboard-based workflow
* Real-time status updates via notifications

---

## Tech Stack

* Frontend: EJS, HTML, CSS, Bootstrap
* Backend: Node.js, Express.js
* Database: MongoDB (Mongoose)
* Authentication: Session-based authentication, bcrypt
* File Uploads: Multer

---

## Project Workflow

1. Student signs up and logs in
2. Student submits project details along with abstract
3. Project status is set to Pending
4. HOD logs in and reviews submissions
5. HOD approves or rejects the project
6. Student receives notification and updated status on dashboard

---

## Database Schemas

### Student

* Name
* Email
* Password
* Role

### HOD

* Name
* Email
* Password
* Department
* Role

### Project

* Student ID
* Project Title
* Domain
* Technologies
* Abstract File
* Status
* HOD Remark
* Submission Date

### Notification

* Student ID
* Message
* Read Status
* Created At

---

## Installation & Setup

1. Clone the repository

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory

   ```bash
   cd student-project-approval-system
   ```

3. Install dependencies

   ```bash
   npm install
   ```

4. Configure environment variables

   * MongoDB connection string
   * Session secret

5. Start the server

   ```bash
   npm start
   ```

6. Run the application locally after setup. The project is intended to be cloned and executed in a local development environment.

---

## Folder Structure

* /models – Mongoose schemas
* /routes – Application routes
* /views – EJS templates
* /public – Static assets (CSS, JS)
* /uploads – Abstract files

---

## Future Enhancements

* Email notifications
* Admin role
* Search and filter projects
* Deployment on cloud platform

---

## Author

Pratik Rane

---

This project demonstrates practical implementation of full-stack web development concepts, role-based workflows, and real-world academic use cases.
