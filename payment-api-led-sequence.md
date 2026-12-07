# Payment Processing — API-Led Connectivity

A sequence diagram for a card/account payment submitted by a client application,
routed through the three API-led connectivity layers:

| Layer | Responsibility |
| --- | --- |
| **Experience API** | Channel-facing contract, auth, rate limiting, response shaping |
| **Process API** | Orchestration, validation, idempotency, compensation |
| **System APIs** | Direct access to systems of record (accounts, payment gateway, ledger) |

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer (Mobile/Web)
    participant ExpAPI as Payments Experience API
    participant IdP as Identity Provider
    participant ProcAPI as Payment Process API
    participant AccAPI as Account System API
    participant GateAPI as Payment Gateway System API
    participant LedAPI as Ledger System API
    participant Notify as Notification Service

    Customer->>ExpAPI: POST /v1/payments (amount, currency, source, payee)
    activate ExpAPI

    ExpAPI->>IdP: Validate OAuth 2.0 access token & scopes
    activate IdP
    IdP-->>ExpAPI: Token valid (client_id, scopes)
    deactivate IdP

    ExpAPI->>ExpAPI: Apply rate limit & request schema validation

    alt Token invalid or scope missing
        ExpAPI-->>Customer: 401 / 403 Error
    else Authorized
        ExpAPI->>ProcAPI: POST /payments (Idempotency-Key, correlation-id)
        activate ProcAPI

        ProcAPI->>ProcAPI: Check idempotency key (replay cached result?)
        Note over ProcAPI: If key already processed,<br/>return original response

        ProcAPI->>AccAPI: GET /accounts/{id}/balance
        activate AccAPI
        AccAPI-->>ProcAPI: Balance & account status
        deactivate AccAPI

        alt Insufficient funds or account blocked
            ProcAPI-->>ExpAPI: 422 Business validation error
        else Funds available
            ProcAPI->>GateAPI: POST /charges (authorize & capture)
            activate GateAPI
            GateAPI-->>ProcAPI: Charge approved (txn ref)
            deactivate GateAPI

            alt Gateway declined / timeout
                ProcAPI->>ProcAPI: Mark payment FAILED, release reservation
                ProcAPI-->>ExpAPI: 402 Payment declined
            else Charge approved
                ProcAPI->>AccAPI: POST /accounts/{id}/debit
                activate AccAPI
                AccAPI-->>ProcAPI: Debit posted
                deactivate AccAPI

                ProcAPI->>LedAPI: POST /journal-entries (double-entry)
                activate LedAPI
                LedAPI-->>ProcAPI: Entry recorded
                deactivate LedAPI

                ProcAPI-)Notify: Publish PaymentCompleted event
                ProcAPI-->>ExpAPI: 201 Created (paymentId, status=COMPLETED)
            end
        end
        deactivate ProcAPI
    end

    ExpAPI-->>Customer: Response (paymentId, status, receipt link)
    deactivate ExpAPI
```

## Rendered exports

- `out/payment-api-led-sequence.svg`
- `out/payment-api-led-sequence.png`

Regenerate with:

```bash
node extract-mermaid.mjs payment-api-led-sequence.md
npx @mermaid-js/mermaid-cli -i out/payment-api-led-sequence.mmd -o out/payment-api-led-sequence.svg
```

## Notes on the flow

- **Correlation & idempotency** — the Experience API forwards an `Idempotency-Key` and
  `X-Correlation-ID`; the Process API guarantees at-most-once charging on retries.
- **Layering** — the Experience API never talks to a system of record directly, which
  keeps it reusable across mobile, web, and partner channels.
- **Compensation** — if the ledger write fails after the charge, the Process API voids
  the charge (saga/compensation) before returning an error.
- **Async side effects** — notifications are published as events so the synchronous
  response path stays fast.
