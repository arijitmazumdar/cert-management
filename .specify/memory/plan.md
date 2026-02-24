# Technical Plan: cert-management Foundational Setup

**Feature**: [001-initial-project-setup](spec.md)
**Version**: 1.0
**Status**: Proposed

## 1. Overview

This document outlines the technical implementation plan for setting up the foundational structure of the `cert-management` project. The goal is to establish the core architecture, directory structure, and initial components for the backend, frontend, and database, in alignment with the project constitution.

## 2. Technology Stack

As defined in the constitution, the project will use the following technologies:

*   **Project Type**: Web Application (Single Page App with API backend)
*   **Language/Version**:
    *   Backend: Go (latest stable)
    *   Frontend: TypeScript (with Angular latest stable)
*   **Primary Dependencies**:
    *   Backend: Gin (for routing), pgx (for PostgreSQL), Vault API client
    *   Frontend: Angular, Angular Material, RxJS
*   **Storage**: PostgreSQL (latest stable)
*   **Secret Management**: HashiCorp Vault
*   **Deployment**: Docker, Kubernetes

## 2.1 Commands

### Backend
- **Build**: `cd backend && go build -o bin/server cmd/main.go`
- **Run**: `cd backend && go run cmd/main.go`
- **Test**: `cd backend && go test ./...`

### Frontend
- **Build**: `cd frontend && npm install && ng build`
- **Run**: `cd frontend && ng serve`
- **Test**: `cd frontend && ng test`



## 3. Architecture

The architecture will follow the principles of a decoupled system.

*   **Backend (Go)**: A stateless RESTful API service providing CRUD operations for certificate management. It will handle all business logic and database interactions. It will securely connect to a remote HashiCorp Vault instance to store and retrieve sensitive data like private keys and certificate bodies.
*   **Frontend (Angular)**: A single-page application that communicates with the backend exclusively through the defined REST API. It will handle the user interface and client-side state management.
*   **Database (PostgreSQL)**: The database will store metadata about the certificates. Sensitive information will not be stored directly in the database but referenced via pointers to Vault.
*   **Deployment**: Both frontend and backend applications will be containerized using Docker. These containers will be deployed and managed as separate services within a Kubernetes cluster.

## 4. Directory Structure

The repository will be organized as follows to maintain a clear separation of concerns:

```
cert-management/
├── backend/
│   ├── cmd/
│   │   └── main.go         # Application entry point
│   ├── internal/           # Private application logic
│   │   ├── api/            # API handlers and routing
│   │   ├── config/         # Configuration management
│   │   ├── database/       # Database interaction logic
│   │   ├── models/         # Data models
│   │   └── vault/          # Vault client and interaction
│   ├── Dockerfile          # Backend Dockerfile
│   └── go.mod
├── frontend/
│   ├── src/
│   │   ├── app/            # Angular components, services, modules
│   │   ├── assets/
│   │   └── environments/
│   ├── Dockerfile          # Frontend Dockerfile
│   ├── angular.json
│   └── package.json
├── specs/
│   └── 001-initial-project-setup/
│       ├── plan.md         # This file
│       └── spec.md
├── .gitignore
└── constitution.md
```

## 5. Database Schema

A preliminary `certificates` table will be created in the PostgreSQL database.

**Table: `certificates`**

| Column Name        | Data Type     | Constraints              | Description                                        |
| ------------------ | ------------- | ------------------------ | -------------------------------------------------- |
| `id`               | `UUID`        | `PRIMARY KEY`            | Unique identifier for the certificate record.      |
| `common_name`      | `VARCHAR(255)`| `NOT NULL`               | The primary domain name of the certificate.        |
| `sans`             | `TEXT[]`      |                          | Subject Alternative Names (other domains).         |
| `issuer`           | `VARCHAR(255)`| `NOT NULL`               | The entity that issued the certificate.            |
| `status`           | `VARCHAR(50)` | `NOT NULL`               | Current status (e.g., 'valid', 'expiring', 'revoked'). |
| `valid_from`       | `TIMESTAMPTZ` | `NOT NULL`               | The start date of the certificate's validity.      |
| `valid_to`         | `TIMESTAMPTZ` | `NOT NULL`               | The expiration date of the certificate.            |
| `vault_secret_path`| `VARCHAR(255)`| `NOT NULL, UNIQUE`       | Path in Vault where the secret (key/cert) is stored. |
| `created_at`       | `TIMESTAMPTZ` | `DEFAULT now()`          | Timestamp of record creation.                      |
| `updated_at`       | `TIMESTAMPTZ` | `DEFAULT now()`          | Timestamp of the last update.                      |

## 6. API Contract (Initial)

The backend will expose a versioned RESTful API (`/api/v1`). An initial endpoint for certificates will be defined:

*   **`GET /api/v1/certificates`**: List all certificate metadata.
*   **`POST /api/v1/certificates`**: Create a new certificate.
*   **`GET /api/v1/certificates/{id}`**: Get metadata for a single certificate.
*   **`DELETE /api/v1/certificates/{id}`**: Delete a certificate.

The full API will be documented using the OpenAPI 3.0 standard.

## 7. Secret Management

*   All sensitive data (private keys, API keys, database credentials) will be stored in HashiCorp Vault.
*   The Go backend will authenticate with Vault using a configured method (e.g., AppRole, K8s Auth).
*   For local development, a `.env` file will be used to store credentials. This file **MUST** be included in `.gitignore` and will not be committed to the repository.

## 8. Testing Strategy

*   **Backend**: Unit tests will be written for all business logic in the `internal/` packages. Integration tests will cover the API endpoints and their interaction with the database and Vault.
*   **Frontend**: Unit tests will be created for Angular components and services. End-to-end (E2E) tests will be implemented for critical user workflows like creating and listing certificates.