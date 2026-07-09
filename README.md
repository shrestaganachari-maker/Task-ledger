# Tasks Ledger

A simple full-stack Task Ledger application that allows users to create, view, update, and delete tasks. This project helps users keep track of their daily tasks and manage their work efficiently.

## Features

* Add new tasks
* View all tasks
* Update task status
* Delete tasks
* Store task information in a database
* Responsive and easy-to-use interface

## Project Structure

```
project-folder/
│
├── backend/
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## Technologies Used

### Backend

* Node.js
* Express.js
* Database: SQLite / MongoDB (depending on your implementation)
* CORS

### Frontend

* React.js
* Vite
* CSS

## Installation

### Backend

```bash
cd backend
npm install
npm start
```

The backend server runs on:

```text
http://localhost:5000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

## API Endpoints

### Get All Tasks

```http
GET /tasks
```

### Add a Task

```http
POST /tasks
```

### Update a Task

```http
PUT /tasks/:id
```

### Delete a Task

```http
DELETE /tasks/:id
```

## Task Object Example

```json
{
  "id": 1,
  "title": "Complete project report",
  "status": "Pending"
}
```

## Usage

1. Start the backend server.
2. Start the frontend application.
3. Open the application in your browser.
4. Add, edit, and manage your tasks.

## Future Enhancements

* User authentication
* Task categories
* Due dates and reminders
* Search and filter functionality
* Dark mode support

## Author

Developed as a simple full-stack Tasks Ledger project using React and Node.js.
