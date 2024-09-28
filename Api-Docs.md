# Authentication API Endpoints

## 1. User Signup

### Endpoint
`POST /api/auth/signup`

### Description
Allows users to sign up by providing their email, password, and phone number.

### Request
- **Method**: POST
- **URL**: `http://localhost:8081/api/auth/signup`
- **Headers**: None
- **Body** (JSON):

```json
{
  "email": "user@example.com",
  "password": "password123",
  "phone_no": "1234567890"
}
```

### Response

#### 200: Success
```json
{
  "code": 200,
  "role": "User",
  "token": "JWT-TOKEN-HERE"
}
```

#### 400: Bad Request
```json
{
  "code": 400,
  "message": "Invalid request body"
}
```

#### 409: Conflict (Email or phone number already exists)
```json
{
  "code": 409,
  "message": "Email or phone number already exists"
}
```

#### 500: Server Error
```json
{
  "code": 500,
  "message": "Signup failed"
}
```

## 2. User Login

### Endpoint
`POST /api/auth/login`

### Description
Allows users to log in by providing their email and password.

### Request
- **Method**: POST
- **URL**: `http://localhost:8081/api/auth/login`
- **Headers**: `Content-Type: application/json`
- **Body** (JSON):

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

### Response

#### 200: Success
```json
{
  "code": 200,
  "role": "User",
  "token": "JWT-TOKEN-HERE"
}
```

#### 400: Bad Request
```json
{
  "code": 400,
  "message": "Invalid email or password"
}
```

#### 404: Not Found (User not found)
```json
{
  "code": 404,
  "message": "User not found"
}
```

#### 500: Server Error
```json
{
  "code": 500,
  "message": "Login failed"
}
```

## 3. User Logout

### Endpoint
`POST /api/auth/logout`

### Description
Logs out the authenticated user.

### Request
- **Method**: POST
- **URL**: `http://localhost:8081/api/auth/logout`
- **Headers**: None
- **Body**: None

### Response

#### 200: Success
```json
{
  "code": 200,
  "message": "Logout successful"
}
```

#### 401: Unauthorized (If the user is not logged in or token is missing)
```json
{
  "code": 401,
  "message": "Unauthorized"
}
```

## Authentication Notes
- **Signup**: Make sure to validate the request body to ensure all fields (email, password, phone_no) are provided.
- **Login**: On successful login, you will receive a JWT token. This token is required for accessing protected resources.
- **Logout**: This endpoint invalidates the user session, though JWT tokens typically remain valid until expiration.