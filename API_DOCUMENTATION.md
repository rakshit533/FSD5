# API Documentation

Complete API reference documentation for the RESTful API.

## Base URL

```
http://localhost:3000/api
```

## Authentication

Most endpoints require authentication using JWT tokens. Include the token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

## Endpoints Overview

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register` | Register new user | No |
| POST | `/auth/login` | Login user | No |
| GET | `/auth/me` | Get current user | Yes |
| PUT | `/auth/updatedetails` | Update user details | Yes |
| PUT | `/auth/updatepassword` | Update password | Yes |

### Resource Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/resources` | Get all resources | Yes |
| GET | `/resources/:id` | Get single resource | Yes |
| POST | `/resources` | Create resource | Yes |
| PUT | `/resources/:id` | Update resource | Yes |
| DELETE | `/resources/:id` | Delete resource | Yes |

### User Endpoints (Admin Only)

| Method | Endpoint | Description | Auth Required | Role Required |
|--------|----------|-------------|---------------|---------------|
| GET | `/users` | Get all users | Yes | Admin |
| GET | `/users/:id` | Get single user | Yes | Admin |
| DELETE | `/users/:id` | Delete user | Yes | Admin |

## Detailed Endpoint Documentation

### POST /api/auth/register

Register a new user account.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Validation Rules:**
- `name`: Required, 2-50 characters
- `email`: Required, valid email format
- `password`: Required, min 6 characters, must contain uppercase, lowercase, and number

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "createdAt": "2024-01-01T00:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Responses:**
- `400`: Validation error or user already exists
- `500`: Server error

---

### POST /api/auth/login

Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Error Responses:**
- `400`: Missing email or password
- `401`: Invalid credentials
- `500`: Server error

---

### GET /api/auth/me

Get current authenticated user information.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  }
}
```

**Error Responses:**
- `401`: Not authenticated
- `500`: Server error

---

### PUT /api/auth/updatedetails

Update user name and/or email.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

**Validation Rules:**
- `name`: Optional, 2-50 characters if provided
- `email`: Optional, valid email format if provided

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "name": "Jane Doe",
      "email": "jane@example.com",
      "role": "user"
    }
  }
}
```

---

### PUT /api/auth/updatepassword

Update user password.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "currentPassword": "OldPass123",
  "newPassword": "NewPass456"
}
```

**Validation Rules:**
- `currentPassword`: Required
- `newPassword`: Required, min 6 characters, must contain uppercase, lowercase, and number

**Response (200):**
```json
{
  "success": true,
  "message": "Password updated successfully"
}
```

**Error Responses:**
- `400`: Missing or invalid passwords
- `401`: Current password incorrect
- `500`: Server error

---

### GET /api/resources

Get all resources. Users can only see their own resources unless they are admins.

**Headers:**
```
Authorization: Bearer <token>
```

**Query Parameters:**
- `userId` (optional): Filter by user ID (integer)
- `search` (optional): Search in title and description (string)

**Response (200):**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": 1,
      "title": "My Resource",
      "description": "Resource description",
      "userId": 1,
      "metadata": {},
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

---

### GET /api/resources/:id

Get a single resource by ID.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: Resource ID (integer)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "My Resource",
    "description": "Resource description",
    "userId": 1,
    "metadata": {},
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Error Responses:**
- `401`: Not authenticated
- `403`: Not authorized (resource belongs to another user)
- `404`: Resource not found

---

### POST /api/resources

Create a new resource.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "title": "My Resource",
  "description": "Resource description",
  "metadata": {
    "category": "example"
  }
}
```

**Validation Rules:**
- `title`: Required, 1-200 characters
- `description`: Optional, max 1000 characters
- `metadata`: Optional object

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "My Resource",
    "description": "Resource description",
    "userId": 1,
    "metadata": {
      "category": "example"
    },
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

---

### PUT /api/resources/:id

Update an existing resource. Only the owner or admin can update.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: Resource ID (integer)

**Request Body:**
```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "metadata": {
    "category": "updated"
  }
}
```

All fields are optional. Only provided fields will be updated.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "Updated Title",
    "description": "Updated description",
    "userId": 1,
    "metadata": {
      "category": "updated"
    },
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T01:00:00.000Z"
  }
}
```

---

### DELETE /api/resources/:id

Delete a resource. Only the owner or admin can delete.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: Resource ID (integer)

**Response (200):**
```json
{
  "success": true,
  "data": {}
}
```

---

### GET /api/users

Get all users. Admin only.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

---

### GET /api/users/:id

Get a single user by ID. Admin only.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user",
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
}
```

---

### DELETE /api/users/:id

Delete a user. Admin only.

**Headers:**
```
Authorization: Bearer <token>
```

**URL Parameters:**
- `id`: User ID (integer)

**Response (200):**
```json
{
  "success": true,
  "data": {}
}
```

---

## Rate Limiting

API requests are rate-limited to 100 requests per 15 minutes per IP address. When the limit is exceeded, a 429 status code is returned with the message:

```json
{
  "success": false,
  "error": "Too many requests from this IP, please try again later."
}
```

## Error Response Format

All error responses follow this format:

```json
{
  "success": false,
  "error": "Error message",
  "errors": [
    {
      "field": "email",
      "message": "Email is required"
    }
  ]
}
```

The `errors` array is only present for validation errors.

## Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized (authentication required) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not Found |
| 429 | Too Many Requests (rate limit exceeded) |
| 500 | Internal Server Error |

