# Data Model

## Overview

### Model Summary

This platform is a multi-tenant WhatsApp-based restaurant ordering system. Each restaurant (tenant) operates independently with its own menu catalog, customer base, orders, and payment records. The domain is split across six modules — Tenants, Identity, Catalog, Orders, WhatsApp, and Payments — each owning its data through a dedicated EF Core DbContext backed by PostgreSQL. Multi-tenancy is achieved via a shared database with a `tenant_id` column on all tenant-scoped entities. Cross-module references use ID-only foreign keys (no navigation properties across module boundaries).

### Key Modeling Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary key strategy | UUIDs | No sequential ID leaks; safe for distributed generation; no enumeration attacks |
| Soft vs hard deletes | Soft deletes with nullable `deleted_at` | Audit trail and recoverability for key entities (Tenant, User, Category, MenuItem) |
| Multi-tenancy approach | Shared DB with `tenant_id` column | Simpler infrastructure; sufficient isolation at application layer |
| Timestamp handling | `timestamptz`, always UTC | Timezone consistency across all modules and clients |
| Cross-module references | Foreign IDs only, no navigation properties | Enforces module autonomy; modules can be extracted independently |
| Denormalization in OrderItem | `menu_item_name` and `menu_item_price` copied at order time | Order history must survive menu changes and price updates |

---

## Module Ownership

> *Every entity belongs to exactly one module. Cross-module references use IDs only — no shared tables, no cross-module foreign keys at the ORM level.*

| Module | Entities Owned | DbContext |
|--------|---------------|-----------|
| Tenants | Tenant | TenantsDbContext |
| Identity | User, RefreshToken | IdentityDbContext |
| Catalog | Category, MenuItem | CatalogDbContext |
| Orders | Order, OrderItem | OrdersDbContext |
| WhatsApp | Customer, WhatsAppMessage | WhatsAppDbContext |
| Payments | Payment | PaymentsDbContext |

---

## Entity Definitions

### Tenant

> *Module: Tenants — The restaurant. Represents a single tenant in the multi-tenant platform.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| name | string(200) | Required | Restaurant display name |
| slug | string(100) | Required, Unique | URL-safe identifier (e.g., `pizzaria-do-ze`) |
| phone_number | string(20) | Required | WhatsApp Business phone number |
| whatsapp_phone_number_id | string(50) | Required | Meta's Phone Number ID for the WhatsApp Business API |
| bsuid_prefix | string(50) | Required | Prefix used for Business Scoped User ID identification |
| asaas_sub_account_id | string(100) | Optional | Asaas payment sub-account identifier |
| address | string(500) | Optional | Restaurant street address |
| city | string(100) | Optional | City |
| state | string(2) | Optional | State (UF code) |
| postal_code | string(10) | Optional | Postal code (CEP) |
| delivery_fee | decimal(10,2) | Required, Default: 0 | Delivery fee charged per order |
| min_order_value | decimal(10,2) | Required, Default: 0 | Minimum order subtotal to accept an order |
| estimated_delivery_minutes | int | Required, Default: 45 | Default estimated delivery time in minutes |
| is_active | bool | Required, Default: true | Whether the tenant is active on the platform |
| is_open | bool | Required, Default: false | Whether the restaurant is currently accepting orders |
| logo_url | string(500) | Optional | URL to the restaurant logo image |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |
| deleted_at | timestamptz | Optional | Soft delete marker |

**Indexes:**
- Unique index on `slug`

**Business Rules:**
- `slug` must be globally unique and URL-safe (lowercase alphanumeric + hyphens)
- `is_open` can be toggled by the restaurant owner to pause/resume order intake
- `delivery_fee` and `min_order_value` are applied to all orders for this tenant

---

### User

> *Module: Identity — Dashboard users who manage the restaurant (owners, managers, staff).*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this user belongs to |
| email | string(254) | Required, Unique | Login email address |
| password_hash | string(500) | Required | Hashed password (bcrypt/argon2) |
| full_name | string(200) | Required | User's full display name |
| role | enum: UserRole | Required | Access level: Owner, Manager, or Staff |
| is_active | bool | Required, Default: true | Whether the user can log in |
| last_login_at | timestamptz | Optional | Timestamp of the last successful login |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |
| deleted_at | timestamptz | Optional | Soft delete marker |

**Indexes:**
- Unique index on `email`

**Business Rules:**
- Each user belongs to exactly one tenant
- `email` must be globally unique across all tenants
- Deactivated users (`is_active = false`) cannot authenticate

---

### RefreshToken

> *Module: Identity — JWT refresh tokens for session management.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| user_id | UUID | Required, FK → User | The user this token belongs to |
| token | string(500) | Required, Unique | The refresh token value |
| expires_at | timestamptz | Required | When the token expires |
| revoked_at | timestamptz | Optional | When the token was revoked (null if still valid) |
| created_at | timestamptz | Required, Auto | Record creation timestamp |

**Indexes:**
- Unique index on `token`

**Business Rules:**
- A token is valid only if `revoked_at` is null and `expires_at` is in the future
- Revoking a token sets `revoked_at` to the current timestamp
- No `updated_at` or `deleted_at` — tokens are immutable once created (only revokable)

---

### Category

> *Module: Catalog — Menu categories used to organize menu items (e.g., "Pizzas", "Drinks").*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this category belongs to |
| name | string(100) | Required | Category display name |
| description | string(500) | Optional | Short description of the category |
| sort_order | int | Required, Default: 0 | Display order within the menu |
| is_active | bool | Required, Default: true | Whether this category is visible in the menu |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |
| deleted_at | timestamptz | Optional | Soft delete marker |

**Indexes:**
- (none beyond PK — category names are not required to be unique)

**Business Rules:**
- Categories are scoped to a tenant; names should be unique within a tenant but this is enforced at the application level
- Deactivating a category hides it and its items from the WhatsApp menu flow
- `sort_order` determines the display sequence; lower values appear first

---

### MenuItem

> *Module: Catalog — Individual items on the restaurant's menu.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this item belongs to |
| category_id | UUID | Required, FK → Category | The category this item is listed under |
| name | string(200) | Required | Item display name |
| description | string(1000) | Optional | Detailed description of the item |
| price | decimal(10,2) | Required | Current price of the item |
| image_url | string(500) | Optional | URL to the item image |
| is_available | bool | Required, Default: true | Whether the item can be ordered right now |
| sort_order | int | Required, Default: 0 | Display order within the category |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |
| deleted_at | timestamptz | Optional | Soft delete marker |

**Indexes:**
- (none beyond PK and FK — queries are scoped by tenant_id + category_id)

**Business Rules:**
- `price` must be greater than zero
- `is_available` allows temporarily hiding items without deleting them (e.g., out of stock)
- Deleting a category cascades soft-delete to its menu items

---

### Order

> *Module: Orders — A customer order placed via WhatsApp.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this order was placed at |
| customer_id | UUID | Required, Cross-module ID → Customer | The customer who placed the order |
| order_number | int | Required | Sequential order number per tenant (displayed to restaurant) |
| status | enum: OrderStatus | Required, Default: Pending | Current status of the order |
| subtotal | decimal(10,2) | Required | Sum of all order item subtotals |
| delivery_fee | decimal(10,2) | Required | Delivery fee at the time of order |
| total | decimal(10,2) | Required | subtotal + delivery_fee |
| payment_method | enum: PaymentMethod | Required | How the customer chose to pay |
| payment_status | enum: PaymentStatus | Required, Default: Pending | Current payment status |
| delivery_address | string(500) | Required | Customer's delivery address |
| delivery_address_complement | string(200) | Optional | Apartment, block, reference point |
| delivery_notes | string(500) | Optional | Special delivery instructions |
| estimated_delivery_at | timestamptz | Optional | Estimated delivery time |
| created_at | timestamptz | Required, Auto | Record creation timestamp (order placed at) |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |

**Indexes:**
- Unique composite index on `(tenant_id, order_number)`

**Business Rules:**
- `order_number` is sequential within each tenant (e.g., tenant A has #1, #2, #3; tenant B has its own #1, #2, #3)
- `total` must equal `subtotal + delivery_fee`
- `subtotal` must be >= the tenant's `min_order_value`
- No `deleted_at` — orders are never soft-deleted; they can be cancelled via status transition
- Status transitions follow a defined state machine (see OrderStatus enum)

---

### OrderItem

> *Module: Orders — A line item within an order, representing a specific quantity of a menu item.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| order_id | UUID | Required, FK → Order | The order this item belongs to |
| menu_item_id | UUID | Required, Cross-module ID → MenuItem | Reference to the catalog item (snapshot, not live) |
| menu_item_name | string(200) | Required | Denormalized: item name at time of order |
| menu_item_price | decimal(10,2) | Required | Denormalized: item unit price at time of order |
| quantity | int | Required | Number of units ordered |
| subtotal | decimal(10,2) | Required | menu_item_price * quantity |
| created_at | timestamptz | Required, Auto | Record creation timestamp |

**Indexes:**
- (none beyond PK and FK)

**Business Rules:**
- `quantity` must be >= 1
- `subtotal` must equal `menu_item_price * quantity`
- `menu_item_name` and `menu_item_price` are captured at order time and do not change if the catalog is updated
- No `updated_at` or `deleted_at` — order items are immutable once created

---

### Customer

> *Module: WhatsApp — End consumers identified via WhatsApp interactions.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this customer interacts with |
| bsuid | string(100) | Required | Business Scoped User ID from WhatsApp (unique per tenant) |
| phone_number | string(20) | Optional | Customer's phone number (may be hidden by WhatsApp privacy settings) |
| name | string(200) | Optional | Customer's display name from WhatsApp profile |
| cpf | string(14) | Optional | Brazilian CPF, collected at payment time |
| last_delivery_address | string(500) | Optional | Last used delivery address (for convenience) |
| last_delivery_address_complement | string(200) | Optional | Last used address complement |
| last_interaction_at | timestamptz | Optional | Timestamp of the most recent WhatsApp interaction |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |

**Indexes:**
- Unique composite index on `(tenant_id, bsuid)`

**Business Rules:**
- A customer is uniquely identified by the combination of `tenant_id` + `bsuid`
- The same physical person interacting with two different restaurants creates two separate Customer records
- `phone_number` may be null due to WhatsApp privacy settings
- `cpf` is collected only when needed for payment processing
- No `deleted_at` — customer records are retained for order history

---

### WhatsAppMessage

> *Module: WhatsApp — Log of all WhatsApp messages exchanged between the platform and customers.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this message relates to |
| customer_id | UUID | Required, FK → Customer | The customer who sent or received this message |
| wamid | string(200) | Required, Unique | WhatsApp Message ID from the Meta API |
| direction | enum: MessageDirection | Required | Whether the message is inbound or outbound |
| message_type | enum: MessageType | Required | The type of message (text, flow, interactive, image) |
| content_summary | text | Optional | Truncated content for logging purposes (not full message body) |
| flow_name | string(100) | Optional | Name of the WhatsApp Flow (if message_type is Flow) |
| status | enum: MessageStatus | Required, Default: Sent | Delivery status of the message |
| created_at | timestamptz | Required, Auto | Record creation timestamp |

**Indexes:**
- Unique index on `wamid`

**Business Rules:**
- `wamid` is the unique identifier assigned by Meta's WhatsApp Business API
- `content_summary` should be truncated to avoid storing large payloads (e.g., max 500 chars)
- `flow_name` is only populated for Flow-type messages
- `status` applies primarily to outbound messages (inbound messages are always Delivered)
- No `updated_at` or `deleted_at` — messages are append-only; only `status` may be updated via webhook callbacks

---

### Payment

> *Module: Payments — Payment records linked to orders, processed via Asaas.*

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK | Primary key |
| tenant_id | UUID | Required, Cross-module ID → Tenant | The restaurant this payment belongs to |
| order_id | UUID | Required, Cross-module ID → Order | The order this payment is for |
| asaas_payment_id | string(100) | Required, Unique | Asaas payment gateway identifier |
| method | enum: PaymentMethod | Required | Payment method used |
| status | enum: PaymentStatus | Required, Default: Pending | Current payment status |
| amount | decimal(10,2) | Required | Payment amount |
| pix_qr_code | text | Optional | Pix QR code image data (base64 or URL) |
| pix_copy_paste | text | Optional | Pix copy-and-paste code |
| credit_card_last_four | string(4) | Optional | Last four digits of the credit card used |
| paid_at | timestamptz | Optional | When the payment was confirmed |
| created_at | timestamptz | Required, Auto | Record creation timestamp |
| updated_at | timestamptz | Required, Auto | Last modification timestamp |

**Indexes:**
- Unique index on `asaas_payment_id`

**Business Rules:**
- Each order has at most one payment record
- `pix_qr_code` and `pix_copy_paste` are only populated when `method` is Pix
- `credit_card_last_four` is only populated when `method` is CreditCard
- `paid_at` is set when `status` transitions to Confirmed
- `amount` must match the related order's `total`
- No `deleted_at` — payment records are never deleted

---

## Relationships

### One-to-Many

| Parent Entity | Child Entity | Foreign Key | Cascade Behavior |
|---------------|-------------|-------------|-----------------|
| Tenant | Category | `tenant_id` on Category | Restrict (tenant deletion blocked if categories exist) |
| Tenant | MenuItem | `tenant_id` on MenuItem | Restrict |
| Category | MenuItem | `category_id` on MenuItem | Cascade delete (deleting a category deletes its items) |
| Tenant | Order | `tenant_id` on Order | Restrict |
| Order | OrderItem | `order_id` on OrderItem | Cascade delete (deleting an order deletes its items) |
| Tenant | Customer | `tenant_id` on Customer | Restrict |
| Customer | WhatsAppMessage | `customer_id` on WhatsAppMessage | Restrict (customer deletion blocked if messages exist) |
| Customer | Order | `customer_id` on Order | Restrict (customer deletion blocked if orders exist) |
| User | RefreshToken | `user_id` on RefreshToken | Cascade delete (deleting a user deletes its tokens) |

### Cross-Module References

> *These are ID-only references — no EF Core navigation properties, no database-level foreign keys across module boundaries.*

| Source Entity (Module) | Target Entity (Module) | Field | Purpose |
|----------------------|----------------------|-------|---------|
| User (Identity) | Tenant (Tenants) | `tenant_id` | Associates a dashboard user with their restaurant |
| Category (Catalog) | Tenant (Tenants) | `tenant_id` | Scopes categories to a restaurant |
| MenuItem (Catalog) | Tenant (Tenants) | `tenant_id` | Scopes menu items to a restaurant |
| Order (Orders) | Tenant (Tenants) | `tenant_id` | Scopes orders to a restaurant |
| Order (Orders) | Customer (WhatsApp) | `customer_id` | Links an order to the customer who placed it |
| OrderItem (Orders) | MenuItem (Catalog) | `menu_item_id` | References the catalog item (denormalized fields used at runtime) |
| Customer (WhatsApp) | Tenant (Tenants) | `tenant_id` | Scopes customers to a restaurant |
| WhatsAppMessage (WhatsApp) | Tenant (Tenants) | `tenant_id` | Scopes messages to a restaurant |
| Payment (Payments) | Tenant (Tenants) | `tenant_id` | Scopes payments to a restaurant |
| Payment (Payments) | Order (Orders) | `order_id` | Links a payment to its order |

---

## Enums

### UserRole

> *Used by: User.role*

| Value | Description |
|-------|-------------|
| Owner | Restaurant owner — full access to all settings and data |
| Manager | Restaurant manager — can manage menu, orders, and view reports |
| Staff | Restaurant staff — can view and manage orders only |

### OrderStatus

> *Used by: Order.status*

| Value | Description |
|-------|-------------|
| Pending | Order placed, awaiting restaurant confirmation |
| Confirmed | Restaurant accepted the order |
| Preparing | Order is being prepared in the kitchen |
| OutForDelivery | Order is out for delivery |
| Delivered | Order has been delivered to the customer |
| Cancelled | Order was cancelled (by restaurant or customer) |

**State transitions:**
- Pending → Confirmed, Cancelled
- Confirmed → Preparing, Cancelled
- Preparing → OutForDelivery, Cancelled
- OutForDelivery → Delivered
- Delivered → (terminal)
- Cancelled → (terminal)

### PaymentMethod

> *Used by: Order.payment_method, Payment.method*

| Value | Description |
|-------|-------------|
| Pix | Instant payment via Pix (Brazilian payment system) |
| CreditCard | Credit card payment processed via Asaas |
| OnDelivery | Cash or card payment on delivery (not processed online) |

### PaymentStatus

> *Used by: Order.payment_status, Payment.status*

| Value | Description |
|-------|-------------|
| Pending | Payment created but not yet completed |
| Confirmed | Payment received and confirmed |
| Overdue | Payment deadline passed without confirmation |
| Refunded | Payment was refunded to the customer |
| Failed | Payment attempt failed |

### MessageDirection

> *Used by: WhatsAppMessage.direction*

| Value | Description |
|-------|-------------|
| Inbound | Message received from the customer |
| Outbound | Message sent to the customer by the platform |

### MessageType

> *Used by: WhatsAppMessage.message_type*

| Value | Description |
|-------|-------------|
| Text | Plain text message |
| Flow | WhatsApp Flow interaction (structured form) |
| Interactive | Interactive message (buttons, lists) |
| Image | Image message |

### MessageStatus

> *Used by: WhatsAppMessage.status*

| Value | Description |
|-------|-------------|
| Sent | Message sent to WhatsApp servers |
| Delivered | Message delivered to the customer's device |
| Read | Message read by the customer |
| Failed | Message delivery failed |

---

## Database Conventions

| Convention | Rule | Example |
|------------|------|---------|
| Table naming | snake_case, plural | `menu_items`, `order_items`, `refresh_tokens` |
| Column naming | snake_case | `delivery_fee`, `created_at`, `phone_number` |
| Primary keys | UUID, column named `id` | `id UUID PK` |
| Timestamps | `timestamptz`, always present | `created_at`, `updated_at` |
| Soft deletes | Nullable `deleted_at` on applicable entities | `deleted_at TIMESTAMPTZ NULL` |
| Decimals | `decimal(10,2)` for monetary values | `price DECIMAL(10,2)` |
| Booleans | `bool` with explicit defaults | `is_active BOOL DEFAULT true` |
| Enums | Stored as strings in PostgreSQL | `status VARCHAR(50)` |

**Table name mapping:**

| Entity | Table Name |
|--------|-----------|
| Tenant | `tenants` |
| User | `users` |
| RefreshToken | `refresh_tokens` |
| Category | `categories` |
| MenuItem | `menu_items` |
| Order | `orders` |
| OrderItem | `order_items` |
| Customer | `customers` |
| WhatsAppMessage | `whatsapp_messages` |
| Payment | `payments` |

---

## Entity-Relationship Diagram

```
TENANTS MODULE                    IDENTITY MODULE
┌──────────────────┐              ┌──────────────────┐
│     Tenant       │◄─ ─ ─ ─ ─ ─ │      User        │
│                  │   tenant_id  │                  │
│  - slug (UQ)     │  (cross-mod) │  - email (UQ)    │
│  - is_open       │              │  - role          │
│  - delivery_fee  │              └────────┬─────────┘
└──────┬───────────┘                       │ 1:N
       │                           ┌───────┴─────────┐
       │                           │  RefreshToken    │
       │                           │  - token (UQ)    │
       │                           └─────────────────┘
       │
       │  tenant_id (cross-module, on all entities below)
       │
       ├──────────────────────────────────────────┐
       │                                          │
       ▼ CATALOG MODULE                           ▼ WHATSAPP MODULE
┌──────────────────┐                    ┌──────────────────┐
│    Category      │                    │    Customer      │
│                  │                    │                  │
│  - sort_order    │                    │  - bsuid (UQ*)   │
│  - is_active     │                    │  - cpf           │
└────────┬─────────┘                    └────────┬─────────┘
         │ 1:N (cascade)                         │ 1:N
┌────────┴─────────┐                    ┌────────┴─────────┐
│    MenuItem      │                    │ WhatsAppMessage   │
│                  │                    │                  │
│  - price         │◄─ ─ ─ ─ ─ ─ ┐    │  - wamid (UQ)    │
│  - is_available  │              │    │  - direction      │
└──────────────────┘              │    └──────────────────┘
                                  │
       ORDERS MODULE              │
┌──────────────────┐              │
│     Order        │◄─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
│                  │              │             │
│  - order_number  │              │             │
│  - status        │              │             │
│  - total         │              │             │
└────────┬─────────┘              │             │
         │ 1:N (cascade)         │             │
┌────────┴─────────┐             │             │
│   OrderItem      │─ ─ ─ ─ ─ ─ ┘             │
│                  │  menu_item_id             │
│  - quantity      │  (cross-module)           │
│  - subtotal      │                           │
└──────────────────┘                           │
                                               │
       PAYMENTS MODULE                         │
┌──────────────────┐                           │
│    Payment       │─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘
│                  │  order_id (cross-module)
│  - asaas_id (UQ) │
│  - method        │
│  - status        │
└──────────────────┘

Legend:
  ──────►  Same-module FK (navigation property)
  ─ ─ ─►  Cross-module ID reference (no navigation property)
  (UQ)     Unique index
  (UQ*)    Unique composite (tenant_id + bsuid)
```

---

## AI Task Generation Notes

When generating tasks from this document:

1. **Module boundaries**: Every data-access task must target the correct module's DbContext — never query across module boundaries with direct DB access
2. **Field completeness**: Generated entity classes must include all fields defined here with correct types and constraints
3. **Relationship integrity**: Ensure cascade behaviors and cross-module ID-only references are respected in migrations
4. **Enum consistency**: Use the enum values defined here — do not invent new values without updating this document
5. **Index awareness**: Include index creation in migration tasks for fields marked with unique/composite indexes
6. **Naming conventions**: Table and column names must follow the conventions above — snake_case plural for tables, snake_case for columns
7. **Cross-module lookups**: When a task needs data from another module, generate a service call through the module's public interface — not a direct DB query across DbContexts
8. **Denormalized fields**: OrderItem contains `menu_item_name` and `menu_item_price` — these must be copied from the MenuItem at order creation time, not looked up dynamically
9. **Soft delete awareness**: Queries on Tenant, User, Category, and MenuItem must filter `WHERE deleted_at IS NULL` by default (use EF Core global query filters)
10. **Tenant scoping**: Almost all queries must be scoped to a `tenant_id` — ensure generated code never leaks data across tenants

---

## Changelog

| Date | Change | Author |
|------|--------|--------|
| 2026-05-23 | Initial data model — all 6 modules, 10 entities, 7 enums | AI |
