# System Architecture - Interfaces & APIs
## Personal Financial Management Application

**Section**: 7 - Interfaces, APIs, and Integration Points  
**Last Updated**: December 2025

---

## 7.1 API Design Principles

### 7.1.1 REST API Standards

**Base URL Structure**:
```
https://api.financeapp.com/v1/{resource}
```

**Versioning Strategy**:
- URL-based versioning (v1, v2)
- Maintain backward compatibility for at least 12 months
- Deprecation notices 6 months in advance

**HTTP Methods**:
```
GET    - Retrieve resources (idempotent, cacheable)
POST   - Create resources
PUT    - Update entire resource (idempotent)
PATCH  - Partial update
DELETE - Remove resource (idempotent)
```

**Status Codes**:
```
200 OK - Successful GET, PUT, PATCH
201 Created - Successful POST
204 No Content - Successful DELETE
400 Bad Request - Invalid input
401 Unauthorized - Missing/invalid authentication
403 Forbidden - Valid auth but insufficient permissions
404 Not Found - Resource doesn't exist
409 Conflict - Resource conflict (e.g., duplicate)
422 Unprocessable Entity - Validation errors
429 Too Many Requests - Rate limit exceeded
500 Internal Server Error - Server error
503 Service Unavailable - Service down/maintenance
```

**Request/Response Format**:
```json
// Request Headers
{
  "Content-Type": "application/json",
  "Authorization": "Bearer <jwt_token>",
  "X-API-Version": "v1",
  "X-Request-ID": "uuid" // for tracing
}

// Success Response
{
  "data": { ... },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2025-12-30T12:00:00Z"
  }
}

// Error Response
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Validation failed",
    "details": [
      {
        "field": "amount",
        "message": "Must be greater than 0"
      }
    ]
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2025-12-30T12:00:00Z"
  }
}

// Paginated Response
{
  "data": [ ... ],
  "pagination": {
    "page": 1,
    "per_page": 50,
    "total_pages": 10,
    "total_count": 500,
    "next_page": "/api/v1/transactions?page=2",
    "prev_page": null
  },
  "meta": { ... }
}
```

---

## 7.2 API Gateway Configuration

### 7.2.1 Authentication Flow

```
┌──────────┐                ┌─────────────┐                ┌────────────┐
│  Client  │                │ API Gateway │                │   Auth     │
│          │                │             │                │  Service   │
└────┬─────┘                └──────┬──────┘                └─────┬──────┘
     │                             │                              │
     │ POST /auth/login            │                              │
     │────────────────────────────>│                              │
     │                             │                              │
     │                             │ Validate Credentials         │
     │                             │─────────────────────────────>│
     │                             │                              │
     │                             │ <Access Token + Refresh Token>
     │                             │<─────────────────────────────│
     │                             │                              │
     │ <Access Token + Refresh Token>                            │
     │<────────────────────────────│                              │
     │                             │                              │
     │ GET /transactions           │                              │
     │ Authorization: Bearer <token>                             │
     │────────────────────────────>│                              │
     │                             │                              │
     │                             │ Validate JWT                 │
     │                             │─────────────────────────────>│
     │                             │                              │
     │                             │ Token Valid (user_id)        │
     │                             │<─────────────────────────────│
     │                             │                              │
     │                             │ Route to Transaction Service │
     │                             │                              │
     │ <Transaction Data>          │                              │
     │<────────────────────────────│                              │
```

**JWT Token Structure**:
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_id",
    "email": "user@example.com",
    "iat": 1640000000,
    "exp": 1640003600,
    "permissions": ["read:transactions", "write:transactions"]
  },
  "signature": "..."
}
```

**Token Lifetimes**:
- Access Token: 1 hour
- Refresh Token: 30 days
- MFA Token: 5 minutes

### 7.2.2 Rate Limiting

**Rate Limit Configuration**:
```yaml
rate_limits:
  global:
    authenticated: 1000 requests/minute
    anonymous: 100 requests/minute
  
  per_endpoint:
    POST /auth/login: 10 requests/minute
    POST /transactions: 100 requests/minute
    GET /transactions: 200 requests/minute
    POST /splits: 50 requests/minute
  
  per_ip:
    max: 500 requests/minute
  
  burst:
    allow_burst: true
    burst_size: 50
```

**Rate Limit Headers**:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 998
X-RateLimit-Reset: 1640000060
Retry-After: 60 (when rate limited)
```

---

## 7.3 Core API Specifications

### 7.3.1 Authentication API

**POST /api/v1/auth/register**
```
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890" // optional
}

Response: 201 Created
{
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "access_token": "jwt_token",
    "refresh_token": "refresh_token",
    "expires_in": 3600
  }
}
```

**POST /api/v1/auth/login**
```
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response: 200 OK
{
  "data": {
    "user_id": "uuid",
    "access_token": "jwt_token",
    "refresh_token": "refresh_token",
    "expires_in": 3600,
    "mfa_required": false
  }
}

// If MFA enabled:
Response: 200 OK
{
  "data": {
    "mfa_required": true,
    "mfa_token": "temporary_token",
    "mfa_methods": ["sms", "totp"]
  }
}
```

**POST /api/v1/auth/refresh**
```
Request:
{
  "refresh_token": "refresh_token"
}

Response: 200 OK
{
  "data": {
    "access_token": "new_jwt_token",
    "expires_in": 3600
  }
}
```

---

### 7.3.2 Transactions API

**GET /api/v1/transactions**
```
Query Parameters:
- page: int (default: 1)
- per_page: int (default: 50, max: 200)
- start_date: date (ISO 8601)
- end_date: date (ISO 8601)
- category_id: uuid
- account_id: uuid
- min_amount: decimal
- max_amount: decimal
- type: debit|credit
- search: string (merchant or description)

Response: 200 OK
{
  "data": [
    {
      "id": "uuid",
      "date": "2025-12-30",
      "amount": -45.50,
      "merchant": "Starbucks",
      "description": "STARBUCKS #12345",
      "category": {
        "id": "uuid",
        "name": "Dining > Coffee Shops",
        "icon": "coffee"
      },
      "account": {
        "id": "uuid",
        "name": "Chase Checking",
        "mask": "1234"
      },
      "type": "debit",
      "status": "posted",
      "is_manual": false,
      "categorization_confidence": 0.95,
      "created_at": "2025-12-30T10:00:00Z"
    }
  ],
  "pagination": { ... }
}
```

**POST /api/v1/transactions**
```
Request:
{
  "account_id": "uuid",
  "date": "2025-12-30",
  "amount": -25.00,
  "merchant": "Local Farmer's Market",
  "description": "Fresh produce",
  "category_id": "uuid",
  "notes": "Weekly groceries",
  "receipt_image": "base64_string" // optional
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "date": "2025-12-30",
    "amount": -25.00,
    "merchant": "Local Farmer's Market",
    "category": { ... },
    "is_manual": true,
    "receipt_url": "https://cdn.../receipt.jpg",
    "created_at": "2025-12-30T12:00:00Z"
  }
}
```

**PUT /api/v1/transactions/:id/categorize**
```
Request:
{
  "category_id": "uuid"
}

Response: 200 OK
{
  "data": {
    "id": "uuid",
    "category": { ... },
    "updated_at": "2025-12-30T12:00:00Z"
  }
}
```

---

### 7.3.3 Budgets API

**POST /api/v1/budgets**
```
Request:
{
  "name": "January 2026 Budget",
  "period_type": "monthly",
  "start_date": "2026-01-01",
  "categories": [
    {
      "category_id": "uuid",
      "limit_amount": 500.00
    },
    {
      "category_id": "uuid",
      "limit_amount": 1200.00
    }
  ]
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "name": "January 2026 Budget",
    "period_type": "monthly",
    "start_date": "2026-01-01",
    "end_date": "2026-01-31",
    "total_limit": 1700.00,
    "categories": [
      {
        "category": { ... },
        "limit_amount": 500.00,
        "spent_amount": 0.00,
        "remaining": 500.00,
        "percent_used": 0
      }
    ],
    "created_at": "2025-12-30T12:00:00Z"
  }
}
```

**GET /api/v1/budgets/:id/progress**
```
Response: 200 OK
{
  "data": {
    "budget_id": "uuid",
    "period": "2026-01",
    "total_limit": 1700.00,
    "total_spent": 1234.50,
    "total_remaining": 465.50,
    "percent_used": 72.6,
    "status": "on_track",
    "categories": [
      {
        "category": { ... },
        "limit": 500.00,
        "spent": 387.50,
        "remaining": 112.50,
        "percent_used": 77.5,
        "pace": {
          "days_elapsed": 20,
          "days_remaining": 11,
          "expected_spent": 322.58,
          "actual_spent": 387.50,
          "over_pace": true,
          "projected_total": 600.00
        }
      }
    ],
    "next_alerts": [
      {
        "category": "Dining",
        "threshold": "90%",
        "estimated_date": "2026-01-25"
      }
    ]
  }
}
```

---

### 7.3.4 Bill Splits API

**POST /api/v1/splits**
```
Request:
{
  "title": "Dinner at Mario's",
  "total_amount": 127.50,
  "tax": 10.20,
  "tip": 19.13,
  "split_type": "equal",
  "participants": [
    {
      "name": "Alice",
      "email": "alice@example.com",
      "user_id": "uuid" // if registered user
    },
    {
      "name": "Bob",
      "phone": "+1234567890"
    },
    {
      "name": "Me" // creator
    }
  ]
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "title": "Dinner at Mario's",
    "total_amount": 156.83,
    "split_type": "equal",
    "status": "draft",
    "participants": [
      {
        "id": "uuid",
        "name": "Alice",
        "amount_owed": 52.28,
        "payment_status": "pending"
      },
      {
        "id": "uuid",
        "name": "Bob",
        "amount_owed": 52.28,
        "payment_status": "pending"
      },
      {
        "id": "uuid",
        "name": "Me",
        "amount_owed": 52.27,
        "payment_status": "pending"
      }
    ],
    "created_at": "2025-12-30T20:00:00Z"
  }
}
```

**POST /api/v1/splits/:id/send**
```
Response: 200 OK
{
  "data": {
    "id": "uuid",
    "status": "sent",
    "sent_at": "2025-12-30T20:05:00Z",
    "notifications_sent": {
      "push": 1,
      "sms": 1,
      "email": 0
    }
  }
}
```

**GET /api/v1/splits/:id/settlement-plan**
```
Response: 200 OK
{
  "data": {
    "split_id": "uuid",
    "optimization": {
      "original_transactions": 6,
      "optimized_transactions": 2,
      "savings": "4 fewer transactions"
    },
    "settlements": [
      {
        "from": "Bob",
        "to": "Me",
        "amount": 52.28
      },
      {
        "from": "Alice",
        "to": "Me",
        "amount": 52.28
      }
    ],
    "explanation": "Optimized from 6 original transactions to 2 payments"
  }
}
```

---

### 7.3.5 Household API

**POST /api/v1/households**
```
Request:
{
  "name": "Smith Family",
  "type": "family"
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "name": "Smith Family",
    "type": "family",
    "created_by": "uuid",
    "members": [
      {
        "user_id": "uuid",
        "name": "John Smith",
        "role": "admin",
        "joined_at": "2025-12-30T12:00:00Z"
      }
    ],
    "created_at": "2025-12-30T12:00:00Z"
  }
}
```

**POST /api/v1/households/:id/members/invite**
```
Request:
{
  "email": "jane@example.com",
  "role": "member",
  "permissions": {
    "can_view_budget": true,
    "can_edit_budget": false,
    "can_add_expenses": true
  }
}

Response: 200 OK
{
  "data": {
    "invitation_id": "uuid",
    "household_id": "uuid",
    "email": "jane@example.com",
    "role": "member",
    "status": "pending",
    "invitation_link": "https://app.../invite/token",
    "expires_at": "2026-01-06T12:00:00Z"
  }
}
```

**GET /api/v1/households/:id/contributions**
```
Response: 200 OK
{
  "data": {
    "household_id": "uuid",
    "period": "2025-12",
    "total_expenses": 3000.00,
    "contribution_method": "income_based",
    "members": [
      {
        "user_id": "uuid",
        "name": "John",
        "income": 80000.00, // only shown if user shared income
        "expected_contribution": 1666.67,
        "actual_paid": 1800.00,
        "balance": 133.33,
        "status": "overpaid"
      },
      {
        "user_id": "uuid",
        "name": "Jane",
        "expected_contribution": 1333.33,
        "actual_paid": 1200.00,
        "balance": -133.33,
        "status": "underpaid"
      }
    ]
  }
}
```

---

## 7.4 External API Integrations

### 7.4.1 Plaid Integration

**Link Token Creation**:
```javascript
// Backend creates link token
POST https://sandbox.plaid.com/link/token/create
{
  "client_id": "...",
  "secret": "...",
  "user": {
    "client_user_id": "our_user_id"
  },
  "client_name": "Finance App",
  "products": ["transactions"],
  "country_codes": ["US"],
  "language": "en"
}

Response:
{
  "link_token": "link-sandbox-...",
  "expiration": "2025-12-30T13:00:00Z"
}

// Frontend uses link token to open Plaid Link
// User authenticates with their bank
// Plaid Link returns public_token

// Backend exchanges public token for access token
POST https://sandbox.plaid.com/item/public_token/exchange
{
  "client_id": "...",
  "secret": "...",
  "public_token": "public-sandbox-..."
}

Response:
{
  "access_token": "access-sandbox-...",
  "item_id": "..."
}
```

**Transaction Sync**:
```javascript
POST https://sandbox.plaid.com/transactions/sync
{
  "client_id": "...",
  "secret": "...",
  "access_token": "access-sandbox-...",
  "cursor": "last_cursor", // for pagination
  "count": 500
}

Response:
{
  "added": [ /* new transactions */ ],
  "modified": [ /* updated transactions */ ],
  "removed": [ /* deleted transactions */ ],
  "next_cursor": "next_cursor",
  "has_more": true
}
```

**Webhook Handling**:
```javascript
POST /api/v1/integrations/banks/webhook
Headers: {
  "Plaid-Verification": "signature"
}

Body:
{
  "webhook_type": "TRANSACTIONS",
  "webhook_code": "SYNC_UPDATES_AVAILABLE",
  "item_id": "...",
  "error": null
}

// Our handling:
1. Verify webhook signature
2. Trigger transaction sync for affected user
3. Return 200 OK immediately
```

### 7.4.2 Stripe Integration

**Customer Creation**:
```javascript
POST https://api.stripe.com/v1/customers
{
  "email": "user@example.com",
  "metadata": {
    "user_id": "our_user_id"
  }
}

Response:
{
  "id": "cus_...",
  "email": "user@example.com"
}
```

**Subscription Creation**:
```javascript
POST https://api.stripe.com/v1/subscriptions
{
  "customer": "cus_...",
  "items": [{
    "price": "price_monthly_basic"
  }],
  "payment_behavior": "default_incomplete",
  "expand": ["latest_invoice.payment_intent"]
}

Response:
{
  "id": "sub_...",
  "status": "incomplete",
  "latest_invoice": {
    "payment_intent": {
      "client_secret": "pi_..._secret_..."
    }
  }
}
```

**Webhook Handling**:
```javascript
POST /api/v1/integrations/stripe/webhook
Headers: {
  "Stripe-Signature": "signature"
}

Body:
{
  "type": "invoice.payment_succeeded",
  "data": {
    "object": {
      "id": "in_...",
      "customer": "cus_...",
      "subscription": "sub_...",
      "amount_paid": 999
    }
  }
}

// Our handling:
1. Verify webhook signature
2. Update subscription status in database
3. Grant premium access to user
4. Return 200 OK
```

---

## 7.5 WebSocket API

**Purpose**: Real-time updates for household budgets and bill splits

**Connection**:
```javascript
const socket = io('wss://api.financeapp.com', {
  auth: {
    token: 'jwt_token'
  }
});

// Join rooms
socket.emit('join:household', { household_id: 'uuid' });
socket.emit('join:split', { split_id: 'uuid' });
```

**Events from Server**:
```javascript
// Household budget updated
socket.on('household:budget:updated', (data) => {
  {
    "household_id": "uuid",
    "category_id": "uuid",
    "spent_amount": 450.00,
    "updated_by": "user_id"
  }
});

// Household expense added
socket.on('household:expense:added', (data) => {
  {
    "household_id": "uuid",
    "expense": { ... },
    "added_by": "user_id"
  }
});

// Bill split payment marked
socket.on('split:payment:marked', (data) => {
  {
    "split_id": "uuid",
    "participant_id": "uuid",
    "amount_paid": 52.28,
    "status": "paid"
  }
});
```

---

**End of Interfaces & APIs Section**