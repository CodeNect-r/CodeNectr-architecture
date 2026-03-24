# Service Breakdown

## API Gateway

The API Gateway is the unified entry point for frontend requests.

### Responsibilities
- route requests to backend services
- centralize authentication checks
- enforce CORS and request policies
- expose REST and WebSocket endpoints

---

## Auth Service

Handles identity and token issuance.

### Responsibilities
- signup and login
- refresh token handling
- current user lookup
- JWT issuance and validation

---

## Project Service

Stores project-level information and generated files.

### Responsibilities
- create and list projects
- persist generated files
- manage file versions
- enforce project ownership checks
- serve project files to preview workflows

---

## AI Service

The AI orchestration core of the platform.

### Responsibilities
- receive generation or regeneration requests
- build context for prompts
- generate embeddings
- run retrieval for relevant files
- call the LLM provider
- publish progress, token, and final file events

---

## Chat Service

Supports real-time interaction between backend workflows and the frontend.

### Responsibilities
- manage WebSocket/STOMP channels
- forward streaming events to the correct session
- connect async AI workflows to live UI updates
- support session-aware communication

---

## Preview Service

Builds and runs generated apps in isolated environments.

### Responsibilities
- fetch project files
- prepare build workspace
- build Docker images
- run preview containers
- assign preview ports
- update dynamic Nginx routing
- report preview status

---

## Why This Split Works

This service separation keeps the system easier to reason about and allows each component to scale according to its workload.

Examples:
- AI Service is compute-heavy
- Chat Service is connection-heavy
- Preview Service is infra-heavy
- Project Service is storage-heavy