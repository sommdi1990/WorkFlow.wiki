# API Documentation

## Base URL
```
http://localhost:8080/api
```

## Workflow Definitions

### Get All Definitions
```http
GET /workflow-definitions?page=0&size=20
```

**Response:**
```json
{
  "content": [
    {
      "id": "uuid",
      "name": "Employee Onboarding",
      "description": "Complete employee onboarding process",
      "version": 1,
      "status": "ACTIVE",
      "definition": "{\"steps\": []}",
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### Get Definition by ID
```http
GET /workflow-definitions/{id}
```

### Create Definition
```http
POST /workflow-definitions
Content-Type: application/json

{
  "name": "Employee Onboarding",
  "description": "Complete employee onboarding process",
  "status": "DRAFT",
  "definition": "{\"steps\": []}"
}
```

### Update Definition
```http
PUT /workflow-definitions/{id}
Content-Type: application/json

{
  "name": "Updated Name",
  "description": "Updated description"
}
```

### Activate Definition
```http
POST /workflow-definitions/{id}/activate
```

## Workflow Instances

### Get All Instances
```http
GET /workflow-instances?page=0&size=20
```

### Start Instance
```http
POST /workflow-instances/start/{workflowDefinitionId}?instanceName=My Instance
Content-Type: application/json

{
  "employeeId": "123",
  "department": "Engineering"
}
```

### Update Instance Status
```http
PUT /workflow-instances/{id}/status?status=COMPLETED
```

### Complete Instance
```http
POST /workflow-instances/{id}/complete
```

## Error Responses

### 400 Bad Request
```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/workflow-definitions"
}
```

### 404 Not Found
```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Workflow definition not found",
  "path": "/api/workflow-definitions/uuid"
}
```

### 500 Internal Server Error
```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "Database connection failed",
  "path": "/api/workflow-definitions"
}
```
