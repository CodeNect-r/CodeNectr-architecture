
---

## `docs/01-system-overview.md`

```md
# System Overview

CodeNect-r is an AI-powered web application builder designed to convert natural language prompts into runnable frontend projects and support iterative modification over time.

The platform is built as a distributed microservices system to separate responsibilities, improve scalability, and support asynchronous AI workflows.

## Why Microservices

The system includes several distinct responsibilities:

- authentication and identity
- project and file persistence
- AI generation and regeneration
- real-time streaming
- preview build and runtime orchestration

These components have different scaling characteristics and failure modes. A microservices architecture allows them to evolve independently and communicate through well-defined APIs and events.

## Primary User Flow

1. User submits a prompt from the frontend
2. Request flows through the API Gateway
3. Project and chat session state are created or retrieved
4. AI generation is triggered asynchronously
5. Progress and token events are streamed back to the frontend
6. Generated files are persisted
7. Preview service builds and serves a live preview
8. User iterates with follow-up modifications

## Main Architectural Themes

- **Asynchronous processing** for heavy AI workflows
- **Decoupled services** using Kafka
- **Realtime UX** through streaming events
- **Isolated preview environments** using Docker
- **Selective regeneration** using retrieval and impact analysis

## High-Level Requirements

- support project creation and modification
- maintain responsive UX during long AI operations
- persist generated files and versions
- provide live previews safely
- enable future scaling and production hardening