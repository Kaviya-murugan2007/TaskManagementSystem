# Task Management System

A RESTful Task Management API built using Node.js, Express.js and MongoDB.

## Features

- Create new tasks
- View all tasks
- View a single task
- Update existing tasks
- Delete tasks
- Filter tasks by status
- Filter tasks by priority
- Search tasks by title
- Sort tasks
- View task statistics
- Input validation
- Error handling

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript
- Postman

## Project Structure

TaskManagementSystem/
│
├── config/
│   └── db.js
├── controllers/
│   └── taskController.js
├── middleware/
│   └── errorMiddleware.js
├── models/
│   └── taskModel.js
├── routes/
│   └── taskRoutes.js
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md

## Installation

1. Clone the repository.

2. Install dependencies:

   npm install

3. Configure the .env file:

   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/taskmanagement

4. Start development server:

   npm run dev

## API Base URL

http://localhost:5000/api/tasks

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Get all tasks |
| POST | / | Create a task |
| GET | /:id | Get task by ID |
| PATCH | /:id | Update task |
| DELETE | /:id | Delete task |
| GET | /stats | Get task statistics |

## Filtering and Searching

- Filter by status: ?status=Pending
- Filter by priority: ?priority=High
- Search by title: ?search=project
- Sort oldest first: ?sort=oldest
- Sort by due date: ?sort=dueDate

## Task Status

- Pending
- In Progress
- Completed

## Task Priority

- Low
- Medium
- High

## Developer

Kaviya Murugan

## License

ISC