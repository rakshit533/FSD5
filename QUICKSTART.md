# Quick Start Guide

Get up and running with the RESTful API in minutes.

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

## Installation Steps

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

Create a `.env` file in the root directory:

```env
NODE_ENV=development
PORT=3000
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production-min-32-chars
JWT_EXPIRE=30d
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

**Important:** Change `JWT_SECRET` to a strong, random string in production!

### 3. Start the Server

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

The server will start on `http://localhost:3000` (or your configured PORT).

### 4. Test the API

#### Register a User

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

#### Login

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

Save the `token` from the response.

#### Get Current User

Replace `YOUR_TOKEN` with the token from login:

```bash
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

#### Create a Resource

```bash
curl -X POST http://localhost:3000/api/resources \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Resource",
    "description": "This is a test resource",
    "metadata": {
      "category": "test"
    }
  }'
```

#### Get All Resources

```bash
curl -X GET http://localhost:3000/api/resources \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Health Check

Test if the server is running:

```bash
curl http://localhost:3000/health
```

Expected response:
```json
{
  "status": "OK",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "uptime": 123.456
}
```

## Next Steps

1. Read the full [README.md](README.md) for detailed information
2. Check [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for complete endpoint reference
3. Replace in-memory models with a database for production use
4. Configure additional security settings for your environment

## Common Issues

### Port Already in Use

If port 3000 is already in use, change the `PORT` in your `.env` file.

### Missing Environment Variables

Make sure your `.env` file exists and contains all required variables. The server will crash if `JWT_SECRET` is missing.

### CORS Errors

Update `ALLOWED_ORIGINS` in your `.env` file to include your frontend URL.

