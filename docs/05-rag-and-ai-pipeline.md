# RAG and AI Pipeline

CodeNect-r supports both initial generation and iterative modification of projects.

## Why Retrieval Matters

When modifying an existing project, the system should not blindly regenerate everything. It should understand which files are most relevant to the user request.

## High-Level Flow

1. Store project code context
2. Generate embeddings for relevant content
3. Persist embeddings in vector storage
4. On modification request, embed the new prompt
5. Run similarity search
6. Identify relevant files
7. Build focused context
8. Regenerate only the impacted files

## Design Principles

- avoid unnecessary full-project rewrites
- preserve project consistency
- reduce cost and latency
- improve relevance of regenerated output

## Streaming UX

The AI pipeline also emits:
- progress messages
- token events
- completion state

This gives users a more transparent and interactive experience.

## What Is Intentionally Not Shared Here

This architecture repo does not expose:
- exact prompts
- proprietary prompt templates
- internal prompt chaining logic
- private guardrails
- model vendor secrets