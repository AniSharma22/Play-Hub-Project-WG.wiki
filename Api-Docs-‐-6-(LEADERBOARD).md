# Leaderboard API Endpoints

## 1. Get Game Leaderboard

**URL**: `/leaderboards/games/{id}`  
**Method**: `GET`  
**Description**: Fetches the leaderboard for a specific game based on the provided game ID.

### Parameters
- `id` (path) - **Required**  
  Type: `string`  
  Description: Unique identifier for the game.
### Request
```
curl --location 'http://localhost:8081/api/leaderboards/games/10802fac-8695-47dd-9875-7a63acdaf35a' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```

### Responses

#### 200 - Success
```json
{
  "code": 200,
  "message": "Success",
  "leaderboard": [
    {
      "user_name": "string",
      "score": 0.0
    }
  ]
}
```

#### 400 - Invalid Game ID
```json
{
  "code": 400,
  "message": "Invalid game id"
}
```

#### 404 - Game Not Found
```json
{
  "code": 404,
  "message": "Game not found"
}
```

#### 500 - Server Error
```json
{
  "code": 500,
  "message": "failed to fetch leaderboard details"
}
```

---

## 2. Record a Game Result

**URL**: `/leaderboards/record-result`  
**Method**: `POST`  
**Description**: Records a game result (win or loss) for the user.

### Request Body
- `game_id` - **Required**  
  Type: `string`  
  Description: Unique identifier for the game.
  
- `booking_id` - **Required**  
  Type: `string`  
  Description: Unique identifier for the booking.
  
- `result` - **Required**  
  Type: `string`  
  Enum: `["win", "loss"]`  
  Description: The result of the game for the user.

```
curl --location 'http://localhost:8081/api/leaderboards/record-result' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN' \
--data '{
  "game_id": "string",
  "booking_id": "string",
  "result":"win"
}'
```

### Responses

#### 200 - Success
```json
{
  "code": 200,
  "message": "Success"
}
```

#### 400 - Validation Error
```json
{
  "code": 400,
  "message": "Invalid request body"
}
```

#### 404 - Game or Booking Not Found
```json
{
  "code": 404,
  "message": "game or booking not found"
}
```

#### 500 - Server Error
```json
{
  "code": 500,
  "message": "failed to record result"
}
```

---

## Leaderboard Schema

### Leaderboard Object
The leaderboard object contains the following properties:

```json
{
  "username": "string",
  "score": "float"

}
```

#### Property Descriptions:
- **username**: The user's chosen username
- **score**: The user's score for a game
