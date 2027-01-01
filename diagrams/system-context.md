# System context / Contexto del sistema

Conceptual development architecture; not an assertion of a production deployment.

```mermaid
flowchart TD
    Customer[Customer / Cliente]
    Business[Retail operator / Comercio]
    Channel[Chat channel adapter / Adaptador de canal]
    SellerBot[SellerBot modular backend]
    Models[Configurable model providers]
    PostgreSQL[(PostgreSQL)]
    Customer <-->|Conversation| Channel
    Channel <-->|Messages and replies| SellerBot
    Business -->|Catalog and orders| SellerBot
    SellerBot <-->|Interpretation and policy review| Models
    SellerBot <-->|Verified data and transactions| PostgreSQL
```

The ordering workflow can be tested locally without a live WhatsApp channel. Model proposals do not authorize transactions.
