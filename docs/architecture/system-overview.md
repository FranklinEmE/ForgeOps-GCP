# ForgeOps GCP — System Architecture

## 1. Architecture Overview

ForgeOps GCP will use a modular monolith architecture for the primary application combined with event-driven background processing.

The architecture is designed to provide clear domain boundaries, maintainability, scalability, reliability, and a practical path toward future service extraction if specific workloads require independent scaling.

## 2. High-Level Architecture

The initial system consists of:

* Next.js frontend
* NestJS backend API
* PostgreSQL database
* Redis
* Google Cloud Pub/Sub
* Background worker
* Google Cloud Storage
* Google Cloud Secret Manager
* Google Cloud Logging
* Google Cloud Monitoring

The primary backend will initially run as a modular monolith. Background workloads will be processed asynchronously by dedicated workers.

## 3. Frontend

The frontend will use Next.js, React, and TypeScript.

Responsibilities include:

* Authentication interface
* Organization management
* Project management
* Environment management
* Deployment management
* Operational dashboards
* Audit log views
* User and organization settings

The frontend will communicate with the backend through versioned HTTPS APIs.

## 4. Backend

The backend will use NestJS and TypeScript.

The backend will initially be organized as a modular monolith.

Major modules include:

* Authentication
* Users
* Organizations
* Memberships
* RBAC
* Projects
* Environments
* Deployments
* Audit
* Notifications
* Health

Business logic will be separated from HTTP controllers and infrastructure implementations.

## 5. Database

PostgreSQL will be the primary source of truth for application and business data.

The database will store:

* Users
* Organizations
* Memberships
* Roles
* Projects
* Environments
* Deployments
* Audit events

The detailed database schema will be defined separately in the database architecture phase.

## 6. Redis

Redis will be introduced for workloads that benefit from low-latency temporary storage.

Potential uses include:

* Caching
* Rate limiting
* Temporary state
* Background processing coordination

Redis will not be treated as the primary source of persistent business data.

## 7. Event-Driven Processing

Google Cloud Pub/Sub will be used for asynchronous event processing.

Example:

```text
API
 |
 | DeploymentCreated
 v
Pub/Sub
 |
 v
Worker
 |
 v
Deployment processing
 |
 v
PostgreSQL
```

This approach allows long-running or asynchronous operations to be separated from synchronous API requests.

## 8. Background Workers

Workers will process asynchronous operations.

Initial responsibilities may include:

* Deployment processing
* Event processing
* Notifications
* Retryable background operations

Workers will be designed to safely process events more than once through idempotent processing where required.

## 9. API Architecture

The backend API will use versioned REST endpoints.

Example:

```text
/api/v1/auth
/api/v1/users
/api/v1/organizations
/api/v1/projects
/api/v1/environments
/api/v1/deployments
/api/v1/audit
```

API contracts will be documented using OpenAPI.

## 10. Security Boundaries

Authentication will establish the identity of the user.

Authorization will determine whether the authenticated user can perform a requested action.

Tenant isolation will ensure that users cannot access resources belonging to organizations they are not authorized to access.

Backend authorization will be the authoritative security boundary.

Frontend permission checks will primarily be used to improve the user experience.

## 11. Application Layers

The backend will use clear architectural boundaries:

```text
Controller
    |
Application
    |
Domain
    |
Infrastructure
```

Controllers will handle HTTP concerns.

Application services will coordinate use cases.

Domain components will contain business rules.

Infrastructure components will communicate with databases, messaging systems, caches, and external services.

## 12. Reliability

The architecture will support:

* Timeouts
* Retries
* Idempotent event processing
* Health checks
* Graceful shutdown
* Failure handling
* Deployment rollback where appropriate

The implementation will avoid unnecessary distributed complexity.

## 13. Observability

Production services will provide:

* Structured logging
* Metrics
* Health checks
* Distributed tracing where appropriate
* Alerts

Observability will be integrated into the application and infrastructure rather than added only after deployment.

## 14. Scalability

The primary API will be stateless where possible so that multiple application instances can run concurrently.

Background workers will be independently scalable based on workload.

The architecture allows asynchronous workloads to scale separately from synchronous API traffic.

## 15. Architectural Principle

The project will prioritize:

1. Simplicity
2. Security
3. Maintainability
4. Reliability
5. Observability
6. Scalability
7. Cost efficiency

Technologies will be introduced only when they solve a real engineering requirement.
