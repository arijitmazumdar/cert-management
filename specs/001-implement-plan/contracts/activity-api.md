# Activity API Contract

This document defines the API contract for viewing user activities in the certificate management system.

## Base Path

`/api/v1/activities`

## Endpoints

### 1. List Activities

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/activities`
-   **Description**: Retrieves a paginated list of user activities.
    -   Normal users can only see their own activities.
    -   Admin users can see all activities.
-   **Query Parameters**:
    -   `limit`: `integer` (Optional, default 10, max 100)
    -   `offset`: `integer` (Optional, default 0)
    -   `user_id`: `uuid` (Optional, Admin only: filter activities by a specific user)
    -   `action`: `string` (Optional, filter by activity type, e.g., "downloaded certificate")
    -   `start_date`: `datetime` (Optional, filter activities from this date onwards)
    -   `end_date`: `datetime` (Optional, filter activities up to this date)
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "activities": [
            {
                "id": "uuid",
                "user_id": "uuid",
                "action": "string",
                "timestamp": "datetime",
                "details": {} // JSON object with additional activity context
            }
        ],
        "total": "integer",
        "limit": "integer",
        "offset": "integer"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to view all activities (if not admin) or filter by `user_id`.
