# Modular backend / Backend modular

A conceptual map of the consolidated architecture, not a disclosure of the private source tree. The backend is a modular monolith (not a claim of independently deployed microservices).

```mermaid
flowchart TB
    Channel[Chat or test panel] --> Inbound[Channel adapters / FastAPI]
    subgraph Product[Conversational sales / Ventas conversacionales]
        Intake[Input guard]
        Flow[Conversation orchestrator]
        Planner[Seller Planner]
        Guard[Guardian output review]
        Checkout[Checkout and optional response composition]
        Intake --> Flow --> Planner
        Planner --> Checkout --> Guard
    end
    Inbound --> Intake
    Planner <-->|Read only| Retrieval[Catalog tools / RAG]
    subgraph Search[Hybrid catalog retrieval / Recuperación híbrida]
        Retrieval --> Hash[Hash and lexical baseline / Búsqueda base]
        Hash --> Evidence{Sufficient evidence? / Evidencia suficiente?}
        Evidence -->|Yes / Sí| Candidates[Evidence, suggestions or clarification]
        Evidence -->|No; optional feature enabled| Semantic[Semantic vectors / Embeddings]
        Semantic --> Candidates
        Evidence -->|No; feature disabled| Candidates
        Candidates --> Retrieval
    end
    Planner <-.-> Providers[Configurable model providers]
    Guard <-.-> Providers
    subgraph Shared[Shared commerce / Comercio compartido]
        Rules[Deterministic validation and amount calculation]
        Persist[Persistence ports and adapters]
        Rules --> Persist
    end
    Checkout --> Rules
    Formal[Separate formal quote-to-order product] --> Rules
    Hash --> DB[(PostgreSQL)]
    Semantic --> DB
    Persist --> DB
    Guard --> Inbound
    Checkout -->|No review needed| Inbound
    Bootstrap[Bootstrap / composition] -.-> Product
    Bootstrap -.-> Shared
```

- Product boundaries separate conversational sales from formal quote conversion.
- Semantic fallback is integrated but disabled by default pending rollout validation. A semantic suggestion is informational until independently validated; it never authorizes a cart mutation.
- Shared commercial rules own pricing, quantities, stock and order invariants.
- Technical adapters connect channels, models and persistence without transferring commercial authority to an LLM.
- Local automated architecture checks and independent review protect module boundaries; deployment is not yet production.
