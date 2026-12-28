# Task Management System

A RESTful Task Management API developed using Node.js, Express.js, and MongoDB. This application allows users to create, manage, update, delete, search, filter, sort, and paginate tasks.

## Features

- Create new tasks
- View all tasks
- View a single task by ID
- Update existing tasks
- Delete tasks
- Filter tasks by status
- Filter tasks by priority
- Search tasks by title
- Sort tasks
- Paginate task results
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
- Git and GitHub

## Project Structure

```text
TaskManagementSystem/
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
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Kaviya-murugan2007/TaskManagementSystem.git
```

2. Navigate to the project folder:

```bash
cd TaskManagementSystem
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskmanagement
```

5. Start the development server:

```bash
npm run dev
```

## API Base URL

**Local:**

```text
http://localhost:5000/api/tasks
```

**Live Deployment:**

```text
https://taskmanagementsystem-1-ciou.onrender.com/api/tasks
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/tasks | Get all tasks |
| POST | /api/tasks | Create a task |
| GET | /api/tasks/:id | Get task by ID |
| PATCH | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |
| GET | /api/tasks/stats | Get task statistics |

## Filtering, Searching and Sorting

- Filter by status: `?status=Pending`
- Filter by priority: `?priority=High`
- Search by title: `?search=project`
- Sort oldest first: `?sort=oldest`
- Sort by due date: `?sort=dueDate`

## Pagination

The API supports pagination to retrieve tasks in smaller groups.

**Query Parameters:**

- `page` – Page number (default: 1)
- `limit` – Number of tasks per page (default: 10, maximum: 100)

**Example Request:**

```http
GET /api/tasks?page=1&limit=5
```

**Pagination Response Fields:**

- `totalTasks` – Total number of matching tasks
- `currentPage` – Current page number
- `totalPages` – Total number of pages
- `limit` – Number of tasks per page
- `data` – Tasks returned on the current page

Pagination can also be combined with filtering and searching.

Example:

```http
GET /api/tasks?status=Pending&page=1&limit=5
```

## Task Status

- Pending
- In Progress
- Completed

## Task Priority

- Low
- Medium
- High

## Error Handling

The API handles:

- Missing required fields
- Invalid task IDs
- Invalid input values
- Database validation errors
- Server errors

## Testing

API endpoints were tested using Postman, including CRUD operations, filtering, searching, sorting, pagination, and task statistics. Both local and live API endpoints were tested successfully.

## Deployment

**Platform:** Render

**Database:** MongoDB Atlas

**Live API URL:** https://taskmanagementsystem-1-ciou.onrender.com

## AI Usage

AI tools were used for learning assistance, debugging, understanding API development, and improving project documentation.

## Developer

Kaviya Murugan

## License

ISC