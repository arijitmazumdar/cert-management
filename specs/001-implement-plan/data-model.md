# Data Model for 001-implement-plan

This document outlines the core entities and their relationships for the certificate management application.

## Entities

### User

Represents a user of the certificate management system.

-   **ID**: `UUID` (Primary Key, unique identifier)
-   **Role**: `ENUM` (`Normal`, `Admin`)
    -   `Normal` users can download certificates and view their activities.
    -   `Admin` users can download, view, and deactivate certificates, and view all user activities.
-   **Name**: `STRING` (Full name of the user)
-   **Email**: `STRING` (Unique email address, used for login/identification)

### Certificate

Represents a certificate managed by the system, potentially stored in a Vault server.

-   **ID**: `UUID` (Primary Key, unique identifier)
-   **UserID**: `UUID` (Foreign Key to `User.ID`, nullable if certificate is not directly associated with a single user yet)
-   **VaultPath**: `STRING` (Path to the certificate in the Vault server, e.g., `secret/data/certs/my-app/cert1`)
-   **Status**: `ENUM` (`active`, `deactivated`, `revoked`)
    -   `active`: The certificate is currently valid and in use.
    -   `deactivated`: An admin has marked the certificate as inactive, preventing further use/download through this system.
    -   `revoked`: The certificate has been revoked externally (e.g., via Vault or CA).
-   **IssueDate**: `TIMESTAMP` (Date and time the certificate was issued)
-   **ExpirationDate**: `TIMESTAMP` (Date and time the certificate expires)
-   **CommonName**: `STRING` (The Common Name (CN) from the certificate's subject)
-   **SerialNumber**: `STRING` (Unique serial number of the certificate)

### Activity

Records user actions within the certificate management system.

-   **ID**: `UUID` (Primary Key, unique identifier)
-   **UserID**: `UUID` (Foreign Key to `User.ID`)
-   **Action**: `STRING` (Description of the action performed, e.g., "downloaded certificate", "deactivated certificate", "login")
-   **Timestamp**: `TIMESTAMP` (Date and time the activity occurred)
-   **Details**: `JSONB` (PostgreSQL specific JSON type, storing additional structured data related to the activity, e.g., `{"certificate_id": "...", "ip_address": "..."}`)

## Relationships

-   **User to Certificate**: One-to-many. A `User` can be associated with multiple `Certificates` (downloads/ownership).
-   **User to Activity**: One-to-many. A `User` can perform multiple `Activities`.
-   **Certificate to Activity**: Many-to-one (indirectly). An `Activity` can relate to a specific `Certificate` via its `Details` field, but it's not a direct foreign key relationship at the database level for flexibility.
