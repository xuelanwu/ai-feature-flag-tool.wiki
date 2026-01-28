# API Overview

This page documents the backend REST API endpoints for the AI Feature Flag Tool.  
These endpoints are intended for use by **frontend pages, internal tools, or other client applications** that need to interact with feature flags.

## Feature Flag Endpoints

### POST /flags
Submit a new feature flag.

**Request Body Example:**
```json
{
  "name": "enable-dark-mode",
  "description": "Add dark mode toggle to user settings",
  "scope": "frontend",
  "rollout_percentage": 10,
  "code_changes": "Added toggle in UserSettings.tsx"
}
```
**Response Example:**
```json
{
  "id": "abc123",
  "status": "pending",
  "created_by": "alice@engineer.com"
}
```

### GET /flags
List all flags, optionally filtered by status.
**Query Parameters (optional):**
- status: pending, approved, active, inactive, rejected


**Response Example:**
```json
[
  {
    "id": "abc123",
    "name": "enable-dark-mode",
    "status": "active",
    "rollout_percentage": 10
  }
]
```

### POST /flags/{id}/toggle
Activate or deactivate a flag.
**Path Parameter:**
- id: flag ID

**Request Body Example:**
```json
{
  "action": "activate"
}
```
**Response Example:**
```json
{
  "id": "abc123",
  "status": "active"
}

```

### GET /flags
List all flags, optionally filtered by status.
**Query Parameters (optional):**
- status: pending, approved, active, inactive, rejected


**Response Example:**
```json
[
  {
    "id": "abc123",
    "name": "enable-dark-mode",
    "status": "active",
    "rollout_percentage": 10
  }
]
```

## Approval Endpoints

### GET /approvals
List pending approvals.

**Response Example:**
```json
[
  {
    "id": "approval456",
    "flag_id": "abc123",
    "reviewers": ["bob@engineer.com"]
  }
]
```

### POST /approvals/{id}
Approve or reject a submission.

**Request Body Example:**
```json
{
  "action": "approve"
}
```
**Response Example:**
```json
{
  "id": "approval456",
  "status": "approved"
}

```


## Notes

- These APIs are intended for programmatic use; frontend UI components consume these endpoints through flagsApi.

- Rollout percentage is stored and used for runtime evaluation but does not affect the approval workflow.

- Authentication/authorization is minimal in this demo; in a production system, endpoints would be protected via RBAC or API tokens.
