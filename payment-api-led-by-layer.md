# Payment Processing — API-Led Connectivity (Split by Layer)

Three focused views of the same payment flow. Read them in order: channel → orchestration → systems of record.

---

## 1. Experience Layer — the channel contract

Owns authentication, throttling, request validation, and response shaping. It knows
*nothing* about which systems of record are involved.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Mobile/Web)
    participant ExpAPI as Payments Experience API
    participant IdP as Identity Provider
    participant ProcAPI as Payment Process API

    Customer->>ExpAPI: POST /v1/payments
    activate ExpAPI

    ExpAPI->>IdP: Introspect OAuth 2.0 token
    activate IdP
    IdP-->>ExpAPI: client_id + scopes
    deactivate IdP

    ExpAPI->>ExpAPI: Rate limit + JSON schema validation

    alt Invalid token / missing payments:write scope
        ExpAPI-->>Customer: 401 Unauthorized / 403 Forbidden
    else Valid request
        ExpAPI->>ProcAPI: Forward request (Idempotency-Key, X-Correlation-ID)
        activate ProcAPI
        ProcAPI-->>ExpAPI: Orchestration result
        deactivate ProcAPI

        alt Downstream failure
            ExpAPI-->>Customer: 502 / 504 (mapped, no internals leaked)
        else Success
            ExpAPI-->>Customer: 201 Created (paymentId, status, receipt link)
        end
    end

    deactivate ExpAPI
```

**Talks to:** only the Identity Provider and the Process API.
**Never talks to:** accounts, gateways, ledger.

---

## 2. Process Layer — orchestration and guarantees

Owns business rules, idempotency, sequencing, and compensation. This is the only layer
that knows the full transaction shape.

```mermaid
sequenceDiagram
    autonumber
    participant ExpAPI as Payments Experience API
    participant ProcAPI as Payment Process API
    participant AccAPI as Account System API
    participant GateAPI as Payment Gateway System API
    participant LedAPI as Ledger System API

    ExpAPI->>ProcAPI: POST /payments (Idempotency-Key, correlation-id)
    activate ProcAPI

    ProcAPI->>ProcAPI: Resolve idempotency key
    Note over ProcAPI: Replay of a known key<br/>returns the original result

    ProcAPI->>AccAPI: GET /accounts/{id}/balance
    activate AccAPI
    AccAPI-->>ProcAPI: balance, status
    deactivate AccAPI

    alt Insufficient funds / account blocked
        ProcAPI-->>ExpAPI: 422 Business validation error
    else Funds available
        ProcAPI->>GateAPI: POST /charges (authorize + capture)
        activate GateAPI
        GateAPI-->>ProcAPI: approved (txn ref)
        deactivate GateAPI

        alt Gateway declined
            ProcAPI->>ProcAPI: Mark FAILED, release reservation
            ProcAPI-->>ExpAPI: 402 Payment declined
        else Charge approved
            ProcAPI->>AccAPI: POST /accounts/{id}/debit
            activate AccAPI
            AccAPI-->>ProcAPI: debit posted
            deactivate AccAPI

            ProcAPI->>LedAPI: POST /journal-entries
            activate LedAPI
            LedAPI-->>ProcAPI: entry recorded
            deactivate LedAPI

            opt Ledger write fails
                ProcAPI->>GateAPI: POST /charges/{ref}/void
                Note over ProcAPI,GateAPI: Saga compensation —<br/>money is never left captured without a ledger entry
            end

            ProcAPI-)ProcAPI: Publish PaymentCompleted event
            ProcAPI-->>ExpAPI: 201 Created (paymentId, status=COMPLETED)
        end
    end

    deactivate ProcAPI
```

**Guarantees:** at-most-once charge per idempotency key, atomic debit + ledger entry,
compensation on partial failure.

---

## 3. System Layer — systems of record

Thin, single-purpose adapters over the underlying platforms. No business rules, no
cross-system calls: each API exposes exactly one system.

```mermaid
sequenceDiagram
    autonumber
    participant ProcAPI as Payment Process API
    participant AccAPI as Account System API
    participant Core as Core Banking / Account DB
    participant GateAPI as Payment Gateway System API
    participant PSP as Card Network / PSP
    participant LedAPI as Ledger System API
    participant Notify as Notification Service

    Note over ProcAPI,Notify: System APIs are called only by the Process API

    ProcAPI->>AccAPI: GET /accounts/{id}/balance
    activate AccAPI
    AccAPI->>Core: query balance
    Core-->>AccAPI: balance, status
    AccAPI-->>ProcAPI: normalised account view
    deactivate AccAPI

    ProcAPI->>GateAPI: POST /charges
    activate GateAPI
    GateAPI->>PSP: authorize + capture
    PSP-->>GateAPI: approval code
    GateAPI-->>ProcAPI: txn ref, status=APPROVED
    deactivate GateAPI

    ProcAPI->>LedAPI: POST /journal-entries
    activate LedAPI
    LedAPI-->>ProcAPI: entry id
    deactivate LedAPI

    ProcAPI-)Notify: PaymentCompleted event
    activate Notify
    Notify-->>Notify: email / push receipt
    deactivate Notify
```

**Design rules:** one API per system, contract-first, no orchestration here, all
`4xx/5xx` translated into the Process API's error model.

---

## Rendered exports

| Diagram | SVG | PNG |
| --- | --- | --- |
| Experience layer | `out/payment-api-led-by-layer-1.svg` | `out/payment-api-led-by-layer-1.png` |
| Process layer | `out/payment-api-led-by-layer-2.svg` | `out/payment-api-led-by-layer-2.png` |
| System layer | `out/payment-api-led-by-layer-3.svg` | `out/payment-api-led-by-layer-3.png` |

Regenerate all of them with:

```bash
node extract-mermaid.mjs payment-api-led-sequence.md payment-api-led-by-layer.md
for f in out/*.mmd; do
  base="$(basename "$f" .mmd)"
  npx @mermaid-js/mermaid-cli -i "$f" -o "out/$base.svg"
  npx @mermaid-js/mermaid-cli -i "$f" -o "out/$base.png" --size 1800 -s 2
done
```

## Why split this way

| Layer | Changes when… | Blast radius of change |
| --- | --- | --- |
| Experience | a new channel or UX contract appears | one channel |
| Process | business rules or sequencing change | whole transaction |
| System | a vendor/platform is swapped | one integration |

Keeping each layer's sequence diagram small makes it obvious where a change belongs —
and where it must not.
