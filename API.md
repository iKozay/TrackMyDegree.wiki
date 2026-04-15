# TrackMyDegree API OpenAPI Summary

Generated from [Swagger OpenAPI](http://localhost:8000/api/api-docs/) (Only accessible in dev environment).

## Coverage Overview

| Tag | Purpose | Operations |
|---|---|---:|
| Admin | Mongo-backed administrative endpoints | 5 |
| CoursePools | Course pool retrieval | 2 |
| Courses | Course listing and lookup | 2 |
| CreditForms | Credit form management and PDF serving | 6 |
| Degree Audit | Degree audit generation | 2 |
| Degrees | Degree program and credit metadata | 4 |
| Timelines | Timeline CRUD and user timeline deletion | 5 |
| Users | User profile and composite user data | 3 |

## Main Endpoint Groups

### Admin

- GET /admin/collections
- GET /admin/collections/{collectionName}/documents
- DELETE /admin/collections/{collectionName}/clear
- GET /admin/connection-status
- POST /admin/catalogs-update

Notes:
- Supports collection browsing, keyword search with pagination, bulk clear, and catalog update flows.
- Catalog update accepts apply/writeSnapshot/writePatch style controls for operational workflows.

### Course Data

- GET /coursepool
- GET /coursepool/{id}
- GET /courses
- GET /courses/{code}

Notes:
- Courses endpoint supports filtering, search, pagination, and sorting.

### Degree and Audit

- GET /degree
- GET /degree/{id}
- GET /degree/{id}/credits
- GET /degree/{id}/coursepools
- GET /audit/timeline/{timelineId}?userId=...
- GET /audit/user/{userId}

Notes:
- Audit by timeline requires userId query parameter.
- Audit by user uses the most recently updated timeline.

### Timelines

- POST /timeline
- GET /timeline/{id}
- PUT /timeline/{id}
- DELETE /timeline/{id}
- DELETE /timeline/user/{userId}

Notes:
- Timeline creation requires userId, timelineName, and jobId.

### Users

- GET /users/{userId}
- PUT /users/{userId}
- GET /users/{userId}/data

Notes:
- Includes both profile-level and aggregate user data access.

### Credit Forms

- GET /credit-forms
- POST /credit-forms
- GET /credit-forms/file/{filename}
- GET /credit-forms/{id}
- PUT /credit-forms/{id}
- DELETE /credit-forms/{id}

Notes:
- Create and update operations use multipart/form-data for PDF upload.
- Write operations are marked admin-only.

## Security and Schemas

### Security

- Declared security scheme: bearerAuth (HTTP Bearer JWT)
- Some operations reference cookieAuth in operation-level security requirements.

### Key Schema

User schema:
- _id: string
- email: string (email format)
- name: string
- role: enum(student, admin)

Required fields: _id, email, name

## Response Patterns

### Success Responses

- 200/201 for successful retrieval or mutation


### Error Responses

All endpoints use a **centralized error handler**, ensuring a consistent response format.

```json
{
  "success": false,
  "error": "ErrorName",
  "message": "Human-readable message",
  "status": 400
}
```

#### Status Codes
- 400 → Invalid inputs
- 401 → Unauthorized
- 403 → Forbidden
- 404 → Resource not found
- 409 → Conflict (e.g., duplicate resource)
- 500 → Server-side failure
