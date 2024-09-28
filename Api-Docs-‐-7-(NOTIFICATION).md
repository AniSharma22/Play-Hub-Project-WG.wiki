# Notifications API Endpoints

### 1. Get User Notifications
#### Summary
Retrieve a list of notifications for the user.

- **URL:** `/notifications`
- **Method:** `GET`

#### Request
```
curl --location 'http://localhost:8081/api/notifications' \
--header 'Authorization: Bearer YOUR_JWT_TOKEN'
```


#### Responses
- **200**: Successful retrieval of notifications.
  - **Content**:
    ```json
    {
      "code": 200,
      "message": "Success",
      "notifications": [
        {
            "notification_id": "string (uuid)",
            "user_id": "string (uuid)",
            "message": "string",
            "is_read": "boolean",
            "created_at": "string (date-time)"
        }
      ]
    }
    ```
  
- **500**: Server Error
  - **Content**:
    ```json
    {
      "code": 500,
      "message": "failed to fetch unread notifications"
    }
    ```

## Notification Schema

```json
{
  "notification_id": "string (uuid)",
  "user_id": "string (uuid)",
  "message": "string",
  "is_read": "boolean",
  "created_at": "string (date-time)"
}
```

### Property Descriptions
- **notification_id**: Unique identifier for the notification (UUID format).
- **user_id**: Unique identifier for the user associated with the notification (UUID format).
- **message**: Notification message content.
- **is_read**: Indicates whether the notification has been read (boolean).
- **created_at**: Timestamp when the notification was created (format: ISO 8601 date-time).
```
