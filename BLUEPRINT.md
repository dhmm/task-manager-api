# Task Manager API - Blueprint & Requirements

## 1. Overview
The Task Manager API is a RESTful web service that allows users to manage tasks and organize them into projects. It provides comprehensive CRUD operations and task completion tracking.

## 2. User Stories

### US-1: Task Management
**As a** user
**I want to** create, view, update, and delete tasks
**So that** I can manage my work items efficiently

**Acceptance Criteria:**
- User can create a task with title, description, and due date
- User can view all tasks or a specific task by ID
- User can update task details
- User can delete tasks that are no longer needed
- Task includes completion status (complete/incomplete)

### US-2: Task Completion
**As a** user
**I want to** mark tasks as complete
**So that** I can track my progress

**Acceptance Criteria:**
- User can mark any task as complete
- Completed tasks retain all their information
- System updates completion status immediately

### US-3: Project Organization
**As a** user
**I want to** organize tasks into projects
**So that** I can group related work items

**Acceptance Criteria:**
- User can create projects with name and description
- User can assign tasks to projects
- User can view all tasks within a project
- Deleting a project removes all associated tasks

### US-4: Task Filtering
**As a** user
**I want to** filter tasks by project and status
**So that** I can focus on specific work areas

**Acceptance Criteria:**
- User can retrieve all tasks for a specific project
- System shows project information with each task
- Tasks without projects are still accessible

## 3. Functional Requirements

### FR-1: Task CRUD Operations
- **FR-1.1**: System shall allow creating tasks with mandatory title and optional description/due date
- **FR-1.2**: System shall retrieve all tasks or individual tasks by ID
- **FR-1.3**: System shall allow updating any task field
- **FR-1.4**: System shall allow deleting tasks
- **FR-1.5**: System shall automatically set creation timestamp

### FR-2: Project CRUD Operations
- **FR-2.1**: System shall allow creating projects with mandatory name
- **FR-2.2**: System shall retrieve all projects with their tasks
- **FR-2.3**: System shall allow updating project details
- **FR-2.4**: System shall cascade delete tasks when project is deleted

### FR-3: Task-Project Association
- **FR-3.1**: System shall allow assigning tasks to projects
- **FR-3.2**: System shall allow tasks to exist without projects
- **FR-3.3**: System shall prevent assigning tasks to non-existent projects

## 4. API Specifications

### Tasks Endpoints

#### Create Task
```
POST /api/tasks
Request Body: { "title": "string", "description": "string", "dueDate": "ISO8601", "projectId": int }
Response: 201 Created with task object
```

#### Get All Tasks
```
GET /api/tasks
Response: 200 OK with array of tasks
```

#### Get Task by ID
```
GET /api/tasks/{id}
Response: 200 OK with task object, or 404 Not Found
```

#### Update Task
```
PUT /api/tasks/{id}
Request Body: Complete task object
Response: 204 No Content, or 404 Not Found
```

#### Delete Task
```
DELETE /api/tasks/{id}
Response: 204 No Content, or 404 Not Found
```

#### Complete Task
```
PATCH /api/tasks/{id}/complete
Response: 204 No Content, or 404 Not Found
```

### Projects Endpoints

#### Create Project
```
POST /api/projects
Request Body: { "name": "string", "description": "string" }
Response: 201 Created with project object
```

#### Get All Projects
```
GET /api/projects
Response: 200 OK with array of projects including tasks
```

#### Get Project by ID
```
GET /api/projects/{id}
Response: 200 OK with project object, or 404 Not Found
```

#### Get Project Tasks
```
GET /api/projects/{id}/tasks
Response: 200 OK with array of tasks, or 404 Not Found
```

## 5. Test Scenarios

### Scenario 1: Create and Complete Task
**Given** the system is running
**When** user creates a task with title "Write tests"
**And** user marks the task as complete
**Then** task status should be "IsComplete: true"

### Scenario 2: Organize Tasks in Project
**Given** a project "Website Redesign" exists
**When** user creates 3 tasks assigned to this project
**Then** GET /api/projects/{id}/tasks should return all 3 tasks

### Scenario 3: Delete Project Cascade
**Given** a project with 5 tasks exists
**When** user deletes the project
**Then** all 5 tasks should also be deleted

### Scenario 4: Update Task Details
**Given** a task with title "Old Title" exists
**When** user updates title to "New Title" and adds due date
**Then** GET /api/tasks/{id} should return updated values

### Scenario 5: Handle Not Found
**Given** no task with ID 999 exists
**When** user requests GET /api/tasks/999
**Then** system should return 404 Not Found

## 6. Non-Functional Requirements

### NFR-1: Performance
- API response time should be < 200ms for standard operations
- Support at least 100 concurrent users

### NFR-2: Data Persistence
- Use in-memory database for development
- All data survives during application runtime

### NFR-3: API Documentation
- Swagger/OpenAPI documentation must be available
- All endpoints must be documented with request/response examples

### NFR-4: Error Handling
- Return appropriate HTTP status codes
- Provide meaningful error messages
- Validate all input data

## 7. Constraints
- .NET 6.0 or higher required
- RESTful API principles must be followed
- JSON format for all requests and responses
- UTC timezone for all timestamps
