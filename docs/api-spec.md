# API Specification

## Overview

The WhatsApp Cart Shop API exposes endpoints across six modules: Identity, Tenants, Catalog, Orders, WhatsApp, and Payments. The API serves two audiences: the Angular SPA dashboard (authenticated via JWT) and external webhook providers (WhatsApp Cloud API and Asaas, verified by signature). All dashboard endpoints are tenant-scoped — the `tenant_id` is extracted from the JWT claims, never from request parameters.

### Key API Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Base path | `/api/` | Standard convention |
| Auth mechanism | JWT Bearer tokens | Stateless, SPA-compatible |
| Response envelope | `{ data, meta }` for lists, `{ data }` for single items | Consistent response shape |
| Error format | RFC 7807 Problem Details | Standard, machine-readable error responses |
| Pagination style | Offset with `page` + `pageSize` | Simple, widely understood |
| Tenant scoping | JWT claim, implicit | No tenant_id in URLs — prevents accidental cross-tenant access |

## Common Conventions

### Response Envelope

**Single item:**

```json
{
  "data": { }
}
```

**List (paginated):**

```json
{
  "data": [ ],
  "meta": {
    "totalCount": 100,
    "page": 1,
    "pageSize": 20,
    "totalPages": 5
  }
}
```

**List (non-paginated):**

```json
{
  "data": [ ]
}
```

### Error Response (RFC 7807)

```json
{
  "type": "https://httpstatuses.com/422",
  "title": "Validation Error",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "errors": {
    "email": ["Email is required."],
    "password": ["Password must be at least 8 characters."]
  }
}
```

- `type` — URI reference identifying the problem type
- `title` — Short human-readable summary
- `status` — HTTP status code
- `detail` — Human-readable explanation specific to this occurrence
- `errors` — Optional. Field-level validation errors (keyed by field name in camelCase)

### Authentication

- **Mechanism:** JWT Bearer token in `Authorization` header
- **Token format:** `Authorization: Bearer <access_token>`
- **Access token lifetime:** 15-60 minutes
- **Refresh token:** Rotated on each use. Stored server-side, revocable

### Authorization Roles

| Role | Description |
|------|-------------|
| `Owner` | Restaurant owner. Full access to tenant data and settings |
| `Manager` | Can manage catalog and orders. Cannot change tenant settings or delete resources |
| `Staff` | Can view orders and update order status. Can toggle item availability |

### Pagination

Applies to all list endpoints that return large datasets (orders, payments).

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| `page` | int | 1 | — | Page number (1-based) |
| `pageSize` | int | 20 | 100 | Items per page |
| `sortBy` | string | varies | — | Field name to sort by (camelCase) |
| `sortDir` | string | `asc` | — | Sort direction: `asc` or `desc` |

### Common Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 204 | No Content (successful delete, logout) |
| 400 | Bad Request — malformed input |
| 401 | Unauthorized — missing or invalid token |
| 403 | Forbidden — insufficient role |
| 404 | Not Found — resource does not exist or belongs to another tenant |
| 409 | Conflict — duplicate resource (e.g., email already registered) |
| 422 | Unprocessable Entity — validation errors |
| 429 | Too Many Requests — rate limited |

---

## Endpoints by Module

### Identity Module

#### POST /api/auth/register

> Register a new restaurant owner. Creates a tenant, user, and returns tokens.

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |

**Request Body:**

```json
{
  "email": "string — required, valid email",
  "password": "string — required, min 8 chars",
  "fullName": "string — required",
  "restaurantName": "string — required"
}
```

**Response (201 Created):**

```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "string",
      "fullName": "string",
      "role": "Owner"
    },
    "tenant": {
      "id": "uuid",
      "name": "string",
      "slug": "string"
    },
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 201 | Registration successful |
| 409 | Email already registered |
| 422 | Validation error (missing/invalid fields) |

---

#### POST /api/auth/login

> Authenticate a user and return tokens.

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |

**Request Body:**

```json
{
  "email": "string — required",
  "password": "string — required"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "accessToken": "string",
    "refreshToken": "string",
    "user": {
      "id": "uuid",
      "email": "string",
      "fullName": "string",
      "role": "string"
    }
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Login successful |
| 401 | Invalid email or password |

---

#### POST /api/auth/refresh

> Refresh an expired access token using a valid refresh token.

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |

**Request Body:**

```json
{
  "refreshToken": "string — required"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Token refreshed |
| 401 | Refresh token is invalid, expired, or revoked |

---

#### POST /api/auth/logout

> Revoke a refresh token (sign out).

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Request Body:**

```json
{
  "refreshToken": "string — required"
}
```

**Response:** `204 No Content`

**Status Codes:**

| Code | Condition |
|------|-----------|
| 204 | Token revoked |
| 401 | Unauthorized |

---

#### GET /api/auth/me

> Get the current authenticated user's profile with tenant info.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "email": "string",
    "fullName": "string",
    "role": "string",
    "tenant": {
      "id": "uuid",
      "name": "string",
      "slug": "string",
      "isActive": true,
      "isOpen": true
    }
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |

---

### Tenants Module

#### GET /api/tenant

> Get the current tenant's settings.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "name": "string",
    "slug": "string",
    "phoneNumber": "string | null",
    "address": "string | null",
    "city": "string | null",
    "state": "string | null",
    "postalCode": "string | null",
    "deliveryFee": "decimal | null",
    "minOrderValue": "decimal | null",
    "estimatedDeliveryMinutes": "int | null",
    "isOpen": "boolean",
    "isActive": "boolean",
    "logoUrl": "string | null",
    "whatsappConfigured": "boolean",
    "createdAt": "datetime"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 403 | Insufficient role |

---

#### PUT /api/tenant

> Update the current tenant's settings.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner |

**Request Body:**

```json
{
  "name": "string — required",
  "phoneNumber": "string | null",
  "address": "string | null",
  "city": "string | null",
  "state": "string | null — 2-letter UF code",
  "postalCode": "string | null — CEP format",
  "deliveryFee": "decimal | null — >= 0",
  "minOrderValue": "decimal | null — >= 0",
  "estimatedDeliveryMinutes": "int | null — > 0",
  "isOpen": "boolean",
  "logoUrl": "string | null — valid URL"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "name": "string",
    "slug": "string",
    "phoneNumber": "string | null",
    "address": "string | null",
    "city": "string | null",
    "state": "string | null",
    "postalCode": "string | null",
    "deliveryFee": "decimal | null",
    "minOrderValue": "decimal | null",
    "estimatedDeliveryMinutes": "int | null",
    "isOpen": "boolean",
    "isActive": "boolean",
    "logoUrl": "string | null",
    "whatsappConfigured": "boolean",
    "createdAt": "datetime"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Updated |
| 401 | Unauthorized |
| 403 | Not Owner |
| 422 | Validation error |

---

#### PUT /api/tenant/whatsapp

> Configure the WhatsApp Business API integration for the tenant.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner |

**Request Body:**

```json
{
  "whatsappPhoneNumberId": "string — required, Meta Phone Number ID",
  "accessToken": "string — required, System User Token"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "whatsappConfigured": true
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Configuration saved |
| 401 | Unauthorized |
| 403 | Not Owner |
| 422 | Validation error |

---

#### GET /api/tenant/onboarding-status

> Check the tenant's onboarding progress. Returns completion status for each required setup step.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner |

**Response (200 OK):**

```json
{
  "data": {
    "profileCompleted": "boolean — name, phone, address filled",
    "menuCompleted": "boolean — at least 1 category with 1 item",
    "whatsappCompleted": "boolean — WhatsApp integration configured",
    "paymentCompleted": "boolean — Asaas sub-account created"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 403 | Not Owner |

---

### Catalog Module

#### GET /api/categories

> List all categories for the current tenant, sorted by sort_order. Includes item count per category.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "string",
      "description": "string | null",
      "sortOrder": "int",
      "isActive": "boolean",
      "itemCount": "int"
    }
  ]
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success (may return empty array) |
| 401 | Unauthorized |

---

#### POST /api/categories

> Create a new category.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Request Body:**

```json
{
  "name": "string — required, max 100 chars",
  "description": "string | null — max 500 chars"
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "uuid",
    "name": "string",
    "description": "string | null",
    "sortOrder": "int",
    "isActive": true,
    "itemCount": 0
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 201 | Category created |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 409 | Category with this name already exists for this tenant |
| 422 | Validation error |

---

#### PUT /api/categories/{id}

> Update an existing category.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Category ID |

**Request Body:**

```json
{
  "name": "string — required, max 100 chars",
  "description": "string | null — max 500 chars",
  "isActive": "boolean"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "name": "string",
    "description": "string | null",
    "sortOrder": "int",
    "isActive": "boolean",
    "itemCount": "int"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Updated |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 404 | Category not found |
| 409 | Another category with this name already exists |
| 422 | Validation error |

---

#### DELETE /api/categories/{id}

> Soft-delete a category and all its items.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Category ID |

**Response:** `204 No Content`

**Status Codes:**

| Code | Condition |
|------|-----------|
| 204 | Deleted (soft) |
| 401 | Unauthorized |
| 403 | Not Owner |
| 404 | Category not found |

---

#### PUT /api/categories/reorder

> Reorder categories by providing an ordered list of IDs.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Request Body:**

```json
{
  "orderedIds": ["uuid — ordered list of all category IDs"]
}
```

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "string",
      "description": "string | null",
      "sortOrder": "int",
      "isActive": "boolean",
      "itemCount": "int"
    }
  ]
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Reordered |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 422 | Invalid IDs (missing or extra IDs, IDs from another tenant) |

---

#### GET /api/categories/{categoryId}/items

> List all items in a category, sorted by sort_order.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `categoryId` | uuid | Category ID |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "categoryId": "uuid",
      "name": "string",
      "description": "string | null",
      "price": "decimal",
      "imageUrl": "string | null",
      "isAvailable": "boolean",
      "sortOrder": "int"
    }
  ]
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success (may return empty array) |
| 401 | Unauthorized |
| 404 | Category not found |

---

#### POST /api/categories/{categoryId}/items

> Create a new menu item in a category.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `categoryId` | uuid | Category ID |

**Request Body:**

```json
{
  "name": "string — required, max 150 chars",
  "description": "string | null — max 1000 chars",
  "price": "decimal — required, > 0",
  "imageUrl": "string | null — valid URL"
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "uuid",
    "categoryId": "uuid",
    "name": "string",
    "description": "string | null",
    "price": "decimal",
    "imageUrl": "string | null",
    "isAvailable": true,
    "sortOrder": "int"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 201 | Item created |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 404 | Category not found |
| 422 | Validation error |

---

#### PUT /api/items/{id}

> Update an existing menu item.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Menu item ID |

**Request Body:**

```json
{
  "name": "string — required, max 150 chars",
  "description": "string | null — max 1000 chars",
  "price": "decimal — required, > 0",
  "imageUrl": "string | null — valid URL",
  "isAvailable": "boolean"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "categoryId": "uuid",
    "name": "string",
    "description": "string | null",
    "price": "decimal",
    "imageUrl": "string | null",
    "isAvailable": "boolean",
    "sortOrder": "int"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Updated |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 404 | Item not found |
| 422 | Validation error |

---

#### DELETE /api/items/{id}

> Soft-delete a menu item.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Menu item ID |

**Response:** `204 No Content`

**Status Codes:**

| Code | Condition |
|------|-----------|
| 204 | Deleted (soft) |
| 401 | Unauthorized |
| 403 | Not Owner |
| 404 | Item not found |

---

#### PUT /api/items/reorder

> Reorder items within a category by providing an ordered list of IDs.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Request Body:**

```json
{
  "orderedIds": ["uuid — ordered list of item IDs within the same category"]
}
```

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "categoryId": "uuid",
      "name": "string",
      "description": "string | null",
      "price": "decimal",
      "imageUrl": "string | null",
      "isAvailable": "boolean",
      "sortOrder": "int"
    }
  ]
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Reordered |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 422 | Invalid IDs (items not in the same category, IDs from another tenant) |

---

#### PATCH /api/items/{id}/availability

> Toggle a menu item's availability (e.g., mark as sold out or back in stock).

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager, Staff |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Menu item ID |

**Request Body:**

```json
{
  "isAvailable": "boolean — required"
}
```

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "isAvailable": "boolean"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Updated |
| 401 | Unauthorized |
| 404 | Item not found |

---

### Orders Module

#### GET /api/orders

> List orders for the current tenant. Paginated, filterable, sorted by created_at descending by default.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | int | 1 | Page number |
| `pageSize` | int | 20 | Items per page (max 100) |
| `sortBy` | string | `createdAt` | Sort field: `createdAt`, `total`, `orderNumber` |
| `sortDir` | string | `desc` | Sort direction: `asc` or `desc` |
| `status` | string | — | Filter by order status (e.g., `Confirmed`, `Preparing`) |
| `dateFrom` | date | — | Filter orders created on or after this date (ISO 8601) |
| `dateTo` | date | — | Filter orders created on or before this date (ISO 8601) |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "orderNumber": "string",
      "status": "string",
      "customerName": "string",
      "customerPhone": "string | null",
      "subtotal": "decimal",
      "deliveryFee": "decimal",
      "total": "decimal",
      "paymentMethod": "string",
      "paymentStatus": "string",
      "createdAt": "datetime"
    }
  ],
  "meta": {
    "totalCount": "int",
    "page": "int",
    "pageSize": "int",
    "totalPages": "int"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 422 | Invalid filter parameters |

---

#### GET /api/orders/{id}

> Get detailed information about a specific order, including line items and delivery address.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Order ID |

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "orderNumber": "string",
    "status": "string",
    "customerName": "string",
    "customerPhone": "string | null",
    "subtotal": "decimal",
    "deliveryFee": "decimal",
    "total": "decimal",
    "paymentMethod": "string",
    "paymentStatus": "string",
    "deliveryAddress": "string | null",
    "deliveryNotes": "string | null",
    "createdAt": "datetime",
    "updatedAt": "datetime",
    "items": [
      {
        "id": "uuid",
        "menuItemName": "string",
        "menuItemPrice": "decimal",
        "quantity": "int",
        "subtotal": "decimal"
      }
    ]
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Order not found |

---

#### PATCH /api/orders/{id}/status

> Advance an order to the next status in its lifecycle. Only valid transitions are accepted.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager, Staff |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Order ID |

**Request Body:**

```json
{
  "status": "string — required, next valid status in lifecycle"
}
```

Valid status transitions:

| Current Status | Allowed Next Status |
|---------------|-------------------|
| `Pending` | `Confirmed`, `Cancelled` |
| `Confirmed` | `Preparing`, `Cancelled` |
| `Preparing` | `OutForDelivery`, `Cancelled` |
| `OutForDelivery` | `Delivered` |
| `Delivered` | — (terminal) |
| `Cancelled` | — (terminal) |

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "orderNumber": "string",
    "status": "string",
    "updatedAt": "datetime"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Status updated |
| 401 | Unauthorized |
| 403 | Insufficient role |
| 404 | Order not found |
| 422 | Invalid status transition |

---

#### GET /api/orders/stats

> Get order statistics for the current day (tenant timezone).

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Owner, Manager |

**Response (200 OK):**

```json
{
  "data": {
    "todayOrderCount": "int",
    "todayRevenue": "decimal",
    "averageTicket": "decimal"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 403 | Insufficient role |

---

### WhatsApp Module

#### GET /api/whatsapp/webhook

> Webhook verification endpoint for Meta. Responds to the verification challenge during webhook setup.

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |
| **Security** | Verified by `hub.verify_token` match |

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `hub.mode` | string | Must be `subscribe` |
| `hub.challenge` | string | Challenge string to echo back |
| `hub.verify_token` | string | Token configured in Meta dashboard |

**Response (200 OK):** Returns the `hub.challenge` value as plain text.

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Verification successful — challenge echoed |
| 403 | Verify token does not match |

---

#### POST /api/whatsapp/webhook

> Receive incoming messages and status updates from WhatsApp Cloud API.

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |
| **Security** | Verified by `X-Hub-Signature-256` header (HMAC-SHA256 of request body with app secret) |

**Request Headers:**

| Header | Description |
|--------|-------------|
| `X-Hub-Signature-256` | `sha256=<hex_signature>` — HMAC-SHA256 of the raw request body |

**Request Body:** Meta webhook payload (variable structure). See [Meta Webhook Reference](https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks).

**Response:** `200 OK` (empty body, must respond within 5 seconds)

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Webhook received and acknowledged |
| 401 | Invalid or missing signature |

---

### Payments Module

#### POST /api/whatsapp/payments/webhook

> Receive payment status updates from Asaas (e.g., PIX confirmed, card charged).

| Attribute | Value |
|-----------|-------|
| **Auth** | Public |
| **Roles** | — |
| **Security** | Verified by Asaas webhook signature |

**Request Body:** Asaas webhook payload. See [Asaas Webhook Reference](https://docs.asaas.com/reference/webhook).

**Response:** `200 OK`

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Webhook received and processed |
| 401 | Invalid signature |

---

#### GET /api/payments

> List payments for the current tenant. Paginated and filterable.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | int | 1 | Page number |
| `pageSize` | int | 20 | Items per page (max 100) |
| `sortBy` | string | `createdAt` | Sort field: `createdAt`, `amount` |
| `sortDir` | string | `desc` | Sort direction: `asc` or `desc` |
| `status` | string | — | Filter by payment status (e.g., `Pending`, `Confirmed`, `Failed`) |
| `method` | string | — | Filter by payment method (`Pix`, `CreditCard`, `OnDelivery`) |
| `dateFrom` | date | — | Filter payments created on or after this date (ISO 8601) |
| `dateTo` | date | — | Filter payments created on or before this date (ISO 8601) |

**Response (200 OK):**

```json
{
  "data": [
    {
      "id": "uuid",
      "orderId": "uuid",
      "method": "string",
      "status": "string",
      "amount": "decimal",
      "paidAt": "datetime | null",
      "createdAt": "datetime"
    }
  ],
  "meta": {
    "totalCount": "int",
    "page": "int",
    "pageSize": "int",
    "totalPages": "int"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 422 | Invalid filter parameters |

---

#### GET /api/payments/{id}

> Get details of a specific payment.

| Attribute | Value |
|-----------|-------|
| **Auth** | Required |
| **Roles** | Any |

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | uuid | Payment ID |

**Response (200 OK):**

```json
{
  "data": {
    "id": "uuid",
    "orderId": "uuid",
    "method": "string",
    "status": "string",
    "amount": "decimal",
    "paidAt": "datetime | null",
    "createdAt": "datetime"
  }
}
```

**Status Codes:**

| Code | Condition |
|------|-----------|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Payment not found |

---

## Shared DTOs

### PaginationMeta

> Used in the `meta` field of all paginated list responses.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `totalCount` | int | No | Total number of records matching the query |
| `page` | int | No | Current page number (1-based) |
| `pageSize` | int | No | Number of items per page |
| `totalPages` | int | No | Total number of pages |

### UserDto

> Represents a dashboard user.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | User ID |
| `email` | string | No | User email |
| `fullName` | string | No | User display name |
| `role` | string | No | One of: `Owner`, `Manager`, `Staff` |

### TenantDto

> Represents a restaurant tenant and its settings.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Tenant ID |
| `name` | string | No | Restaurant name |
| `slug` | string | No | URL-safe identifier (auto-generated from name) |
| `phoneNumber` | string | Yes | Restaurant contact phone |
| `address` | string | Yes | Street address |
| `city` | string | Yes | City |
| `state` | string | Yes | State (2-letter UF code) |
| `postalCode` | string | Yes | CEP |
| `deliveryFee` | decimal | Yes | Delivery fee in BRL |
| `minOrderValue` | decimal | Yes | Minimum order value in BRL |
| `estimatedDeliveryMinutes` | int | Yes | Estimated delivery time |
| `isOpen` | boolean | No | Whether the restaurant is currently accepting orders |
| `isActive` | boolean | No | Whether the tenant account is active |
| `logoUrl` | string | Yes | URL to restaurant logo image |
| `whatsappConfigured` | boolean | No | Whether WhatsApp integration is set up |
| `createdAt` | datetime | No | Account creation timestamp |

### CategoryDto

> Represents a menu category.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Category ID |
| `name` | string | No | Category name (e.g., "Pizzas", "Drinks") |
| `description` | string | Yes | Category description |
| `sortOrder` | int | No | Display order (0-based) |
| `isActive` | boolean | No | Whether the category is visible |
| `itemCount` | int | No | Number of active items in this category |

### MenuItemDto

> Represents a menu item within a category.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Item ID |
| `categoryId` | uuid | No | Parent category ID |
| `name` | string | No | Item name |
| `description` | string | Yes | Item description |
| `price` | decimal | No | Price in BRL |
| `imageUrl` | string | Yes | URL to item image |
| `isAvailable` | boolean | No | Whether the item can be ordered |
| `sortOrder` | int | No | Display order within category (0-based) |

### OrderDto

> Represents an order in list views.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Order ID |
| `orderNumber` | string | No | Human-readable order number (e.g., "#0042") |
| `status` | string | No | Order status (see OrderStatus enum) |
| `customerName` | string | No | Customer name from WhatsApp |
| `customerPhone` | string | Yes | Customer phone (may be null if hidden via BSUID) |
| `subtotal` | decimal | No | Sum of item subtotals |
| `deliveryFee` | decimal | No | Delivery fee applied |
| `total` | decimal | No | subtotal + deliveryFee |
| `paymentMethod` | string | No | Payment method (see PaymentMethod enum) |
| `paymentStatus` | string | No | Payment status (see PaymentStatus enum) |
| `createdAt` | datetime | No | Order creation timestamp |

### OrderDetailDto

> Extends OrderDto with line items and delivery info. Used in single-order responses.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| *(all fields from OrderDto)* | | | |
| `deliveryAddress` | string | Yes | Full delivery address |
| `deliveryNotes` | string | Yes | Customer notes (e.g., "Apt 3B, ring twice") |
| `updatedAt` | datetime | No | Last status change timestamp |
| `items` | OrderItemDto[] | No | Line items in this order |

### OrderItemDto

> Represents a single line item in an order.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Order item ID |
| `menuItemName` | string | No | Item name at time of order (denormalized) |
| `menuItemPrice` | decimal | No | Item unit price at time of order (denormalized) |
| `quantity` | int | No | Quantity ordered |
| `subtotal` | decimal | No | menuItemPrice * quantity |

### PaymentDto

> Represents a payment record.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | uuid | No | Payment ID |
| `orderId` | uuid | No | Associated order ID |
| `method` | string | No | Payment method (see PaymentMethod enum) |
| `status` | string | No | Payment status (see PaymentStatus enum) |
| `amount` | decimal | No | Payment amount in BRL |
| `paidAt` | datetime | Yes | Timestamp when payment was confirmed (null if pending) |
| `createdAt` | datetime | No | Payment record creation timestamp |

### OnboardingStatusDto

> Represents the tenant onboarding checklist.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `profileCompleted` | boolean | No | Restaurant profile is filled out |
| `menuCompleted` | boolean | No | At least one category with one item exists |
| `whatsappCompleted` | boolean | No | WhatsApp integration is configured |
| `paymentCompleted` | boolean | No | Asaas sub-account is created |

### OrderStatsDto

> Daily order statistics for the dashboard.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `todayOrderCount` | int | No | Number of orders today |
| `todayRevenue` | decimal | No | Total revenue today (delivered orders) |
| `averageTicket` | decimal | No | Average order value today |

---

## Enums

### OrderStatus

> Used by: `OrderDto.status`, `OrderDetailDto.status`

| Value | Description |
|-------|-------------|
| `Pending` | Order received, awaiting restaurant confirmation |
| `Confirmed` | Restaurant confirmed the order |
| `Preparing` | Order is being prepared |
| `OutForDelivery` | Order has left the restaurant |
| `Delivered` | Order delivered to customer (terminal) |
| `Cancelled` | Order was cancelled (terminal) |

### PaymentMethod

> Used by: `OrderDto.paymentMethod`, `PaymentDto.method`

| Value | Description |
|-------|-------------|
| `Pix` | PIX instant payment |
| `CreditCard` | Credit card payment |
| `OnDelivery` | Cash or card on delivery |

### PaymentStatus

> Used by: `OrderDto.paymentStatus`, `PaymentDto.status`

| Value | Description |
|-------|-------------|
| `Pending` | Payment not yet initiated or awaiting confirmation |
| `Confirmed` | Payment confirmed by provider |
| `Failed` | Payment failed or was declined |
| `Refunded` | Payment was refunded |

### UserRole

> Used by: `UserDto.role`

| Value | Description |
|-------|-------------|
| `Owner` | Full access to tenant data, settings, and destructive operations |
| `Manager` | Can manage catalog and orders, cannot change tenant settings |
| `Staff` | Can view orders, update status, and toggle item availability |

---

## Endpoint Summary

| Method | Path | Module | Auth | Roles | Description |
|--------|------|--------|------|-------|-------------|
| `POST` | `/api/auth/register` | Identity | Public | — | Register new restaurant owner |
| `POST` | `/api/auth/login` | Identity | Public | — | Login |
| `POST` | `/api/auth/refresh` | Identity | Public | — | Refresh access token |
| `POST` | `/api/auth/logout` | Identity | Required | Any | Revoke refresh token |
| `GET` | `/api/auth/me` | Identity | Required | Any | Get current user profile |
| `GET` | `/api/tenant` | Tenants | Required | Owner, Manager | Get tenant settings |
| `PUT` | `/api/tenant` | Tenants | Required | Owner | Update tenant settings |
| `PUT` | `/api/tenant/whatsapp` | Tenants | Required | Owner | Configure WhatsApp integration |
| `GET` | `/api/tenant/onboarding-status` | Tenants | Required | Owner | Check onboarding progress |
| `GET` | `/api/categories` | Catalog | Required | Any | List categories |
| `POST` | `/api/categories` | Catalog | Required | Owner, Manager | Create category |
| `PUT` | `/api/categories/{id}` | Catalog | Required | Owner, Manager | Update category |
| `DELETE` | `/api/categories/{id}` | Catalog | Required | Owner | Delete category (soft) |
| `PUT` | `/api/categories/reorder` | Catalog | Required | Owner, Manager | Reorder categories |
| `GET` | `/api/categories/{categoryId}/items` | Catalog | Required | Any | List items in category |
| `POST` | `/api/categories/{categoryId}/items` | Catalog | Required | Owner, Manager | Create menu item |
| `PUT` | `/api/items/{id}` | Catalog | Required | Owner, Manager | Update menu item |
| `DELETE` | `/api/items/{id}` | Catalog | Required | Owner | Delete menu item (soft) |
| `PUT` | `/api/items/reorder` | Catalog | Required | Owner, Manager | Reorder items |
| `PATCH` | `/api/items/{id}/availability` | Catalog | Required | Owner, Manager, Staff | Toggle item availability |
| `GET` | `/api/orders` | Orders | Required | Any | List orders (paginated) |
| `GET` | `/api/orders/{id}` | Orders | Required | Any | Get order details |
| `PATCH` | `/api/orders/{id}/status` | Orders | Required | Owner, Manager, Staff | Update order status |
| `GET` | `/api/orders/stats` | Orders | Required | Owner, Manager | Get daily order statistics |
| `GET` | `/api/whatsapp/webhook` | WhatsApp | Public | — | Webhook verification (Meta) |
| `POST` | `/api/whatsapp/webhook` | WhatsApp | Public | — | Receive WhatsApp messages |
| `POST` | `/api/whatsapp/payments/webhook` | Payments | Public | — | Receive Asaas payment webhooks |
| `GET` | `/api/payments` | Payments | Required | Any | List payments (paginated) |
| `GET` | `/api/payments/{id}` | Payments | Required | Any | Get payment details |

---

## AI Task Generation Notes

- **Controller structure:** Each module section maps to one or more controllers. Identity -> `AuthController`, Tenants -> `TenantController`, Catalog -> `CategoriesController` + `ItemsController`, Orders -> `OrdersController`, WhatsApp -> `WhatsAppWebhookController`, Payments -> `PaymentsController` + `PaymentsWebhookController`
- **DTO generation:** Request and response shapes map to DTO classes in each module's `DTOs/` folder. Use separate request DTOs (e.g., `CreateCategoryRequest`) and response DTOs (e.g., `CategoryDto`)
- **Status codes:** Every endpoint must handle all listed status codes. Use `ProblemDetails` for error responses
- **Auth requirements:** Respect the auth/roles column. Use `[Authorize]` and `[Authorize(Roles = "...")]` attributes
- **Response envelope:** All responses must use the shared envelope format. Create a generic `ApiResponse<T>` wrapper
- **Pagination:** List endpoints returning large datasets (orders, payments) must support pagination parameters. Catalog lists (categories, items) return all records without pagination since they are bounded per tenant
- **Tenant isolation:** All queries must filter by `tenant_id` extracted from JWT claims. Never accept `tenant_id` from request body or query parameters
- **Webhook security:** WhatsApp webhook verified by `X-Hub-Signature-256` (HMAC-SHA256). Asaas webhook verified by its own signature mechanism. Both must return 200 quickly
- **Decimal precision:** All monetary values (price, subtotal, total, deliveryFee, amount) use `decimal` with 2 decimal places
- **DateTime format:** All timestamps serialized as ISO 8601 strings in UTC (e.g., `2026-01-15T14:30:00Z`)

---

## Changelog

| Date | Change | Author |
|------|--------|--------|
| 2026-05-23 | Initial API specification — all modules, endpoints, DTOs, and enums | AI |
