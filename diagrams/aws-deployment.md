# AWS deployment (illustrative target)

This diagram is a possible hosting topology, not a live deployment or a cost/availability claim.

```mermaid
flowchart TD
    Internet[Chat or web channel] --> Edge[Channel or API endpoint]
    Edge --> App[Containerized FastAPI modular backend]
    App --> DB[(Managed PostgreSQL)]
    App --> Secrets[Managed secrets]
    App --> Logs[Monitoring and logs]
    App --> Models[External model providers]
```
