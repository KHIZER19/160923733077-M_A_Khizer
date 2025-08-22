<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>

  <header>
    <h1>🚀 Task Manager REST API</h1>
    <p>Manage tasks with ease using this lightweight Spring Boot-based RESTful API powered by in-memory storage.</p>
  </header>

  <section>
    <h2>🔧 Overview</h2>
    <p>This project provides a simple task management solution via a RESTful interface. Ideal for learning and testing purposes, it allows you to perform full CRUD operations without any database setup.</p>
  </section>

  <section>
    <h2>🗂️ Components & Architecture</h2>
    <ul>
      <li><strong>Model: Task</strong> – Includes <code>id</code>, <code>title</code>, <code>description</code>, and <code>status</code>.</li>
      <li><strong>Enum: Status</strong> – Defines task states: <code>TODO</code>, <code>IN_PROGRESS</code>, <code>COMPLETED</code>, <code>BLOCKED</code>.</li>
      <li><strong>Service: TaskService</strong> – Core business logic using a <code>HashMap</code> for task storage.</li>
      <li><strong>Controller: TaskController</strong> – Exposes endpoints under the route <code>/tasks</code>.</li>
    </ul>
  </section>

  <section>
    <h2>🌟 Key Features</h2>
    <ul>
      <li>No database setup required – stores data in memory</li>
      <li>Supports Create, Read, Update, and Delete operations</li>
      <li>Clean code separation: Model, Service, Controller</li>
      <li>Built-in status control via enums</li>
      <li>Postman-friendly: Easy to test endpoints</li>
    </ul>
  </section>

  <section>
    <h2>🌐 Available Endpoints</h2>
    <ul>
      <li><strong>POST</strong> <code>/tasks</code> – Add a new task</li>
      <li><strong>GET</strong> <code>/tasks</code> – Retrieve all tasks</li>
      <li><strong>GET</strong> <code>/tasks/{id}</code> – Get a specific task by ID</li>
      <li><strong>PUT</strong> <code>/tasks/{id}</code> – Update an existing task</li>
      <li><strong>DELETE</strong> <code>/tasks/{id}</code> – Remove a task</li>
    </ul>
  </section>

  <section>
    <h2>📬 Testing with Postman</h2>
    <p>Follow the steps below to test the API using Postman:</p>
    <ol>
      <li>Launch Postman</li>
      <li>Create a new collection for the Task API</li>
      <li>Add requests as described below</li>
    </ol>

  <div>
  <h3>🟢 Create Task – <code>POST /tasks</code></h3>
  <img src="https://github.com/AbdulRafe-ux/160923733084-Abdul-Rafe-Afzal/blob/main/Post.png" alt="Postman - POST request" width="600">
</div>

<div>
  <h3>🔍 Fetch Tasks – <code>GET /tasks</code> or <code>/tasks/{id}</code></h3>
  <img src="https://github.com/AbdulRafe-ux/160923733084-Abdul-Rafe-Afzal/blob/main/Get.png" alt="Postman - GET request" width="600">
</div>

<div>
  <h3>✏️ Update Task – <code>PUT /tasks/{id}</code></h3>
  <img src="https://github.com/AbdulRafe-ux/160923733084-Abdul-Rafe-Afzal/blob/main/Put.png" alt="Postman - PUT request" width="600">
</div>

<div>
  <h3>🗑️ Delete Task – <code>DELETE /tasks/{id}</code></h3>
  <img src="https://github.com/AbdulRafe-ux/160923733084-Abdul-Rafe-Afzal/blob/main/Delete.png" alt="Postman - DELETE request" width="600">
</div>


</body>
</html>

