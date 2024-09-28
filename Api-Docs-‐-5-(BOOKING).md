# Booking API Endpoints

### 1. **Make a Booking**
Creates a new booking for a game slot.

- **URL**: `/bookings`
- **Method**: `POST`
- **Description**: Creates a new booking for a specified game slot.
- **Tags**: `Booking`

#### Request Body

| Name    | Type   | Required | Description                           |
|---------|--------|----------|---------------------------------------|
| slot_id | string | Yes      | The unique ID of the game slot to book|
| game_id | string | Yes      | The unique ID of the game to book     |


```
curl --location 'http://localhost:8081/api/bookings' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN' \
--data '{
    "slot_id": "cc43528e-4613-4124-8947-df71e989cbcc",
    "game_id":"10802fac-8695-47dd-9875-7a63acdaf35a"
}'
```

#### Responses

| Code | Description                   | Content-Type       |
|------|-------------------------------|--------------------|
| 200  | Booking Created                | application/json   |
| 400  | Bad Request - Validation Error | application/json   |
| 500  | Server Error                   | application/json   |

##### Response Example (200 - Booking Created)
```json
{
  "code": 200,
  "message": "Booking created successfully"
}
```

##### Response Example (400 - Validation Error)
```json
{
  "code": 400,
  "message": "Invalid request body"
}
```

##### Response Example (500 - Server Error)
```json
{
  "code": 500,
  "message": "failed to create booking"
}
```

---

### 2. **Get User's Bookings**
Fetches the list of bookings for a user, either upcoming or pending results.

- **URL**: `/bookings`
- **Method**: `GET`
- **Description**: Retrieves the user's bookings based on the specified type (upcoming or pending results).
- **Tags**: `Booking`

#### Query Parameters

| Name | In    | Type   | Required | Description                                           |
|------|-------|--------|----------|-------------------------------------------------------|
| type | query | string | Yes      | Type of bookings to retrieve (`upcoming` or `pending-results`) |

#### Request
```
curl --location 'http://localhost:8081/api/bookings?type=upcoming' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```

#### Responses

| Code | Description                    | Content-Type       |
|------|--------------------------------|--------------------|
| 200  | List of Bookings               | application/json   |
| 400  | Bad Request                    | application/json   |
| 500  | Server Error                   | application/json   |

##### Response Example (200 - Success)
```json
{
  "code": 200,
  "message": "Success",
  "bookings": [
    {
      "booking_id": "uuid",
      "game_id": "uuid",
      "game": "Table Tennis",
      "date": "2024-09-28",
      "start_time": "2024-09-28T09:00:00",
      "end_time": "2024-09-28T09:20:00",
      "booked_users": ["user1", "user2"]
    }
  ]
}
```

##### Response Example (400 - Invalid Query Param)
```json
{
  "code": 400,
  "message": "invalid query param (type should be upcoming or pending-results)"
}
```

##### Response Example (500 - Server Error)
```json
{
  "code": 500,
  "message": "failed to fetch bookings"
}
```

---

## Booking Schema

The `Bookings` object represents a booking for a game slot. It includes details such as the booking's unique identifier, the game associated with the booking, and the users who booked the slot.

### Properties

| Property      | Type   | Format    | Description                                       |
|---------------|--------|-----------|---------------------------------------------------|
| `booking_id`  | string | uuid      | Unique identifier for the booking                 |
| `game_id`     | string | uuid      | Unique identifier for the game associated with the booking |
| `game`        | string |           | Name of the game                                  |
| `date`        | string | date      | Date of the game slot                             |
| `start_time`  | string | date-time | Start time of the game slot                       |
| `end_time`    | string | date-time | End time of the game slot                         |
| `booked_users`| array  |           | List of users who have booked the slot            |


