# Database ERD

The diagram mirrors the actual schema in `src/types/database.ts` and the migrations under
`supabase/migrations/`. **Every table carries `venue_id`**, and row-level security scopes each
row to the signed-in staff member's venue. Payment credentials live in `venue_secrets`, kept
separate from `venues` since migration `012`.

```mermaid
erDiagram
    venues ||--|| venue_secrets : "has"
    venues ||--o{ staff : "employs"
    venues ||--o{ sections : "groups"
    venues ||--o{ restaurant_tables : "has"
    venues ||--o{ menu_categories : "has"
    venues ||--o{ kitchen_stations : "has"
    venues ||--o{ paired_devices : "pairs"

    staff ||--o{ staff_sessions : "opens"
    staff ||--o{ staff_table_assignments : "assigned"
    staff ||--o{ staff_station_assignments : "works"

    restaurant_tables ||--o{ table_sessions : "opens"
    table_sessions ||--o{ session_devices : "authorises"
    table_sessions ||--o{ table_requests : "records"
    table_sessions ||--o{ help_requests : "raises"
    table_sessions ||--o{ orders : "contains"
    table_sessions ||--o{ payments_v2 : "settled_by"

    menu_categories ||--o{ menu_items : "contains"
    menu_items ||--o{ item_options : "offers"
    item_options ||--o{ item_option_choices : "lists"

    orders ||--o{ order_items : "contains"
    menu_items ||--o{ order_items : "ordered_as"
    payments_v2 ||--o{ payment_items : "covers"
    order_items ||--o{ payment_items : "paid_by"
    payments_v2 ||--o{ receipts : "issues"

    venues {
        uuid id PK
        string name
        string slug UK
        string currency
        string timezone
        string payment_mode "pay_at_end | pay_per_order | hybrid"
        numeric tax_rate
        numeric service_charge_rate
        int code_length
        int session_timeout_min
        int max_code_attempts
        int rate_limit_requests
    }

    venue_secrets {
        uuid venue_id PK
        string mpesa_shortcode
        string mpesa_passkey
        string mpesa_consumer_key
        string mpesa_consumer_secret
        string stripe_secret_key
        string webhook_secret
    }

    staff {
        uuid id PK
        uuid venue_id FK
        uuid user_id
        string email
        string name
        enum role "waiter | kitchen | admin | owner | manager"
        bool active
        bool on_duty
        string pin_hash
        int pin_attempts
    }

    staff_sessions {
        uuid id PK
        uuid staff_id FK
        string device_token
        datetime last_seen
    }

    paired_devices {
        uuid id PK
        uuid venue_id FK
        string device_token
        string pairing_code
        bool locked
    }

    restaurant_tables {
        uuid id PK
        uuid venue_id FK
        string table_number
        string table_slug
        enum status "idle | active | awaiting_payment | closed | ..."
        string qr_token
    }

    table_sessions {
        uuid id PK
        uuid table_id FK
        string current_code
        int code_attempts
        bool code_locked
        datetime presence_confirmed_until
        bool is_active
    }

    session_devices {
        uuid id PK
        uuid session_id FK
        string device_token
        bool is_active
    }

    table_requests {
        uuid id PK
        uuid table_id FK
        uuid session_id FK
        string device_token
        enum status "pending | approved | denied | expired"
    }

    help_requests {
        uuid id PK
        uuid session_id FK
        enum request_type "call_waiter | ask_for_bill | ..."
        enum status "open | acknowledged | resolved | cancelled"
    }

    menu_categories {
        uuid id PK
        uuid venue_id FK
        string name
        int sort_order
        bool active
    }

    menu_items {
        uuid id PK
        uuid category_id FK
        string name
        numeric price
        bool available
        string_array allergens
        int prep_time_min
    }

    item_options {
        uuid id PK
        uuid item_id FK
        string group_name
        bool required
        int min_selections
        int max_selections
    }

    item_option_choices {
        uuid id PK
        uuid option_id FK
        string label
        numeric price_delta
    }

    orders {
        uuid id PK
        uuid session_id FK
        string order_number
        enum status "new | preparing | ready | served | cancelled | ..."
        enum source "customer | waiter"
        numeric subtotal
        string idempotency_key UK
    }

    order_items {
        uuid id PK
        uuid order_id FK
        uuid item_id FK
        string item_name
        numeric line_total
        int quantity
        enum payment_status "unpaid | reserved | paid | voided | comped"
        enum line_status "new | preparing | ready | served | voided"
        bool allergy_flag
    }

    payments_v2 {
        uuid id PK
        uuid session_id FK
        enum method "mpesa | card | cash"
        enum state "pending | processing | succeeded | failed | ..."
        numeric total
        string provider_ref
        string idempotency_key UK
    }

    payment_items {
        uuid id PK
        uuid payment_id FK
        uuid order_item_id FK
        numeric amount
    }

    receipts {
        uuid id PK
        uuid payment_id FK
        string receipt_number
        json data
    }

    kitchen_stations {
        uuid id PK
        uuid venue_id FK
        string name
        int target_prep_min
        bool active
    }
```

## Relationships at a glance

- A **venue** owns staff, tables, menu, sections, stations and paired devices.
- A **table** opens a **session**; a session authorises **session_devices** (one per customer
  device), collects **table_requests** and **help_requests**, and holds **orders**.
- Each **order** contains **order_items**; items are settled by **payment_items**, grouped
  under a **payments_v2** row that issues a **receipt**.
- A **menu_item** can be ordered many times (**order_items**) and offers many
  **item_options**, each with **item_option_choices**.

## Supporting tables

`audit_log`, `rate_limit_buckets`, `order_number_seq`, `session_close_overrides`,
`item_reservations`, `staff_table_assignments`, `staff_station_assignments`, `sales_targets`,
`expenses`, `item_costs`.
