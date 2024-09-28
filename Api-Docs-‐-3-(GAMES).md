# Game API Endpoints

## 1. **Get All Games**

### Endpoint
`GET /games`

### Description
Returns a list of all available games. If a game ID is provided in the query parameters, it returns details of that specific game.

### Request
- **Method**: GET
- **URL**: `http://localhost:8081/api/games`
- **Query Parameters**:
  - **id** (optional): Game ID to fetch a particular game.
    - Example: `10802fac-8695-47dd-9875-7a63acdaf35a`
- **Body**: None
```
curl --location 'http://localhost:8081/api/games' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E'
```

### Responses
- **200**: Success (Returns a list of games)
  ```json
  {
    "code": 200,
    "games": [
      {
        "game_id": "10802fac-8695-47dd-9875-7a63acdaf35a",
        "game_name": "Table Tennis",
        "min_players": 2,
        "max_players": 4,
        "instances": 1,
        "is_active": true,
        "created_at": "2023-09-25T10:00:00Z",
        "updated_at": "2023-09-25T10:00:00Z"
      }
    ]
  }
  ```
- **400**: Invalid Game ID
  ```json
  {
    "code": 400,
    "message": "Invalid game id"
  }
  ```
- **404**: Game Not Found
  ```json
  {
    "code": 404,
    "message": "Game not found"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 500,
    "message": "Error fetching games"
  }
  ```

## 2. **Create a Game (Admin Only)**

### Endpoint
`POST /games`

### Description
Creates a new game. This action is restricted to admins only.

### Request
- **Method**: POST
- **URL**: `http://localhost:8081/api/games`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Request Body**:
  ```json
  {
    "name": "Table Tennis",
    "max_players": 4,
    "min_players": 2,
    "instances": 1
  }
  ```

```
curl --location 'http://localhost:8081/api/games' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E' \
--data '{
  "name":"Air-Hockey",
  "max_players": 2,
  "min_players": 2,
  "instances": 1
}'
```

### Responses
- **200**: Game Created
  ```json
  {
    "code": 200,
    "game": {
      "game_id": "10802fac-8695-47dd-9875-7a63acdaf35a",
      "game_name": "Table Tennis",
      "min_players": 2,
      "max_players": 4,
      "instances": 1,
      "is_active": true,
      "created_at": "2023-09-25T10:00:00Z",
      "updated_at": "2023-09-25T10:00:00Z"
    },
    "message": "success"
  }
  ```
- **400**: Bad Request (Validation error)
  ```json
  {
    "code": 400,
    "message": "Invalid request body"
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
    "message": "Game creation failed"
  }
  ```

## 3. **Update Game (Admin Only)**

### Endpoint
`PUT /games/{id}`

### Description
Updates details of an existing game. Admin access is required.

### Request
- **Method**: PUT
- **URL**: `http://localhost:8081/api/games/{id}`
- **Path Parameters**:
  - `id`: The ID of the game to update.
    - Example: `10802fac-8695-47dd-9875-7a63acdaf35a`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request PUT 'http://localhost:8081/api/games/10802fac-8695-47dd-9875-7a63acdaf35a' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E'
```

### Responses
- **200**: Game Updated
  ```json
  {
    "code": 200,
    "message": "success"
  }
  ```
- **400**: Invalid Game ID
  ```json
  {
    "code": 400,
    "message": "Invalid game id"
  }
  ```
- **403**: Forbidden (Admin Only)
  ```json
  {
    "code": 403,
    "message": "Unauthorized (requires admin access)"
  }
  ```
- **404**: Game Not Found
  ```json
  {
    "code": 404,
    "message": "Game not found"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 500,
    "message": "Game updation failed"
  }
  ```

## 4. **Delete a Game (Admin Only)**

### Endpoint
`DELETE /games/{id}`

### Description
Deletes a game based on the provided ID. Admin access is required.

### Request
- **Method**: DELETE
- **URL**: `http://localhost:8081/api/games/{id}`
- **Path Parameters**:
  - `id`: The ID of the game to delete.
    - Example: `10802fac-8695-47dd-9875-7a63acdaf35a`
- **Headers**:
  - `Authorization: Bearer <JWT-TOKEN>`
- **Body**: None
```
curl --location --request DELETE 'http://localhost:8081/api/games/10802fac-8695-47dd-9875-7a63acdaf35a' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E' \
--data ''
```

### Responses
- **200**: Game Deleted
  ```json
  {
    "code": 200,
    "message": "success"
  }
  ```
- **400**: Invalid Game ID
  ```json
  {
    "code": 400,
    "message": "Invalid game id"
  }
  ```
- **403**: Forbidden (Admin Only)
  ```json
  {
    "code": 403,
    "message": "Unauthorized (requires admin access)"
  }
  ```
- **404**: Game Not Found
  ```json
  {
    "code": 404,
    "message": "Game not found"
  }
  ```
- **500**: Internal Server Error
  ```json
  {
    "code": 500,
    "message": "Game deletion failed"
  }
  ```

## Game Schema

### Game Object
The game object contains the following properties:

```json
{
  "game_id": "string",
  "game_name": "string",
  "min_players": "integer",
  "max_players": "integer",
  "instances": "integer",
  "is_active": "boolean",
  "created_at": "string",
  "updated_at": "string"
}
```

- `game_id`: Unique identifier for the game.
- `game_name`: The name of the game.
- `min_players`: Minimum number of players required to play the game.
- `max_players`: Maximum number of players allowed in the game.
- `instances`: Number of instances available for this game.
- `is_active`: Boolean indicating if the game is currently active.
- `created_at`: Timestamp of when the game was created.
- `updated_at`: Timestamp of when the game was last updated.