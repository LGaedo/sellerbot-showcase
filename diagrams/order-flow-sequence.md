# Order flow sequence / Flujo de un pedido

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Channel and orchestrator
    participant G as Guardian
    participant P as Planner
    participant T as Catalog tools
    participant B as Deterministic backend
    participant D as PostgreSQL
    C->>O: Ask for products or change cart
    O->>G: Check input
    O->>D: Read saved cart and pending choices
    O->>P: Message and current state
    P->>T: Search catalog without mutation
    T->>D: Retrieve verified data
    T-->>P: Matching candidates
    P->>B: Propose action and quantities
    B->>D: Validate catalog, calculate totals, persist permitted draft
    alt Genuine ambiguity
        B-->>O: Present verified alternatives, ask customer
    else Resolved selection
        B-->>O: Cart summary and verified total
    end
    O->>G: Review output when required
    O-->>C: Reply
    C->>O: Explicitly confirm current order
    O->>B: Confirm current proposal
    B->>D: Validate and persist idempotently
    D-->>B: Same order for repeated confirmation
    B-->>O: Order ID and verified total
    O-->>C: Confirmation
```

Only backend code can authorize and persist commercial state. Informational queries and hypothetical changes do not change the actual order.
