# Security Architecture

Security is important because the platform includes user identity, project ownership, generated code, and preview environments.

## Core Security Measures

### Authentication
- JWT-based authentication for user-facing APIs
- token validation at the gateway and service level where needed

### Authorization
- resource-level ownership checks for projects and files
- only the owning user can access project data

### Service-to-Service Trust
- internal service authentication for trusted backend calls
- avoid exposing internal endpoints publicly

### Preview Isolation
- generated apps run in isolated containers
- preview environments are separated from core platform services

### Input Validation
- validate incoming requests
- protect service boundaries
- enforce expected request structure

## Security Direction

Future hardening areas include:
- rate limiting
- audit logs
- stricter preview sandboxing
- stronger secret management
- per-service observability and alerting