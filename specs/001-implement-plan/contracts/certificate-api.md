# Certificate API Contract

This document defines the API contract for managing certificates in the certificate management system.

## Base Path

`/api/v1/certificates`

## Endpoints

### 1. Download Certificate

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/certificates/{id}/download`
-   **Description**: Allows a user to download a specific certificate. (Requires user authentication and authorization to download this certificate).
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the certificate)
-   **Response**: `200 OK`, `application/octet-stream` (or `application/x-x509-ca-cert` for specific cert types)
    -   The response body will contain the certificate file.
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to download this certificate (e.g., not the owner, or certificate is deactivated/revoked).
    -   `404 Not Found`: Certificate with the given ID does not exist.

### 2. Get Certificate Details by ID

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/certificates/{id}`
-   **Description**: Retrieves details of a specific certificate.
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the certificate)
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "id": "uuid",
        "user_id": "uuid",
        "vault_path": "string",
        "status": "string",
        "issue_date": "datetime",
        "expiration_date": "datetime",
        "common_name": "string",
        "serial_number": "string"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to view this certificate.
    -   `404 Not Found`: Certificate with the given ID does not exist.

### 3. Deactivate Certificate (Admin Only)

-   **HTTP Method**: `PUT`
-   **Path**: `/api/v1/certificates/{id}/deactivate`
-   **Description**: Deactivates a specific certificate, preventing further downloads/use through the system. (Admin only)
-   **Path Parameters**:
    -   `id`: `uuid` (The unique identifier of the certificate)
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "id": "uuid",
        "user_id": "uuid",
        "vault_path": "string",
        "status": "deactivated",
        "issue_date": "datetime",
        "expiration_date": "datetime",
        "common_name": "string",
        "serial_number": "string"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized (not an Admin).
    -   `404 Not Found`: Certificate with the given ID does not exist.
    -   `409 Conflict`: Certificate is already deactivated or revoked.

### 4. List Certificates

-   **HTTP Method**: `GET`
-   **Path**: `/api/v1/certificates`
-   **Description**: Retrieves a paginated list of certificates.
    -   Normal users can only see their own certificates.
    -   Admin users can see all certificates.
-   **Query Parameters**:
    -   `limit`: `integer` (Optional, default 10, max 100)
    -   `offset`: `integer` (Optional, default 0)
    -   `status`: `string` (Optional, filter by "active", "deactivated", "revoked")
    -   `user_id`: `uuid` (Optional, Admin only: filter by a specific user's certificates)
-   **Response**: `200 OK`, `application/json`
    ```json
    {
        "certificates": [
            {
                "id": "uuid",
                "user_id": "uuid",
                "vault_path": "string",
                "status": "string",
                "issue_date": "datetime",
                "expiration_date": "datetime",
                "common_name": "string",
                "serial_number": "string"
            }
        ],
        "total": "integer",
        "limit": "integer",
        "offset": "integer"
    }
    ```
-   **Error Responses**:
    -   `401 Unauthorized`: Not authenticated.
    -   `403 Forbidden`: Not authorized to filter by `user_id` (if not admin).
