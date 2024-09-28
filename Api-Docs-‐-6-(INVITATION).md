# Invitation API Endpoints

## 1. Create an Invitation

**Endpoint**: `/invitation`  
**Method**: `POST`  
**Description**: Creates an invitation for a user to join a game slot.

### Request Body
- `invited_user_id` - **Required**  
  Type: `string`  
  Description: Unique identifier of the invited user.

- `slot_id` - **Required**  
  Type: `string`  
  Description: Unique identifier for the slot associated with the invitation.

- `game_id` - **Required**  
  Type: `string`  
  Description: Unique identifier for the game associated with the invitation.

```
curl --location 'http://localhost:8081/api/invitations' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN' \
--data '{
  "invited_user_id": "a8615c8b-27f9-4553-8262-5620bd7d16d0",
  "slot_id": "cc43528e-4613-4124-8947-df71e989cbcc",
  "game_id": "10802fac-8695-47dd-9875-7a63acdaf35a"
}'
```

### Responses

#### 200 - Invitation Created
```json
{
  "code": 200,
  "message": "Success",
  "invitation_id": "3dac1ed1-aa29-4f75-b758-fa1a1732619a"
}
```

#### 400 - Bad Request
```json
{
  "code": 400,
  "message": "Invalid request body"
}
```

#### 404 - Not Found
```json
{
  "code": 404,
  "message": "Invited user, slot or game not found"
}
```

#### 500 - Internal Server Error
```json
{
  "code": 500,
  "message": "failed to create invitation"
}
```

---

## 2. Act to Invitation Request

**Endpoint**: `/invitations/{id}`  
**Method**: `PATCH`  
**Description**: Accepts or rejects an invitation based on the provided action.

### Parameters
- `id` (path) - **Required**  
  Type: `string`  
  Description: ID of the invitation to update.

- `action` (query) - **Required**  
  Type: `string`  
  Enum: `["accept", "reject"]`  
  Description: Status to update the invitation with (accept or reject).
### Request
```
curl --location --request PATCH 'http://localhost:8081/api/invitations/bde16bee-760c-4f2d-937c-4e78d4ea7a05?action=reject' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```

### Responses

#### 200 - Invitation Updated Successfully
```json
{
  "code": 200,
  "message": "Success"
}
```

#### 400 - Invalid ID or Status Value
```json
{
  "code": 400,
  "message": "Invalid id or status Value"
}
```

#### 404 - Invitation Not Found
```json
{
  "code": 404,
  "message": "Invitation Not Found"
}
```

#### 500 - Server Error
```json
{
  "code": 500,
  "message": "failed to act to invitation request"
}
```

---

## 3. Get User Pending Invitations

**Endpoint**: `/invitations`  
**Method**: `GET`  
**Description**: Retrieves a list of pending invitations for the user.
### Request
```
curl --location 'http://localhost:8081/api/invitations' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```

### Responses

#### 200 - Success
```json
{
  "code": 200,
  "users": [
    {
      "invitation_id": "string",
      "slot_id": "string",
      "game_id": "string",
      "game": "string",
      "date": "YYYY-MM-DD",
      "start_time": "YYYY-MM-DDTHH:MM:SSZ",
      "end_time": "YYYY-MM-DDTHH:MM:SSZ",
      "booked_users": ["string"],
      "invited_by": "string"
    }
  ]
}
```

#### 500 - Server Error
```json
{
  "code": 500,
  "message": "failed to fetch pending invitations"
}
```

---


## Invitation Schema

### Invitation Object
The invitation object contains the following properties:

```json
{
  "invitation_id": "string (uuid)",
  "slot_id": "string (uuid)",
  "game_id": "string (uuid)",
  "game": "string",
  "date": "string (date)",
  "start_time": "string (date-time)",
  "end_time": "string (date-time)",
  "booked_users": "array",
  "invited_by": "string (uuid)"
}
```

#### Property Descriptions:
- **invitation_id**: Unique identifier for the invitation (UUID format).
- **slot_id**: Unique identifier for the slot associated with the invitation (UUID format).
- **game_id**: Unique identifier for the game associated with the invitation (UUID format).
- **game**: Name of the game for which the invitation is sent.
- **date**: Date of the game slot (format: YYYY-MM-DD).
- **start_time**: Start time of the game slot (format: ISO 8601 date-time).
- **end_time**: End time of the game slot (format: ISO 8601 date-time).
- **booked_users**: List of users who have booked the slot (array of strings).
- **invited_by**: Unique identifier for the user who sent the invitation (UUID format).

