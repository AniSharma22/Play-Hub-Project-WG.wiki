# User API Endpoints

## 1. **Get All Users**

### Endpoint
`GET /users`

### Description
Returns a list of all users. This endpoint is restricted to admins only.

### Request
- **Method**: GET
- **URL**: `http://localhost:8081/api/users`
- **Headers**:
  - Authorization: Bearer `<JWT-TOKEN>`
- **Body**: None

```
curl --location 'http://localhost:8081/api/users' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```

### Responses
- **200**: Success (Returns a list of users)
  ```json
  {
    "code": 200,
    "users": [
      {
        "user_id": "123e4567-e89b-12d3-a456-426614174000",
        "username": "johndoe",
        "email": "john.doe@example.com",
        "mobile_number": "1234567890",
        "gender": "male",
        "role": "User",
        "created_at": "2023-09-28T10:00:00Z",
        "updated_at": "2023-09-28T10:00:00Z"
      }
    ]
  }
  ```
- **403**: Forbidden (Admin Only)
  ```json
  {
    "code": 403,
    "message": "Unauthorized (requires admin access)"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 500,
    "message": "Error fetching users"
  }
  ```

## 2. **Get A Specific User**

### Endpoint
`GET /users/{user_id}`

### Description
Returns the details of a specific user based on the provided user ID.

### Request
- **Method**: GET
- **URL**: `http://localhost:8081/api/users/{user_id}`
- **Parameters**:
  - **user_id**: The ID of the user to fetch (Path Parameter)
- **Headers**:
  - Authorization: Bearer `<JWT-TOKEN>`
- **Body**: None

### Responses
- **200**: Success (Returns user details)
  ```json
  {
    "code": 200,
    "user": {
      "user_id": "123e4567-e89b-12d3-a456-426614174000",
      "username": "johndoe",
      "email": "john.doe@example.com",
      "mobile_number": "1234567890",
      "gender": "male",
      "role": "User",
      "created_at": "2023-09-28T10:00:00Z",
      "updated_at": "2023-09-28T10:00:00Z"
    }
  }
  ```
- **400**: Invalid User ID
  ```json
  {
    "code": 400,
    "message": "Invalid user id"
  }
  ```
- **404**: User Not Found
  ```json
  {
    "code": 404,
    "message": "No user found"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 500,
    "message": "Error fetching user"
  }
  ```

## User Schema

### User Object
The user object contains the following properties:

```json
{
  "user_id": "string (uuid)",
  "username": "string",
  "email": "string (email)",
  "mobile_number": "string ",
  "gender": "string",
  "role": "string",
  "created_at": "string (date-time)",
  "updated_at": "string (date-time)"
}
```

#### Property Descriptions:
- **user_id**: Unique identifier for the user (UUID format)
- **username**: The user's chosen username
- **email**: The user's email address
- **mobile_number**: The user's mobile number
- **gender**: The user's gender
- **role**: The user's role in the system
- **created_at**: Timestamp of when the user account was created
- **updated_at**: Timestamp of the last update to the user account