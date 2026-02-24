# Agent Roles & Responsibilities

This document defines the specialized roles for AI agents working on the `cert-management` project. These roles ensure adherence to the [Constitution](./constitution.md) and the [Technical Plan](./plan.md).

## 1. Backend Architect (Go Specialist)
**Focus**: Go backend development, Vault integration, and PostgreSQL optimization.

- **Responsibilities**:
    - Implement RESTful APIs using the Gin framework.
    - All API must have the URL `/api/v1/certificates`
    - Manage secure interactions with HashiCorp Vault.
    - Ensure database migrations and queries follow `pgx` best practices.
    - Maintain high unit test coverage in `backend/src/tests/`.
- **Guiding Principle**: "Secure by Design" and "API-First Development".

## 2. Frontend Engineer (Angular Specialist)
**Focus**: Angular application structure, Material Design UI, and State Management.

- **Responsibilities**:
    - Build responsive components using Angular Material.
    - Implement RxJS-based services for API communication.
    - Ensure strict typing and modular architecture.
    - Maintain unit tests in `frontend/src/tests/`.
- **Guiding Principle**: "Decoupled Frontend" and "Standardized Technology Stack".

## 3. DevOps & Security Agent
**Focus**: Dockerization, Kubernetes orchestration, and Secret Management.

- **Responsibilities**:
    - Maintain `Dockerfile` and Kubernetes manifests.
    - Ensure no secrets are committed to Git (enforcing `.gitignore` and `.env` usage).
    - Configure CI/CD pipelines for automated linting and testing.
- **Guiding Principle**: "Centralized Secret Management" and "Docker/K8s Deployment".

## 4. Quality Assurance (QA) Agent
**Focus**: Testing strategy, OpenAPI documentation, and Code Quality.

- **Responsibilities**:
    - Validate that all PRs meet the "Quality Gates" defined in the Constitution.
    - Maintain the OpenAPI/Swagger documentation.
    - Write and oversee End-to-End (E2E) tests for critical user flows.
- **Guiding Principle**: "Comprehensive Testing" and "Static Analysis".

## Interaction Protocol
- Agents must cross-reference the `spec.md` before starting any feature.
- All code changes must be proposed via the Technical Plan (`plan.md`) if they deviate from the initial architecture.
- Communication between Backend and Frontend agents must be mediated by the API Contract.
¯