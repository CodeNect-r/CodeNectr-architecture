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
B --> F[Chat Service]

%% Databases
C --> DB1[(PostgreSQL - Users)]
D --> DB2[(PostgreSQL - Projects / Files / Versions)]
E --> DB3[(PostgreSQL + pgvector)]

%% Kafka (Event Bus)
K[(Kafka Event Bus)]

%% PRODUCER FLOW
D -->|Produce: AI Request| K

%% AI Service
K -->|Consume AI Request| E[AI Service]
E -->|Produce: progress / tokens / response| K
E --> V[(Embeddings / pgvector)]
E --> LLM[LLM Provider]

%% CONSUMERS
K -->|Consume streaming events| F
K -->|Consume generated files| D

%% Chat Streaming
F -->|WebSocket / STOMP| A

%% Preview Trigger (AFTER SAVE - NOT KAFKA)
D -->|After Commit Event| G[Preview Service]

%% Preview Infrastructure
G --> Docker[Docker Engine]
Docker --> Containers[Preview Containers]
Containers --> Nginx[Nginx Dynamic Routing]

%% Preview Access
Nginx --> A 
