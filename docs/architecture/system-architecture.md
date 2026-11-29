# System architecture

TableKey is a **single React SPA** on top of a **Supabase** backend (Postgres + Realtime +
Auth). Four role-specific surfaces ship in one bundle; route guards decide who sees what.
Every rule that touches money or order state is enforced server-side by Postgres RPCs behind
row-level security — the client never computes a bill and never decides whether an order is
allowed.

```mermaid
flowchart TB
    subgraph Clients["Client surfaces — one React SPA"]
        C1["Customer table page<br/>/:venueSlug/t/:tableSlug (anonymous)"]
        C2["Waiter panel<br/>/waiter"]
        C3["Kitchen display<br/>/kitchen"]
        C4["Admin dashboard<br/>/admin/:section"]
    end

    subgraph SPA["React 18 · TypeScript · Vite · Tailwind · Zustand · React Router"]
        STORES["stores<br/>authStore (Auth + PIN) · cartStore (localStorage)"]
        HOOKS["hooks<br/>useRealtime · useOrders · useRequests<br/>useTables · useSessionTimeouts · useOnlineStatus"]
        MODULES["lib/api<br/>billing · orders · payments · menu · tables<br/>staff · requests · sessions · planning · audit"]
    end

    subgraph Backend["Supabase — trusted backend"]
        AUTH["Auth<br/>email + password JWT<br/>claims: venue_id · role"]
        PG[("Postgres + RLS<br/>every row scoped by venue_id<br/>money computed by RPCs")]
        REALTIME["Realtime<br/>restaurant_tables · table_sessions · table_requests<br/>orders · order_items · payments_v2 · session_devices"]
        EDGE["Edge Functions<br/>stripe-checkout · mpesa-stk · payment-webhook"]
        SECRETS["venue_secrets<br/>M-Pesa / Stripe keys (owner / admin only)"]
    end

    SENTRY["Sentry<br/>client error monitoring"]
    STRIPE["Stripe<br/>hosted card checkout"]
    MPESA["Safaricom Daraja<br/>M-Pesa STK push"]

    C1 --> STORES
    C2 --> STORES
    C3 --> STORES
    C4 --> STORES
    STORES --> HOOKS
    HOOKS --> MODULES
    MODULES -->|"supabase-js<br/>PostgREST + RPC + Realtime"| PG
    MODULES --> REALTIME
    MODULES -->|"sign in / PIN"| AUTH
    AUTH -.->|"JWT: venue_id · role"| PG
    SECRETS --> EDGE
    EDGE --> STRIPE
    EDGE --> MPESA
    MODULES -.->|"30s polling fallback<br/>PIN sessions"| PG
    MODULES -.->|"errors tagged by staff"| SENTRY
```

## Surfaces and roles

| Surface | Route | Access |
| --- | --- | --- |
| Customer table page | `/:venueSlug/t/:tableSlug` | anonymous (device token) |
| Staff email login | `/login` | Supabase Auth |
| PIN login | `/pin-login` | shared devices (`staff_sessions`) |
| Waiter panel | `/waiter` | `waiter · manager · admin · owner` |
| Kitchen display | `/kitchen` | `kitchen · manager · admin · owner` |
| Admin dashboard | `/admin/:section` | `admin · owner` |

## Client layers

| Layer | Location | Responsibility |
| --- | --- | --- |
| Stores | `src/stores/` | `authStore` (Supabase Auth + PIN session + Sentry tagging), `cartStore` (cart persisted to `localStorage`). |
| Hooks | `src/hooks/` | Realtime subscriptions with polling fallback, order/request/table/help queries, session timeouts, online status. |
| API modules | `src/lib/api/` | Thin typed wrappers over PostgREST, RPCs and Edge Functions, split by domain. |
| Utilities | `src/lib/` | Supabase client (injects the `X-Staff-Token` header), device token helpers, Sentry helpers, formatting. |

## Backend and services

- **Auth** — staff sign in with email + password; the JWT carries `venue_id` and `role`.
  Shared devices use PIN login, which creates a `staff_sessions` row and a device token.
- **Postgres + RLS** — `auth_venue_id()` / `get_my_venue_id()` resolve the caller's venue, and
  every table is scoped to it. Billing and workflow state are Postgres RPCs
  (`compute_bill`, `confirm_payment`, `void_item`, `comp_item`, …).
- **Realtime** — `orders`, `order_items`, `table_sessions`, `table_requests`, `payments_v2`,
  `restaurant_tables` and `session_devices` stream changes to every surface.
- **Edge Functions** — `stripe-checkout`, `mpesa-stk` and `payment-webhook` hold provider
  secrets and never expose them to the bundle.

## Boundaries and constraints

- **Payments** — Stripe and M-Pesa Edge Functions are scaffolded; cash is fully implemented.
- **Polling fallback** — PIN sessions fall back to 30-second polling when a Realtime JWT is
  unavailable.
- **No background workers** — idle-session cleanup runs via `pg_cron` (`close_idle_sessions`)
  or a client-side fallback.
