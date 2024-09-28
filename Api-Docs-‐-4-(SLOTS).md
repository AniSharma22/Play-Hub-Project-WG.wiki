# Slot API Endpoints

### 1. **Get Today's Slots for a Game**
Fetches the slots available for the current day for a specific game.

- **URL**: `/slots/games/{id}`
- **Method**: `GET`
- **Description**: Returns the slots available today for the specified game.
- **Tags**: `Slot`

#### Parameters
| Name | In   | Type   | Required | Description       |
|------|------|--------|----------|-------------------|
| id   | path | string | Yes      | The ID of the game |

#### Request
```
curl --location 'http://localhost:8081/api/slots/games/10802fac-8695-47dd-9875-7a63acdaf35a' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E'
```

#### Responses

**200 - Success**
```json
{
  "code": 200,
  "message": "Success",
  "slots": [
    {
      "slot_id": "uuid",
      "game_id": "uuid",
      "slot_date": "2024-09-28",
      "start_time": "2024-09-28T09:00:00",
      "end_time": "2024-09-28T09:20:00",
      "is_booked": false,
      "created_at": "2024-09-01T12:00:00"
    }
  ]
}
```

**400 - Invalid game ID**
```json
{
  "code": 400,
  "message": "Invalid game id"
}
```

**404 - Slots not found**
```json
{
  "code": 404,
  "message": "game not found"
}
```

**500 - Internal Server Error**
```json
{
  "code": 500,
  "message": "failed to fetch slots for the game"
}
```

### 2. **Get Slot by ID**
Fetches the details of a specific slot based on its ID.

- **URL**: `/slots/{id}`
- **Method**: `GET`
- **Description**: Returns the details of a slot.
- **Tags**: `Slot`

#### Parameters
| Name | In   | Type   | Required | Description       |
|------|------|--------|----------|-------------------|
| id   | path | string | Yes      | The ID of the slot |

#### Request
```
curl --location 'http://localhost:8081/api/slots/cc43528e-4613-4124-8947-df71e989cbcc' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNTAwOTAsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImQwYTIwMjkxLWI2M2ItNGRiNC05OTRkLWUwMzNjZGVhZjMwOSJ9.vrhivFWPyG6KRj8GBCYhYJbZoo1eAt2g_05krDZYf5E'
```

#### Responses

**200 - Success**
```json
{
  "code": 200,
  "message": "Success",
  "slot": {
    "slot_id": "uuid",
    "game_id": "uuid",
    "slot_date": "2024-09-28",
    "start_time": "2024-09-28T09:00:00",
    "end_time": "2024-09-28T09:20:00",
    "is_booked": true,
    "created_at": "2024-09-01T12:00:00"
  }
}
```

**400 - Invalid Slot ID**
```json
{
  "code": 400,
  "message": "Invalid slot id"
}
```

**404 - Slot Not Found**
```json
{
  "code": 404,
  "message": "Slot not found"
}
```

**500 - Internal Server Error**
```json
{
  "code": 500,
  "message": "failed to fetch slot details"
}
```

## Slot Schema
The `Slot` object represents a time slot for a game. It contains details such as the slot's unique identifier, associated game, time, and booking status.

### Properties
| Property    | Type    | Format    | Description                                        |
|-------------|---------|-----------|---------------------------------------------------|
| slot_id     | string  | uuid      | Unique identifier for the slot                     |
| game_id     | string  | uuid      | Unique identifier for the game associated with the slot |
| slot_date   | string  | date      | Date of the slot                                   |
| start_time  | string  | date-time | Start time of the slot                             |
| end_time    | string  | date-time | End time of the slot                               |
| is_booked   | boolean |           | Indicates whether the slot is booked or not        |
| created_at  | string  | date-time | Timestamp when the slot was created                |

This API allows you to manage and retrieve information about game slots for booking and viewing availability.