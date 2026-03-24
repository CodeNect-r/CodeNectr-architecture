# Scaling and Failure Handling

The system is designed with production-oriented patterns, even though architecture continues to evolve.

## Scaling Considerations

### Gateway
Can be horizontally scaled behind a load balancer.

### AI Service
Can scale independently based on generation workload.

### Chat Service
Can scale based on active WebSocket sessions.

### Preview Service
Can scale according to build and runtime demand.

### Kafka
Acts as the buffer between services, helping absorb spikes in async workloads.

## Failure Handling Patterns

### AI Failure
If generation fails:
- publish failure state
- surface meaningful UI feedback
- preserve chat session continuity

### Preview Build Failure
If preview build fails:
- preserve previous healthy preview if available
- store failure status
- expose logs for debugging

### Event Ordering / Consistency
Async systems can face timing issues. Services should:
- handle eventual consistency
- retry when dependent data is not ready
- avoid assuming strict synchronous ordering

## Operational Maturity Goals

- retry strategies
- dead-letter topic handling
- preview cleanup jobs
- structured logging
- metrics and tracing