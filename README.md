🧩 Task Tracker — Full Stack Application

A complete Task Management System featuring a Node.js + Express + SQLite backend and a React frontend.
This project allows users to register, log in securely, manage their tasks (create, edit, filter, and complete), and view insightful task summaries — all within a modern web interface.

📋 Table of Contents

Features

Tech Stack

Architecture Overview

Backend (API)

Database Schema

API Endpoints

Authentication

Database Initialization

Frontend (React App)

Setup & Installation

Application Flow

Components Overview

Project Structure

Error Handling

Testing with Postman

Usage Guide

License

✨ Features
🧠 Core Capabilities

User Authentication: Secure user registration and login with password hashing.

Task Management: Create, read, update, and filter tasks by status, priority, and due date.

Task Insights Dashboard: View summaries of open tasks, upcoming deadlines, and high-priority items.

JWT-based Security: Token-based authentication for all protected endpoints.

Responsive Frontend: Beautiful, minimal React SPA connected to the backend API.

Live Synchronization: Task list and insights panel auto-refresh after changes.

🛠 Tech Stack
Layer	Technology
Frontend	React, Vite, JavaScript, CSS
Backend	Node.js, Express.js
Database	SQLite
Security	bcrypt, JSON Web Token (JWT)
Environment Config	dotenv
🧩 Architecture Overview
Frontend (React)  →  Backend (Express API)  →  SQLite Database
   |                     |                         |
   |  fetch() / axios    |  SQL queries (db.js)    |  Data persistence


The frontend communicates with the backend at http://localhost:3000/api, and handles session management using a stored JWT token.

💾 Backend (API)
Database Schema

Database: task_tracker.db

Tables

users

Column	Type	Constraints
id	INTEGER	PRIMARY KEY, AUTOINCREMENT
name	TEXT	NOT NULL
email	TEXT	UNIQUE, NOT NULL
password_hash	TEXT	NOT NULL

tasks

Column	Type	Constraints
id	INTEGER	PRIMARY KEY, AUTOINCREMENT
user_id	INTEGER	FOREIGN KEY → users(id)
title	TEXT	NOT NULL
description	TEXT	Optional
status	TEXT	Default: 'Open', values: Open / Done
priority	TEXT	Low / Medium / High
due_date	DATE	NOT NULL
API Endpoints
1. User Authentication
Register User

POST /api/users/register
Request Body:

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword"
}


Response:

{ "message": "User registered successfully" }

Login User

POST /api/users/login
Request Body:

{
  "email": "john@example.com",
  "password": "securepassword"
}


Response:

{ "token": "JWT_TOKEN_HERE" }

2. Task Management

All endpoints below require:

Authorization: Bearer <JWT_TOKEN>

Create Task

POST /api/tasks

{
  "title": "Finish project",
  "description": "Complete the backend API",
  "priority": "High",
  "due_date": "2025-11-05"
}


Response:

{ "id": 1, "message": "Task created" }

Get Tasks

GET /api/tasks

Query Parameters:

status=Open | Done
priority=Low | Medium | High
sort=due_date
order=asc | desc
page=1
limit=5


Response: Array of task objects.

Update Task

PATCH /api/tasks/:id

{
  "status": "Done",
  "priority": "Medium"
}


Response:

{ "message": "Task updated" }

3. User Insights

GET /api/insights
Response:

{
  "totalOpen": 5,
  "priorityCount": [
    {"priority": "High", "c": 3},
    {"priority": "Medium", "c": 2}
  ],
  "dueSoon": 2,
  "timeline": [
    {"due_date": "2025-11-01", "count": 1},
    {"due_date": "2025-11-03", "count": 2}
  ],
  "summary": "You have 5 open tasks. Most are High priority! 2 due within 3 days."
}

Authentication

Tokens issued at login, expire in 1 day.

Secure routes validated via middleware.

Authorization: Bearer <JWT_TOKEN>

Database Initialization (SQLite)

Create and initialize your database:

sqlite3 task_tracker.db < init_db.sql


init_db.sql

CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS tasks (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'Open',
  priority TEXT,
  due_date DATE NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

💻 Frontend (React App)
Setup & Installation (Frontend)

Create React Project

npm create vite@latest task-tracker-frontend -- --template react
cd task-tracker-frontend
npm install


Set API Base URL
Edit src/api.js

const API_BASE = "http://localhost:3000/api"; // Match backend URL

export async function apiRequest(endpoint, method = "GET", body = null, auth = false) {
  // ... core API helper logic
}


Run the Frontend

npm run dev


Access the app at:
➡️ http://localhost:5173

Application Flow

Login/Register: User obtains JWT token → stored in localStorage.

Dashboard: If token exists, dashboard loads tasks and insights.

Auto Refresh: After task creation/update, the refreshFlag toggles, reloading all task data and insights.

Logout: Removes token and returns to login screen.

Components Breakdown
Component	Description	API Endpoint(s)
Login.jsx	Handles login and token storage	POST /api/users/login
Register.jsx	New user registration	POST /api/users/register
TaskForm.jsx	Create new task	POST /api/tasks
TaskList.jsx	Display, filter, and update tasks	GET /api/tasks, PATCH /api/tasks/:id
InsightsPanel.jsx	Displays summary stats	GET /api/insights
api.js	Fetch abstraction with JWT headers	—
App.jsx	Main container managing auth and refresh state	—
📁 Project Structure
task-tracker/
├── backend/
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── task.controller.js
│   │   └── insights.controller.js
│   ├── database/db.js
│   ├── middlewares/
│   │   ├── auth.js
│   │   └── errorHandler.js
│   ├── routes/
│   │   ├── users.router.js
│   │   ├── tasks.router.js
│   │   └── insights.router.js
│   ├── utils/generateToken.js
│   ├── server.js
│   └── .env
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── api.js
    │   ├── index.css
    │   ├── components/
    │   │   ├── Login.jsx
    │   │   ├── Register.jsx
    │   │   ├── TaskForm.jsx
    │   │   ├── TaskList.jsx
    │   │   └── InsightsPanel.jsx
    └── package.json

⚠️ Error Handling
Code	Message	Description
400	Bad Request	Invalid or missing fields
401	Unauthorized	Missing or invalid JWT token
403	Forbidden	Token verification failed
500	Internal Server Error	Generic server-side error
🧪 Testing with Postman

You can import the provided Postman collection JSON to test endpoints quickly.
Replace {{JWT_TOKEN}} with your actual token from login.

🚀 Usage

Start Backend

cd backend
npm install
node server.js


Runs on: http://localhost:3000

Start Frontend

cd frontend
npm run dev


Runs on: http://localhost:5173

Workflow

Register → Login → Copy JWT → Manage Tasks → View Insights

🪪 License

This project is licensed under the MIT License — free to use, modify, and distribute.
