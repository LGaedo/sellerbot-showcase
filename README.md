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
