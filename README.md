# Token-Based Authentication API

A RESTful API implementing JSON Web Token (JWT) based authentication using Express.js and MongoDB.

## Features

- JWT-based authentication system
- User registration with email
- Secure password hashing
- Protected routes with middleware
- Token verification
- MongoDB integration
- RESTful API endpoints

## Project Structure

```
token_auth/
├── app.js              # Main application file
├── package.json        # Project dependencies
├── models/
│   └── User.js        # User model with email
└── routes/
    └── auth.js        # Authentication routes and middleware
```

## Dependencies

- Express.js (^5.1.0) - Web framework
- Jsonwebtoken (^9.0.2) - JWT implementation
- Bcryptjs (^3.0.2) - Password hashing
- Mongoose (^8.18.2) - MongoDB ODM
- Body-parser (^2.2.0) - Request body parsing

## Setup

1. Install dependencies:
```bash
npm install
```

2. Ensure MongoDB is running:
```bash
mongod
```

3. Start the server:
```bash
node app.js
```

The API will be available at http://localhost:3000

## API Endpoints

### User Registration
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "yourUsername",
  "email": "your@email.com",
  "password": "yourPassword"
}
```
Response:
```json
{
  "message": "User registered successfully!"
}
```
![alt text](images/image.png)
![alt text](images/image-1.png)
### User Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "your@email.com",
  "password": "yourPassword"
}
```
Response:
```json
{
  "token": "your.jwt.token"
}
```
![alt text](images/image-2.png)
### Get User Profile (Protected Route)
```
GET /api/auth/profile
Authorization: Bearer your.jwt.token
```
Response:
```json
{
  "username": "yourUsername",
  "email": "your@email.com"
}
```

![alt text](images/image-3.png)
## Authentication Flow

1. **Registration Process**:
   - User submits username, email, and password
   - Password is hashed using bcrypt
   - User data is stored in MongoDB
   - Success message is returned

2. **Login Process**:
   - User provides email and password
   - Credentials are verified
   - JWT token is generated and returned
   - Token includes user ID and expiration

3. **Protected Routes**:
   - Client includes JWT in Authorization header
   - Token is verified using middleware
   - User data is attached to request
   - Access granted if token is valid

## Security Features

1. **Password Security**:
   - Passwords are hashed using bcrypt (10 rounds)
   - Original passwords are never stored
   - Secure password comparison

2. **Token Security**:
   - JWT with expiration (1 hour)
   - Token verification middleware
   - Bearer token authentication
   - Protected route access control

3. **Data Validation**:
   - Email uniqueness check
   - Required field validation
   - Password hashing pre-save

## Development Setup

Requirements:
- Node.js
- MongoDB
- npm or yarn

Database:
- MongoDB running on localhost:27017
- Database name: tokenAuthApp

## Production Recommendations

1. Environment Variables:
   - JWT secret key
   - MongoDB URI
   - Port number
   - Token expiration time

2. Security Enhancements:
   - Implement refresh tokens
   - Add rate limiting
   - Use HTTPS
   - Add CORS configuration
   - Implement password strength requirements

3. Additional Features:
   - Password reset functionality
   - Email verification
   - Token blacklisting
   - Role-based access control

4. Error Handling:
   - Comprehensive error messages
   - Error logging system
   - Request validation middleware

## Testing API

You can test the API using tools like:
- Postman
- cURL
- Thunder Client
- Insomnia

Example cURL commands:

1. Register:
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"password123"}'
```

2. Login:
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

3. Get Profile:
```bash
curl http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer your.jwt.token"
```

## License

ISC