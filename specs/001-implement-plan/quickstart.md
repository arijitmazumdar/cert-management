# Quickstart Guide for 001-implement-plan

This guide provides instructions to quickly set up and run the certificate management application for local development using Docker Compose.

## Prerequisites

Before you begin, ensure you have the following installed:

-   **Docker Desktop**: Includes Docker Engine and Docker Compose.
-   **Go**: Latest stable version.
-   **Node.js & npm/yarn**: For Angular frontend development (use recommended version for Angular 17+).

## 1. Clone the Repository

```bash
git clone <repository_url>
cd cert-management
```

## 2. Environment Configuration

Create a `.env` file in the project root (`cert-management/.env`) for local development secrets. This file is ignored by Git.

```env
# Database Configuration
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=cert_management
POSTGRES_HOST=db
POSTGRES_PORT=5432

# Vault Configuration (for local development/testing)
# This assumes you have a local Vault server or a mock setup.
VAULT_ADDR=http://localhost:8200
VAULT_TOKEN=root
VAULT_KV_PATH=secret/data/certs
```

**Note**: For production, these secrets will be managed by Kubernetes secrets and Vault.

## 3. Build and Run with Docker Compose

This command will build the Docker images for both the Go backend and the Angular frontend, set up a PostgreSQL database, and start all services.

```bash
docker-compose up --build
```

**Note**:
-   The first build might take some time as it downloads dependencies and builds images.
-   If you encounter issues, ensure Docker Desktop is running and you have sufficient system resources.

## 4. Access the Application

Once all services are up and running:

-   **Angular Frontend**: Access the application in your web browser at `http://localhost:4200` (default Angular development server port).
-   **Go Backend API**: The backend API will be running on `http://localhost:8080` (default Go server port). You can test API endpoints using tools like Postman or curl.

## 5. Stopping the Application

To stop all running services and remove the containers:

```bash
docker-compose down
```

To stop and remove volumes (e.g., to reset the database state):

```bash
docker-compose down -v
```

## 6. Initial Database Setup (Optional, if not handled by backend migrations)

If the backend does not automatically run database migrations on startup, you might need to connect to the PostgreSQL container and manually run migration scripts.

```bash
# Find the name of your postgres container
docker-compose ps

# Connect to the database
docker exec -it <postgres_container_name> psql -U user -d cert_management
```

## 7. Next Steps

-   Refer to `IMPL_PLAN.md` for the detailed implementation plan.
-   Refer to `data-model.md` for entity definitions.
-   Refer to the `contracts/` directory for API specifications.
