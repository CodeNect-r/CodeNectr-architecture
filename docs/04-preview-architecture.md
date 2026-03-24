# Preview Architecture

The preview system is one of the most important platform components because it transforms generated code into a live, viewable application.

## Goals

- create isolated preview environments
- support project-by-project runtime separation
- enable fast rebuilds
- give users live feedback after generation

## Preview Lifecycle

1. Preview Service receives an event indicating generated files are ready
2. It fetches project files from Project Service
3. A temporary build workspace is created
4. A Docker image is built for the project
5. A container is started on an assigned port
6. Nginx is updated with a dynamic route for that preview
7. Frontend opens the preview URL

## Why Docker

Docker gives each preview:
- isolation
- predictable runtime
- repeatable builds
- easier cleanup

## Why Nginx Dynamic Routing

Instead of exposing raw ports directly, Nginx provides a cleaner routing layer.

Example:
- `project-id.localhost` routes to the correct preview container

This makes the system feel like a real hosted development environment.

## Operational Considerations

- preserve old working preview until the new one is healthy
- handle failed builds gracefully
- clean up stopped containers
- maintain preview status records
- support future limits on CPU and memory per preview