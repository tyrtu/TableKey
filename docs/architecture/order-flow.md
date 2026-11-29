# Presence-first order flow

Browsing is anonymous, but **ordering requires a waiter to confirm the guest in person** and
issue a one-time code. This gate — enforced server-side before the first order write — is what
stops the ordering system being abused remotely.

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer app<br/>(anonymous, device token)
    participant W as Waiter app<br/>(staff JWT)
    participant K as Kitchen display<br/>(PIN session)
    participant S as Supabase<br/>Postgres · RLS · Realtime

    C->>S: Read menu (public, anon key)
    C->>S: Insert table_request (rate-limited per device)
    S-->>W: Realtime: pending request
    W->>S: Approve in person → open session, issue code
    S-->>C: 4-digit session code
    C->>S: Submit code → session_devices row (locks after N failures)
    C->>S: Place order (idempotency_key + presence gate)
    S-->>K: Realtime: new order
    K->>S: new → preparing → ready → served
    S-->>C: Realtime status update
    W->>S: compute_bill RPC (server-side totals)
    W->>S: Payment — cash · Stripe · M-Pesa
    S-->>W: confirm_payment → session settled & closed
```

## Steps

| # | Actor | Action | Guard |
| --- | --- | --- | --- |
| 1 | Customer | Read the menu | public — no account needed |
| 2 | Customer | Request to order | rate-limited per device |
| 3 | Waiter | Approve in person | opens the session and issues a code |
| 4 | Customer | Enter the 4-digit code | session locks after `max_code_attempts` |
| 5 | Customer | Place the order | `idempotency_key` + presence gate |
| 6 | Kitchen | Advance the line | `new → preparing → ready → served` |
| 7 | Waiter | Compute the bill | `compute_bill` RPC — client totals never trusted |
| 8 | Waiter | Record payment | cash, Stripe checkout, or M-Pesa STK |
| 9 | Supabase | Settle and close | `confirm_payment` RPC |

## Why it looks like this

- **Presence gate** — `presence_confirmed_until` on the session must be in the future before a
  customer order write is accepted (migrations `018`–`019`).
- **Server-side money** — `compute_bill`, `record_cash_payment`, `void_item`, `comp_item` and
  `close_session_override` are Postgres RPCs.
- **Realtime + polling fallback** — `useRealtime` subscribes for auth sessions and polls every
  30 seconds for PIN sessions where the Realtime JWT is unavailable.
