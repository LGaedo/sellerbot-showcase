**Languages / Idiomas:** [English](#english) · [Español](#espanol)

<a name="english"></a>

# SellerBot: Conversational Commerce Pilot

SellerBot is a working pilot for small retailers. A shopper can find products, change quantities and confirm an order in a conversation. The language model interprets the request; the backend validates every change and decides what gets saved.

**Status:** End-to-end purchase flows have been tested in a local pilot with a real OpenAI model and a PostgreSQL test database. This is not a production deployment. This repository contains public documentation only; the implementation and prompts remain private.

## Architecture at a glance

```mermaid
flowchart LR
    C["Shopper"] --> O["FastAPI · conversation orchestrator"]
    O -->|"Message, current cart and pending choices"| P["Seller Planner · interprets and proposes"]
    P <-->|"Search tools"| T["Catalog and inventory"]
    P -->|"Proposed action"| V["Carrier and backend · validate commercial rules"]
    T --> D[("PostgreSQL")]
    V -->|"Read or write only as permitted"| D
    V --> R["Assemble response from verified data"]
    R -->|"When review is needed"| G["Guardian · checks the response"]
    G -->|"Accept or request correction"| O
    R -->|"When no review is needed"| O
    O -->|"Reply"| C
```

The Planner interprets the customer's intent. Guardian is a conditional reviewer, not a second checkout agent. Carrier is deterministic backend code, not a model. The backend owns the cart and is the only layer that can persist an order.

## How an order works

1. **Understand.** The Planner reads the message along with the current cart and any pending choices. It can look up products and propose a change without rebuilding the whole cart.
2. **Validate.** Backend code checks the product, pack size, quantity, price and stock against actual catalog data. It calculates totals rather than relying on the model to do the math.
3. **Confirm.** The backend saves an order only after explicit confirmation. Repeating a confirmation returns the same order instead of creating another.

## What I tested

- Changed one item in an existing cart without losing the other lines.
- Confirmed a purchase and checked that replaying the confirmation returned the same order ID, with a single order saved in PostgreSQL.
- Checked outcomes in the database as well as the chat; a convincing response alone is not proof that the order was saved correctly.

These are verified test scenarios, not a claim that every conversation is reliable. Ambiguous requests and recovery when the model misreads a turn are still being evaluated.

## Technical design

| Area | Tools and responsibilities |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Application backend | Python, FastAPI, Pydantic |
| Persistence and migrations | SQLAlchemy, Alembic |
| Agent runtime | OpenAI models and the OpenAI Agents SDK |
| Agent tools | Catalog search and stock lookup |
| Deterministic commerce logic | Product and pack validation, cart updates, pricing, totals and idempotent confirmation |
| Data | PostgreSQL for catalog, cart and orders |
| Local runtime | Docker |
| Testing | pytest, Vitest, React Testing Library, live-model conversation runs, targeted regression tests and PostgreSQL state checks |
| Development workflow | Git and GitHub pull requests, Codex and Claude Code for AI-assisted development, separate review and test verification |

The architecture separates the chat channel from the ordering flow. The pilot focuses on getting the sale right end to end; WhatsApp is not a requirement for the demonstrated purchase flow.

No private source code, prompts, credentials, customer data, or internal traces are included.

---

<a name="espanol"></a>

# SellerBot: piloto de comercio conversacional

SellerBot es un piloto funcional para pequeños comercios. Un cliente puede buscar productos, cambiar cantidades y confirmar un pedido en una conversación. El modelo interpreta lo que pide; el backend valida cada cambio y decide qué se guarda.

**Estado:** Probé recorridos de compra de punta a punta en un piloto local, con un modelo de OpenAI y una base PostgreSQL de pruebas. No es un despliegue en producción. Este repositorio solo contiene documentación pública; la implementación y los prompts son privados.

## Arquitectura

```mermaid
flowchart LR
    C["Cliente"] --> O["FastAPI · orquestador de la conversación"]
    O -->|"Mensaje, carrito y opciones pendientes"| P["Seller Planner · interpreta y propone"]
    P <-->|"Herramientas de búsqueda"| T["Catálogo e inventario"]
    P -->|"Acción propuesta"| V["Carrier y backend · validan reglas de venta"]
    T --> D[("PostgreSQL")]
    V -->|"Lectura o escritura según corresponda"| D
    V --> R["Prepara la respuesta con datos verificados"]
    R -->|"Si requiere revisión"| G["Guardian · revisa la respuesta"]
    G -->|"Aprueba o pide una corrección"| O
    R -->|"Si no requiere revisión"| O
    O -->|"Respuesta"| C
```

Seller Planner interpreta la intención del cliente. Guardian revisa la respuesta cuando corresponde; no es otro agente de compra. Carrier es código determinista del backend, no un modelo. El backend controla el carrito y es el único que puede guardar un pedido.

## Cómo funciona un pedido

1. **Interpretar.** Planner recibe el mensaje, el carrito actual y las opciones pendientes. Puede buscar productos y proponer un cambio sin reconstruir todo el carrito.
2. **Validar.** El backend comprueba producto, presentación, cantidad, precio y stock con los datos del catálogo. También calcula los totales, sin delegárselos al modelo.
3. **Confirmar.** El backend guarda el pedido solo después de una confirmación explícita. Si se repite la confirmación, devuelve el mismo pedido sin crear otro.

## Qué probé

- Cambiar un producto del carrito sin perder las demás líneas.
- Confirmar una compra y verificar que, al repetir la confirmación, se devolvió el mismo ID y quedó un solo pedido en PostgreSQL.
- Comprobar el resultado tanto en el chat como en la base de datos. Una respuesta convincente no demuestra que el pedido se guardó bien.

Son casos verificados, no una garantía para todas las conversaciones. Sigue en evaluación cómo maneja el bot las solicitudes ambiguas y cómo se recupera si interpreta mal un turno.

## Stack y herramientas

| Área | Herramientas y responsabilidades |
| --- | --- |
| Interfaz | React, TypeScript, Vite |
| Backend | Python, FastAPI, Pydantic |
| Persistencia y migraciones | SQLAlchemy, Alembic |
| Ejecución de agentes | Modelos de OpenAI y OpenAI Agents SDK |
| Herramientas del agente | Búsqueda en el catálogo y consulta de stock |
| Lógica comercial determinista | Validación de producto y presentación, cambios al carrito, precios, totales y confirmación sin duplicados |
| Datos | PostgreSQL para catálogo, carrito y pedidos |
| Entorno local | Docker |
| Pruebas | pytest, Vitest, React Testing Library, conversaciones con un modelo real, regresiones y comprobaciones en PostgreSQL |
| Flujo de desarrollo | Git y pull requests de GitHub, Codex y Claude Code para desarrollo asistido por IA, revisión separada y verificación de pruebas |

La arquitectura separa el canal de chat del flujo de compra. El piloto se enfoca en completar bien una venta de punta a punta; el recorrido demostrado no depende de WhatsApp.

No se incluyen código privado, prompts, credenciales, datos de clientes ni trazas internas.
