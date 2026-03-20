# JAVASCRIPT PROGRAM

A simple RESTful API for managing tasks (e.g., a to-do list) built with Node.js and Express.

## Features
- Retrieve all tasks
- Retrieve a specific task by ID
- Create a new task
- Update an existing task
- Delete a task

## Installation
1. Ensure you have Node.js installed (version 14 or higher).
2. Clone or download this project.
3. Navigate to the project directory in your terminal.
4. Run `npm install` to install dependencies.

## Running the App
- For production: `npm start`
- For development (with auto-restart): `npm run dev` (requires nodemon)

The server will start on `http://localhost:3000` by default.

## Testing the API
Use a tool like Postman, curl, or your browser to test the endpoints.

### Examples:
- **GET all tasks**: `curl http://localhost:3000/tasks`
- **GET a task**: `curl http://localhost:3000/tasks/1`
- **POST a new task**: `curl -X POST http://localhost:3000/tasks -H "Content-Type: application/json" -d '{"title": "Buy groceries", "completed": false}'`
- **PUT update a task**: `curl -X PUT http://localhost:3000/tasks/1 -H "Content-Type: application/json" -d '{"completed": true}'`
- **DELETE a task**: `curl -X DELETE http://localhost:3000/tasks/1`

### Response Formats
- Successful GET/POST/PUT: JSON object or array.
- Successful DELETE: 204 No Content.
- Errors: JSON with an `error` field (e.g., 404 for not found, 400 for bad request).

## Project Structure
- `app.js`: Express app setup, routes, and middleware.
- `server.js`: Server startup.
- `package.json`: Dependencies and scripts.

## Notes
- Data is stored in memory (resets on restart). For persistence, integrate a database like MongoDB.
- This app demonstrates core Node.js and Express concepts, including routing, middleware, and HTTP methods.