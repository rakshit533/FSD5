# Secure RESTful API

A production-ready RESTful API built with Node.js and Express, featuring authentication, validation, security middleware, and comprehensive error handling.

## Features

- 🔐 **JWT Authentication** - Secure token-based authentication
- 🛡️ **Security Middleware** - Helmet, CORS, rate limiting
- ✅ **Input Validation** - Express-validator for request validation
- 🔒 **Role-Based Access Control** - User and admin roles
- 📝 **Error Handling** - Centralized error handling middleware
- 📊 **Logging** - Morgan for HTTP request logging
- 🗜️ **Compression** - Response compression for better performance
- 📚 **RESTful Design** - Clean, intuitive API endpoints

## Project Structure

```
├── src/
│   ├── controllers/        # Route controllers
│   │   ├── authController.js
│   │   ├── resourceController.js
│   │   └── userController.js
│   ├── middleware/        # Custom middleware
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   └── validation.js
│   ├── models/            # Data models
│   │   ├── Resource.js
│   │   └── User.js
│   ├── routes/            # API routes
│   │   ├── auth.js
│   │   ├── resources.js
│   │   ├── users.js
│   │   └── index.js
│   ├── utils/             # Utility functions
│   │   └── generateToken.js
│   └── server.js          # Main server file
├── .env.example           # Environment variables template
├── .gitignore
├── package.json
└── README.md
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd fsd3cursor
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file:
```bash
cp .env.example .env
```

4. Update `.env` with your configuration:
```env
NODE_ENV=development
PORT=3000
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRE=30d
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

5. Start the server:
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

## API Endpoints

### Authentication

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

Response includes JWT token:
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

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer <token>
```

#### Update User Details
```
PUT /api/auth/updatedetails
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

#### Update Password
```
PUT /api/auth/updatepassword
Authorization: Bearer <token>
Content-Type: application/json

{
  "currentPassword": "OldPass123",
  "newPassword": "NewPass456"
}
```

### Resources

All resource endpoints require authentication.

#### Get All Resources
```
GET /api/resources
Authorization: Bearer <token>

# Optional query parameters:
GET /api/resources?userId=1&search=keyword
```

#### Get Single Resource
```
GET /api/resources/:id
Authorization: Bearer <token>
```

#### Create Resource
```
POST /api/resources
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "My Resource",
  "description": "Resource description",
  "metadata": {
    "category": "example"
  }
}
```

#### Update Resource
```
PUT /api/resources/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Updated Title",
  "description": "Updated description"
}
```

#### Delete Resource
```
DELETE /api/resources/:id
Authorization: Bearer <token>
```

### Users (Admin Only)

#### Get All Users
```
GET /api/users
Authorization: Bearer <token>
```

#### Get Single User
```
GET /api/users/:id
Authorization: Bearer <token>
```

#### Delete User
```
DELETE /api/users/:id
Authorization: Bearer <token>
```

### Health Check

```
GET /health
```

## Security Features

1. **Helmet** - Sets various HTTP headers for security
2. **CORS** - Configurable Cross-Origin Resource Sharing
3. **Rate Limiting** - 100 requests per 15 minutes per IP
4. **JWT Authentication** - Secure token-based auth
5. **Password Hashing** - bcrypt with salt rounds
6. **Input Validation** - Prevents malicious input
7. **Error Handling** - Prevents information leakage

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment (development/production) | - |
| `PORT` | Server port | 3000 |
| `JWT_SECRET` | Secret key for JWT signing | - |
| `JWT_EXPIRE` | JWT expiration time | 30d |
| `ALLOWED_ORIGINS` | Comma-separated list of allowed origins | * |

## Error Responses

The API returns standardized error responses:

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

Common HTTP status codes:
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (authentication required)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `500` - Internal Server Error

## Password Requirements

- Minimum 6 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number

## Production Deployment

1. **Set Environment Variables**:
   - Use strong, random `JWT_SECRET`
   - Set `NODE_ENV=production`
   - Configure `ALLOWED_ORIGINS` appropriately

2. **Database Integration**:
   - Replace in-memory models with database (MongoDB, PostgreSQL, etc.)
   - Update models to use database ORM/ODM

3. **HTTPS**:
   - Always use HTTPS in production
   - Configure SSL/TLS certificates

4. **Monitoring**:
   - Set up error tracking (Sentry, etc.)
   - Configure logging service
   - Monitor API performance

5. **Additional Security**:
   - Implement API key management if needed
   - Add request size limits
   - Configure additional rate limiting rules
   - Set up firewall rules

## Testing

Example requests using cURL:

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"SecurePass123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"SecurePass123"}'

# Get Resources (replace TOKEN with actual token)
curl -X GET http://localhost:3000/api/resources \
  -H "Authorization: Bearer TOKEN"
```

## License

MIT

