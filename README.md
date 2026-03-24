# CodeNect-r Architecture

CodeNect-r is an AI-powered web app builder designed to generate, modify, and preview applications from natural language prompts.

This repository documents the **system architecture**, **event flow**, **preview infrastructure**, and **AI pipeline design** behind the platform.

> Note: The implementation repository is private. This repo is intended to showcase architecture, engineering decisions, and system design.

---

## What CodeNect-r Does

- Generate frontend applications from natural language
- Modify existing projects with AI-assisted regeneration
- Stream generation progress and AI responses in real time
- Build and serve isolated preview environments dynamically
- Support scalable backend workflows using microservices and event-driven communication

---

## Core Capabilities

- **Microservices Architecture**
- **Kafka-based asynchronous workflows**
- **Real-time token and progress streaming**
- **RAG-based code regeneration**
- **Docker-powered isolated preview environments**
- **Dynamic Nginx routing for project previews**

---

## High-Level Architecture

```mermaid
flowchart LR

A[Frontend - React + Vite] -->|REST / WebSocket| B[API Gateway]

B --> C[Auth Service]
B --> D[Project Service]
B --> E[AI Service]
B --> F[Chat Service]
B --> G[Preview Service]

C --> DB1[(PostgreSQL - Users)]
D --> DB2[(PostgreSQL - Projects / Files / Versions)]

E --> K[(Kafka)]
E --> V[(pgvector / Embeddings)]
E --> LLM[LLM Provider]

F -->|Consume events| K
F -->|STOMP / WebSocket| A

D -->|Consume AI output| K
G -->|Consume AI output| K

G --> Docker[Docker Engine]
Docker --> Containers[Preview Containers]
Containers --> Nginx[Nginx Dynamic Routing]
Nginx --> A