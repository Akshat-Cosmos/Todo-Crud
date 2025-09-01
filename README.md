# Todo-Crud
MERN Fresher Test Task
Objective

Build a Todo Management Application using the MERN Stack (MongoDB, Express, React, Node.js) that demonstrates your ability to handle full CRUD operations and implement basic search/filter functionality.

Requirements
Frontend (React.js)

Build a clean and simple UI for managing todos.

Features:

Add a new todo.

List all todos.

Update an existing todo (edit text/status).

Delete a todo.

Search/filter todos by keyword.

Use functional components and React Hooks (useState, useEffect).

(Optional) Add simple styling using CSS/Bootstrap/Tailwind.

Backend (Node.js + Express.js)

Create a REST API with the following endpoints:

POST /todos → Add a new todo.

GET /todos → Fetch all todos (support query for search/filter).

PUT /todos/:id → Update a todo by ID.

DELETE /todos/:id → Delete a todo by ID.

Handle errors and return proper status codes (200, 400, 404).

Database (MongoDB)

Create a collection todos with schema:

{
  "title": "string",
  "completed": "boolean",
  "createdAt": "date"
}


Ensure CRUD operations work properly with MongoDB.

Evaluation Criteria

Correct implementation of CRUD operations.

Clean and understandable code structure.

Working frontend-backend integration.

Proper API usage and data handling.

Bonus points for UI design and error handling.
