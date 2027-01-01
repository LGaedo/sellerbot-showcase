**Languages / Idiomas:** [English](#english) · [Español](#espanol)

<a name="english"></a>

# SellerBot: Conversational Commerce in Development

SellerBot is a conversational commerce system in development for small retailers. A shopper can find products, change quantities and confirm an order in a conversation. The language model interprets the request; the backend validates every change and decides what gets saved.

**Status:** End-to-end purchase flows have been tested locally with real language models and an isolated PostgreSQL database. OpenAI, DeepSeek Flash and a Kimi-based Planner configuration have been evaluated. The consolidated architecture has passed automated checks; live-model reliability is still under evaluation. The pilot with retailers has not yet begun. This is not a production deployment. This repository contains public documentation only; the implementation and prompts remain private.

## AI stack and agent flow

- **LLM and runtime:** Seller Planner uses a configurable model/provider adapter. The normal tool loop is native; an OpenAI Agents SDK integration is available for selected configurations. DeepSeek Flash and Kimi have also been evaluated through provider-specific adapters. The backend supplies versioned instructions and the current conversation state: the message, cart and pending choices.
- **Tool calling and catalog RAG:** The Planner can call catalog and stock tools. The catalog RAG uses hash-based and lexical retrieval as its baseline. When evidence is insufficient, the optional hybrid retriever may consult a semantic embedding index and return grounded suggestions or request clarification; a semantic candidate never automatically becomes a cart item. The new hybrid capability is integrated but remains disabled by default pending rollout validation. The model uses the retrieved evidence rather than memorizing a store's products. Catalog matches do not by themselves authorize a cart change.
- **Agent roles and safeguards:** Seller Planner interprets and proposes; Guardian reviews the response when required. Carrier is deterministic code that checks proposed changes. The backend controls pricing, stock, confirmation and order persistence.
- **AI evaluation:** Conversations are tested with a live model, then checked against actual cart and order state in PostgreSQL. The tests measure behavior, not exact wording.

### Architecture at a glance

[View diagram](https://raw.githubusercontent.com/LGaedo/sellerbot-showcase/main/docs/agent-flow-en.svg)

Blue: agents · Green: RAG and tools · Purple: backend and data · Amber: evals

```mermaid
flowchart TB
    C["Shopper"] --> O["FastAPI · conversation orchestrator"]
    O --> GI["Guardian · input check"]
    GI -->|"Message, current cart and pending choices"| P["Seller Planner · configurable LLM"]
    P <-->|"Tool calls and results"| T["Catalog and stock tools"]
    T --> H["Catalog RAG · hash and lexical retrieval"]
    H --> J{"Sufficient catalog evidence?"}
    J -->|Yes| A["Evidence, suggestions or clarification"]
    J -->|No; optional fallback enabled| S["Semantic vector search · embeddings"]
    S --> A
    J -->|No; fallback disabled| A
    A --> T
    H --> D[("PostgreSQL")]
    S --> D
    P -->|"Proposed action"| V["Carrier and backend · validate commercial rules"]
    T --> D
    V -->|"Read or write only as permitted"| D
    V --> R["Compose response from verified data"]
    R -->|"When review is needed"| G["Guardian · checks the response"]
    G -->|"Accept or request correction"| O
    R -->|"When no review is needed"| O
    O -->|"Reply"| C
    E["Evals · live-model conversations"] -.->|"Check cart and order state"| D
    classDef agent fill:#dbeafe,stroke:#1d4ed8,color:#0f172a,stroke-width:2px
    classDef rag fill:#dcfce7,stroke:#15803d,color:#0f172a,stroke-width:2px
    classDef evals fill:#fef3c7,stroke:#a16207,color:#0f172a,stroke-width:2px
    classDef backend fill:#ede9fe,stroke:#6d28d9,color:#0f172a,stroke-width:2px
    classDef edge fill:#f1f5f9,stroke:#475569,color:#0f172a,stroke-width:2px
    class P,G,GI agent
    class T,H,J,S,A rag
    class E evals
    class V,D backend
    class C,O,R edge
```

The Planner interprets the customer's intent. Guardian checks input and reviews output when required; it is not a second checkout agent. An optional response composer can draft the reply when needed; it has no authority over cart or orders. Carrier is deterministic backend code, not a model. The backend owns the cart and is the only layer that can persist an order.

## How an order works

1. **Understand.** The Planner reads the message along with the current cart and any pending choices. It can look up products and propose a change without rebuilding the whole cart.
2. **Validate.** Backend code checks the product, pack size, quantity, price and stock against actual catalog data. It calculates totals rather than relying on the model to do the math.
3. **Confirm.** The backend saves an order only after explicit confirmation. Repeating a confirmation returns the same order instead of creating another.

## What I tested

- Changed one item in an existing cart without losing the other lines.
- Confirmed a purchase and checked that replaying the confirmation returned the same order ID, with a single order saved in PostgreSQL.
- Checked outcomes in the database as well as the chat; a convincing response alone is not proof that the order was saved correctly.

These are verified test scenarios, including completed multi-turn purchases with different model configurations and independent PostgreSQL checks, not a claim that every conversation is reliable. Ambiguous requests and recovery when the model misreads a turn are still being evaluated.

## Technical design

| Area | Tools and responsibilities |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Application backend | Python, FastAPI, Pydantic |
| Persistence and migrations | SQLAlchemy, Alembic |
| Agent runtime | Configurable providers; native tool loop and optional OpenAI Agents SDK integration; DeepSeek Flash and Kimi evaluated |
| Agent tools | Catalog search and stock lookup |
| Deterministic commerce logic | Product and pack validation, cart updates, pricing, totals and idempotent confirmation |
| Data | PostgreSQL for catalog, cart and orders |
| Local runtime | Docker |
| Testing | pytest, Vitest, React Testing Library, live-model conversation runs, targeted regression tests and PostgreSQL state checks |
| Development workflow | Git and GitHub pull requests, Codex and Claude Code for AI-assisted development, separate review and test verification |

The backend is organized as a modular monolith with explicit boundaries between conversational sales, formal quote-to-order, shared commerce rules, and technical adapters/bootstrap. Automated local architecture checks and independent review guard new changes. [Conceptual module map](diagrams/container-architecture.md).

The architecture separates the chat channel from the ordering flow. The development focuses on getting the sale right end to end; WhatsApp is not a requirement for the demonstrated purchase flow.

No private source code, prompts, credentials, customer data, or internal traces are included.

---

<a name="espanol"></a>

# SellerBot: comercio conversacional en desarrollo

SellerBot es un sistema de comercio conversacional en desarrollo para pequeños comercios. Un cliente puede buscar productos, cambiar cantidades y confirmar un pedido en una conversación. El modelo interpreta lo que pide; el backend valida cada cambio y decide qué se guarda.

**Estado:** Ya probamos recorridos de compra de punta a punta en un entorno local, con modelos reales y PostgreSQL aislado. Se han evaluado OpenAI, DeepSeek Flash y una configuración de Planner con Kimi. La arquitectura consolidada pasó controles automatizados; la confiabilidad con modelos reales sigue en evaluación. El piloto con comercios aún no ha comenzado. No es un despliegue en producción. Este repositorio solo contiene documentación pública; la implementación y los prompts son privados.

## Stack de IA y flujo de agentes

- **LLM y ejecución:** Seller Planner utiliza un adaptador configurable de modelo y proveedor. El ciclo de herramientas habitual es nativo; existe una integración con OpenAI Agents SDK para configuraciones específicas. También se han evaluado adaptadores de DeepSeek Flash y Kimi. El backend le pasa instrucciones versionadas y el estado del turno: mensaje, carrito y opciones pendientes.
- **Herramientas y RAG de catálogo:** Planner puede consultar catálogo y stock. El RAG de catálogo usa búsqueda por hash y señales léxicas como base. Cuando falta evidencia, el recuperador híbrido opcional puede consultar un índice de embeddings y devolver sugerencias fundamentadas o pedir aclaración; un candidato semántico nunca se agrega automáticamente al carrito. La nueva capacidad híbrida está integrada, pero sigue desactivada por defecto mientras se valida su activación. El modelo usa los resultados; no tiene que memorizar los productos de la tienda. Encontrar un producto no autoriza por sí solo un cambio al carrito.
- **Agentes y controles:** Seller Planner interpreta y propone; Guardian revisa la respuesta cuando corresponde. Carrier es código determinista que valida las propuestas. El backend controla precios, stock, confirmación y guardado del pedido.
- **Evaluación de IA:** Las conversaciones se prueban con un modelo real y se comprueba el estado del carrito y del pedido en PostgreSQL. Se evalúa el comportamiento, no una frase exacta.

### Arquitectura

[Ver diagrama](https://raw.githubusercontent.com/LGaedo/sellerbot-showcase/main/docs/agent-flow-es.svg)

Azul: agentes · Verde: RAG y herramientas · Morado: backend y datos · Ámbar: evaluaciones

```mermaid
flowchart TB
    C["Cliente"] --> O["FastAPI · orquestador de la conversación"]
    O --> GI["Guardian · control de entrada"]
    GI -->|"Mensaje, carrito y opciones pendientes"| P["Seller Planner · LLM configurable"]
    P <-->|"Llamadas a herramientas y resultados"| T["Herramientas de catálogo y stock"]
    T --> H["RAG de catálogo · búsqueda hash y léxica"]
    H --> J{"¿Evidencia suficiente?"}
    J -->|Sí| A["Evidencia, sugerencias o aclaración"]
    J -->|No; refuerzo opcional activo| S["Búsqueda vectorial semántica · embeddings"]
    S --> A
    J -->|No; refuerzo desactivado| A
    A --> T
    H --> D[("PostgreSQL")]
    S --> D
    P -->|"Acción propuesta"| V["Carrier y backend · validan reglas de venta"]
    T --> D
    V -->|"Lectura o escritura según corresponda"| D
    V --> R["Compone la respuesta con datos verificados"]
    R -->|"Si requiere revisión"| G["Guardian · revisa la respuesta"]
    G -->|"Aprueba o pide una corrección"| O
    R -->|"Si no requiere revisión"| O
    O -->|"Respuesta"| C
    E["Evaluaciones · conversaciones con el modelo real"] -.->|"Comprueban carrito y pedido"| D
    classDef agent fill:#dbeafe,stroke:#1d4ed8,color:#0f172a,stroke-width:2px
    classDef rag fill:#dcfce7,stroke:#15803d,color:#0f172a,stroke-width:2px
    classDef evals fill:#fef3c7,stroke:#a16207,color:#0f172a,stroke-width:2px
    classDef backend fill:#ede9fe,stroke:#6d28d9,color:#0f172a,stroke-width:2px
    classDef edge fill:#f1f5f9,stroke:#475569,color:#0f172a,stroke-width:2px
    class P,G,GI agent
    class T,H,J,S,A rag
    class E evals
    class V,D backend
    class C,O,R edge
```

Seller Planner interpreta la intención del cliente. Guardian controla la entrada y revisa la salida cuando corresponde; no es otro agente de compra. Un compositor opcional puede redactar la respuesta cuando hace falta, sin autoridad sobre el carrito ni los pedidos. Carrier es código determinista del backend, no un modelo. El backend controla el carrito y es el único que puede guardar un pedido.

## Cómo funciona un pedido

1. **Interpretar.** Planner recibe el mensaje, el carrito actual y las opciones pendientes. Puede buscar productos y proponer un cambio sin reconstruir todo el carrito.
2. **Validar.** El backend comprueba producto, presentación, cantidad, precio y stock con los datos del catálogo. También calcula los totales, sin delegárselos al modelo.
3. **Confirmar.** El backend guarda el pedido solo después de una confirmación explícita. Si se repite la confirmación, devuelve el mismo pedido sin crear otro.

## Qué probé

- Cambiar un producto del carrito sin perder las demás líneas.
- Confirmar una compra y verificar que, al repetir la confirmación, se devolvió el mismo ID y quedó un solo pedido en PostgreSQL.
- Comprobar el resultado tanto en el chat como en la base de datos. Una respuesta convincente no demuestra que el pedido se guardó bien.

Son casos verificados, incluidos recorridos multiturno completados con diferentes configuraciones de modelos y comprobaciones independientes en PostgreSQL; no una garantía para todas las conversaciones. Sigue en evaluación cómo maneja el bot las solicitudes ambiguas y cómo se recupera si interpreta mal un turno.

## Stack y herramientas

| Área | Herramientas y responsabilidades |
| --- | --- |
| Interfaz | React, TypeScript, Vite |
| Backend | Python, FastAPI, Pydantic |
| Persistencia y migraciones | SQLAlchemy, Alembic |
| Ejecución de agentes | Proveedores configurables; ciclo nativo y SDK de OpenAI opcional; DeepSeek Flash y Kimi evaluados |
| Herramientas del agente | Búsqueda en el catálogo y consulta de stock |
| Lógica comercial determinista | Validación de producto y presentación, cambios al carrito, precios, totales y confirmación sin duplicados |
| Datos | PostgreSQL para catálogo, carrito y pedidos |
| Entorno local | Docker |
| Pruebas | pytest, Vitest, React Testing Library, conversaciones con un modelo real, regresiones y comprobaciones en PostgreSQL |
| Flujo de desarrollo | Git y pull requests de GitHub, Codex y Claude Code para desarrollo asistido por IA, revisión separada y verificación de pruebas |

El backend se organiza como un monolito modular, con límites explícitos entre ventas conversacionales, conversión de cotizaciones formales, reglas comerciales compartidas y adaptadores técnicos/arranque. Los cambios pasan controles locales de arquitectura y revisión independiente. [Mapa conceptual de módulos](diagrams/container-architecture.md).

La arquitectura separa el canal de chat del flujo de compra. El desarrollo se enfoca en completar bien una venta de punta a punta; el recorrido demostrado no depende de WhatsApp.

No se incluyen código privado, prompts, credenciales, datos de clientes ni trazas internas.
