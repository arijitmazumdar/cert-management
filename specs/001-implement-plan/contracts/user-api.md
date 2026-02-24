# User API Contract

This document defines the API contract for managing users in the certificate management system.

## Base Path

`/api/v1/users`

## Endpoints

### 1. Create User

-   **HTTP Method**: `POST`
-   **Path**: `/api/v1/users`
-   **Description**: Registers a new user.
-   **Request Body**: `application/json`
    ```json
    {
        "name": "string",
        "email": "string",
        "password": "string",
        "role": "string" // "Normal" or "Admin", optional, defaults to "Normal"
    }
    ```
-   **Response**: `201 Created`, `application/json`
    ```json
    {
        "id": "uuid",
        "name": "string",
        "email": "string",
        "role": "string",
        "created_at": "datetime"
    }
    ```
-   **Error Responses**:
    -   `400 Bad Request`: Invalid input (e.g., email already exists, invalid role).
    -   `401 Unauthorized`: If authentication is required (e.g., for admin to create other admins).

### 2. Get User by ID

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/users/{id}`
-   **Description**: Retrieves details of a specific user.
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the user)
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "id": "uuid",
        "name": "string",
        "email": "string",
        "role": "string",
        "created_at": "datetime",
        "updated_at": "datetime"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to view this user.
    -   `404 Not Found`: User with the given ID does not exist.

### 3. Update User

-   **HTTP Method**: `PUT`
-   **Path**: `/api/v1/users/{id}`
-   **Description**: Updates details of an existing user.
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the user)
-   **Request Body**: `application/json` (Fields are optional; only provided fields will be updated)
    ```json
    {
        "name": "string",
        "email": "string",
        "role": "string" // "Normal" or "Admin"
    }
    ```
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "id": "uuid",
        "name": "string",
        "email": "string",
        "role": "string",
        "created_at": "datetime",
        "updated_at": "datetime"
    }
    ```
-   **Error Responses**:
    -   `400 Bad Request`: Invalid input.
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to update this user.
    -   `404 Not Found`: User with the given ID does not exist.

### 4. Delete User

-   **HTTP Method**: `DELETE`
-   **Path**: `/api/v1/users/{id}`
-   **Description**: Deletes a user.
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the user)
-   **Response**: `204 No Content`
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to delete this user.
    -   `404 Not Found`: User with the given ID does not exist.

### 5. List Users

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/users`
-   **Description**: Retrieves a paginated list of users. (Admin-only)
-   **Query Parameters**:
    -   `limit`: `integer` (Optional, default 10, max 100)
    -   `offset`: `integer` (Optional, default 0)
    -   `role`: `string` (Optional, filter by "Normal" or "Admin")
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "users": [
            {
                "id": "uuid",
                "name": "string",
                "email": "string",
                "role": "string",
                "created_at": "datetime",
                "updated_at": "datetime"
            }
        ],
        "total": "integer",
        "limit": "integer",
        "offset": "integer"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to list users.
