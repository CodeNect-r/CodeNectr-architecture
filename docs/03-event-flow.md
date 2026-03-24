# Event Flow

CodeNect-r uses Kafka to decouple services involved in AI generation and project update workflows.

## Why Kafka

AI generation is not an instant operation. It may involve:
- retrieval
- prompt construction
- model calls
- progressive output
- file persistence
- preview rebuilding

Using Kafka allows the system to remain responsive while these steps execute asynchronously.

## Core Event Patterns

### 1. AI Request
A generation or regeneration request is produced when the user submits a prompt.

Typical payload includes:
- projectId
- sessionId
- userEmail
- prompt
- operation type

### 2. Progress Events
Published during long-running generation steps to give the UI meaningful status updates.

Examples:
- planning project
- generating file
- saving files
- preview build started

### 3. Token Events
Published as the AI produces incremental output so the UI can stream responses live.

### 4. Final Response Event
Published when generation is complete and generated files are available.

Consumers may include:
- Project Service
- Preview Service
- Chat Service

## Benefits

- loose coupling between services
- better fault isolation
- easier retries
- improved user experience through live updates
- future extensibility for analytics, monitoring, and audit trails