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
        "id": "user_id_1",
        "email": "user1@example.com",
        "phone_no": "1234567890",
        "role": "User"
      },
      {
        "id": "user_id_2",
        "email": "user2@example.com",
        "phone_no": "0987654321",
        "role": "User"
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
`GET /users/{id}`

### Description
Returns the details of a specific user based on the provided user ID.

### Request
- **Method**: GET
- **URL**: `http://localhost:8081/api/users/{id}`
- **Parameters**:
  - **id**: The ID of the user to fetch (Path Parameter)
- **Headers**:
  - Authorization: Bearer `<JWT-TOKEN>`

### Responses
- **200**: Success (Returns user details)
  ```json
  {
    "code": 200,
    "user": {
      "id": "user_id_1",
      "email": "user1@example.com",
      "phone_no": "1234567890",
      "role": "User"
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
  "id": "string",
  "email": "string",
  "phone_no": "string",
  "role": "string"
}
```