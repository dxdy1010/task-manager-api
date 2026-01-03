Task Management API (NestJS)
A simple Task Management REST API built with NestJS and TypeScript.
This project demonstrates clean backend architecture, RESTful design, validation, and basic authentication.

Features
Create, read, update, and delete tasks


Filter tasks by status


In-memory data storage


Input validation using DTOs


API-key–based authentication


Business rule enforcement:


Completed tasks cannot be edited or deleted



Tech Stack
Framework: NestJS


Language: TypeScript


Database: In-memory storage


Authentication: API Key (custom NestJS guard)


Validation: class-validator



Project Structure
src/
├── common/
│   ├── enums/
│   │   └── task-status.enum.ts
│   └── guards/
│       └── api-key.guard.ts
├── tasks/
│   ├── dto/
│   │   ├── create-task.dto.ts
│   │   └── update-task.dto.ts
│   ├── entities/
│   │   └── task.entity.ts
│   ├── tasks.controller.ts
│   └── tasks.service.ts
└── app.module.ts

Authentication
All endpoints are protected using an API key.
Required Header
x-api-key: my-secret-key
Requests without this header will return 401 Unauthorized.

API Endpoints
Create Task
POST /tasks
Body
{
  "title": "Learn NestJS",
  "description": "Prepare for technical interview",
  "dueDate": "2026-01-10"
}

Get All Tasks
GET /tasks

Filter Tasks by Status
GET /tasks?status=pending
Valid statuses:
pending


in_progress


completed



Get Task by ID
GET /tasks/:id

Update Task
PATCH /tasks/:id
Tasks with status completed cannot be updated

Delete Task
DELETE /tasks/:id
Tasks with status completed cannot be deleted

Setup Instructions
# Install dependencies
npm install

# Start the server
npm run start:dev
Server runs on:
http://localhost:3000

Key Design Decisions
Thin controllers, fat services to separate routing from business logic


In-memory storage for simplicity and test scope


DTO-based validation to ensure clean input handling


Custom Guard for authentication instead of overengineering with JWT



Assumptions
Data persistence is not required for this test


API key authentication is sufficient for demonstration purposes


Single-user context (no multi-tenancy)



How Would I Scale This Service?
Replace in-memory storage with a persistent database (PostgreSQL or MongoDB)


Add pagination and indexing for large task datasets


Introduce caching (Redis) for frequently accessed queries


Containerize using Docker and deploy behind a load balancer


Use environment variables for secrets and configuration



How Would I Handle Background Jobs?
Use a job queue system like BullMQ or RabbitMQ


Offload tasks such as:


Email notifications


Task reminders


Status-based automation


Workers would process jobs asynchronously to keep the API responsive



What Would I Improve With More Time?
Persistent database integration


Role-based authentication (JWT + roles)


Task ownership per user


Unit and integration tests


OpenAPI (Swagger) documentation


Rate limiting and monitoring



Submission Notes
This project is designed to prioritize clarity, correctness, and simplicity while following NestJS best practices.


