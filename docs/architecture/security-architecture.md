# Security architecture

TableKey has **two identities**: anonymous customers holding a device token, and staff
authenticated by Supabase Auth or a PIN session. The trust boundary sits at Supabase — the
customer's device is treated as hostile, and nothing security-relevant is decided on it.

```mermaid
flowchart TB
    subgraph Untrusted["Untrusted — customer device (anonymous)"]
        U1["anon key — no account"]
        U2["device token in localStorage"]
        U3["photographable table QR code"]
    end

    subgraph Trusted["Trusted — Supabase"]
        T1["staff JWT carries venue_id + role"]
        T2["RLS scopes every row to venue_id"]
        T3["money only via Postgres RPCs"]
        T4["presence gate before first order write"]
        T5["venue_secrets — owner / admin only"]
        T6["Edge Function secrets"]
    end

    subgraph Shared["Shared staff devices"]
        D1["PIN login → staff_sessions row"]
        D2["X-Staff-Token header on requests"]
        D3["device revocable from admin"]
    end

    Untrusted -->|"reaches only RLS-filtered data"| Trusted
    Shared -->|"scoped by role / station / table"| Trusted
```

## Threat → mitigation

| Threat | Mitigation |
| --- | --- |
| Remote ordering without being present | Browsing is public; ordering requires waiter approval + code entry |
| Photographed table QR code | Code is issued only after a waiter sees the guest in person |
| 4-digit code brute force | Session locks after `max_code_attempts` (default 5, configurable) |
| Request spam | `rate_limit_buckets` — per device, 2-minute window |
| Cross-venue data access | Row-level security scoped to `venue_id` on every table |
| Cross-session item manipulation | `session_id` validated server-side on all billing RPCs |
| Client-side total manipulation | All totals computed by the `compute_bill` RPC |
| Duplicate orders | Client `idempotency_key`, rejected server-side within a window |
| Card data exposure | Stripe hosted checkout — card details never touch TableKey servers |
| Provider secret exposure | `venue_secrets` + Edge Function secrets — never in the bundle |
| Stale session codes | Codes invalidated on close, timeout, or excessive failed attempts |
| Unauthorised session closure | `close_session_override` RPC requires manager approval for large write-offs |

## Identity helpers

- `auth_venue_id()` / `get_my_venue_id()` — resolve the caller's venue for RLS predicates.
- `auth_is_admin()` / `i_am_admin()` — gate owner/admin-only rows such as `venue_secrets`.
- PIN staff carry an `X-Staff-Token` header, injected by the Supabase client in
  `src/lib/supabase.ts`.
