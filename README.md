# Task Manager API

A simple .NET Core Web API for managing tasks and projects.

## Technology Stack
- .NET 6.0
- ASP.NET Core Web API
- Entity Framework Core (In-Memory Database)
- Swagger/OpenAPI

## Features
- Create, read, update, delete tasks
- Assign tasks to projects
- Mark tasks as complete/incomplete
- Filter tasks by status and project

## API Endpoints

### Tasks
- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/{id}` - Get task by ID
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task
- `PATCH /api/tasks/{id}/complete` - Mark task as complete

### Projects
- `GET /api/projects` - Get all projects
- `GET /api/projects/{id}` - Get project by ID
- `POST /api/projects` - Create new project
- `PUT /api/projects/{id}` - Update project
- `DELETE /api/projects/{id}` - Delete project
- `GET /api/projects/{id}/tasks` - Get all tasks for a project

## Running the Application

```bash
dotnet restore
dotnet run
```

The API will be available at `https://localhost:5001` and `http://localhost:5000`.

## Testing
Access Swagger UI at `https://localhost:5001/swagger`
