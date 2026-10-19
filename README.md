# Student Information System

A simple and user-friendly **Student Information System** built using **Node.js, Express.js, and Pug**. The application provides a web-based interface to efficiently manage student records and perform essential **CRUD (Create, Read, Update, Delete)** operations. record all details 
Details storage 
use multiple dataset 

## Features

* Add new student records
* View all student records
* View complete details of individual students
* Edit and update student information
* Delete student records
* use for storage 
* Store student data using JSON file storage
* Responsive and user-friendly interface
* Dynamic web pages using the Pug Template Engine
* Separate details page for each student
* Pre-filled update form with existing student information
* Form validation for student data
* Success and error messages for Add, Update, and Delete operations
* Complete CRUD functionality

## Technologies Used

* **Node.js** – Provides the server-side runtime environment.
* **Express.js** – Handles server requests, routing, and backend functionality.
* **Pug** – Used as a template engine to create dynamic web pages.
* **HTML5** – Provides the structure of the web pages.
* **CSS3** – Used for styling and responsive design.
* **JavaScript** – Adds functionality and interactivity to the application.
* **JSON File Storage** – Stores and manages student records.
* **MongoDB** - Store the data.

##  Project Structure

```text
student-info-app/
│
├── app.js
├── students.json
├── package.json
├── package-lock.json
│
├── bin/
│   └── www
│
├── public/
│   ├── images/
│   ├── javascripts/
│   └── stylesheets/
│       └── style.css
│
├── routes/
│   ├── index.js
│   └── users.js
│
└── views/
    ├── layout.pug
    ├── index.pug
    ├── edit.pug
    └── error.pug
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/student-info-app.git
```

Go to the project folder:

```bash
cd student-info-app
```

Install dependencies:

```bash
npm install
```

## ▶️ Run the Application

Start the server:

```bash
npm start
```

Open your browser and visit:

```text
http://localhost:3000
```

## 📌 CRUD Operations

| Operation | Description              |
| --------- | ------------------------ |
| Create    | Add a new student        |
| Read      | View all students        |
| Update    | Edit student information |
| Delete    | Remove a student         |

## Screenshot
<img width="2879" height="1473" alt="Screenshot 2026-08-18 201458" src="https://github.com/user-attachments/assets/ba801aa8-f5a0-48f8-b9a8-b35cf95f1229" />

## Learning Outcomes – Student Information System

After completing the **Student Information System** project, students will be able to:

* Understand the basic concepts and working of a Student Information Management System.
* Develop skills in **CRUD operations** — Create, Read, Update, and Delete student records.
* Add and manage student information efficiently using a database.
* **Update existing student records** whenever required.
* **Delete student records** securely and efficiently.
* Implement search functionality to quickly find student information.
* Apply frontend and backend development concepts in a real-world application.
* Understand database connectivity, data storage, and data handling.
* Design a responsive and user-friendly interface.
* Implement basic data validation and security practices.
* Improve problem-solving and programming skills through practical development.
* Gain hands-on experience in developing a complete **real-world information management system**.


## 🎯 Purpose

This project was created to practice **Express.js routing, Pug templates, form handling, CRUD operations, and file-based data storage**.

## 👩‍💻 Author

**Simran Tripathi**

MCA Student
Chandigarh University

## 📄 License

This project is created for educational and learning purposes.
