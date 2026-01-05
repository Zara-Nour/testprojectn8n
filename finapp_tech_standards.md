# Technical Constraints & Standards
## Personal Financial Management Application

**Document Owner**: Engineering Leadership & CTO  
**Last Updated**: December 2025  
**Status**: Active  
**Version**: 2.0  
**Compliance**: SOC 2 Type II (In Progress)

---

## 1. Technology Stack

### 1.1 Approved Technologies

#### Frontend Stack
```yaml
Mobile (Primary Platform):
  Framework: React Native 0.73+
  Language: TypeScript 5.0+
  State Management: Redux Toolkit
  Navigation: React Navigation 6.x
  UI Components: Custom library + shadcn/ui
  API Client: Axios with interceptors
  Local Storage: AsyncStorage
  Offline Support: Redux Persist
  
Web Application:
  Framework: React 18+
  Language: TypeScript 5.0+
  Build Tool: Vite
  State Management: Redux Toolkit
  Routing: React Router v6
  CSS: Tailwind CSS 3.x
  
Shared:
  Code Quality: ESLint, Prettier
  Testing: Jest, React Testing Library
  E2E Testing: Detox (mobile), Playwright (web)
```

#### Backend Stack
```yaml
Application Services:
  Runtime: Node.js 18 LTS (minimum)
  Language: TypeScript 5.0+
  Framework: NestJS (preferred) or Express.js
  API Style: RESTful (OpenAPI 3.0 spec required)
  Authentication: JWT (RS256), Passport.js
  Real-time: Socket.io for WebSockets
  Validation: Zod or class-validator
  
Data Layer:
  Primary Database: PostgreSQL 15+
  ORM: TypeORM or Prisma
  Cache: Redis 7+
  Object Storage: AWS S3
  Search: Future - Elasticsearch
  
Message Queue:
  Primary: AWS SQS
  Alternative: RabbitMQ (if multi-cloud)
  
Background Jobs:
  Scheduler: Bull (Redis-based)
  Cron: node-cron
```

#### Infrastructure & DevOps
```yaml
Cloud Provider: AWS (primary)
Container: Docker
Orchestration: Amazon ECS/Fargate
Load Balancer: AWS ALB
CDN: CloudFront
IaC: Terraform (required)
CI/CD: GitHub Actions
Monitoring: DataDog
Logging: CloudWatch + ELK
Error Tracking: Sentry
APM: DataDog APM
```

#### Third-Party Services
```yaml
Bank Aggregation:
  Primary: Plaid
  Fallback: Yodlee
  
Payments: Stripe
  
Notifications:
  Push: Firebase Cloud Messaging
  Email: SendGrid
  SMS: Twilio
  
Analytics:
  Product: Mixpanel
  Data Pipeline: Segment
  
Machine Learning:
  Training: Python 3.10+, TensorFlow, scikit-learn
  Serving: AWS SageMaker
  Feature Store: SageMaker Feature Store
```

### 1.2 Prohibited Technologies

**Not Allowed Without CTO Approval**:
- NoSQL databases for financial transaction data
- Client-side storage of sensitive data (localStorage for tokens)
- Synchronous communication for non-critical operations
- Server-side rendering (SSR) for mobile apps
- GraphQL (not in current architecture)
- Blockchain/Web3 technologies
- Serverless functions (Lambda) for stateful services

**Deprecated**:
- Node.js versions < 18
- React Native < 0.70
- CommonJS (use ES modules)
- Class components (use functional components + hooks)

---

## 2. Coding Standards

### 2.1 General Principles

**Code Quality Mandates**:
1. All code in TypeScript (no JavaScript files except config)
2. Strict mode enabled (`"strict": true` in tsconfig.json)
3. 80%+ test coverage for business logic
4. 100% coverage for financial calculation functions
5. No `any` types (use `unknown` if truly dynamic)
6. All functions documented with JSDoc
7. Code reviews required (2 approvers for critical paths)

### 2.2 TypeScript Standards

**Type Safety**:
```typescript
// ✅ GOOD: Explicit types, no any
interface Transaction {
  id: string;
  amount: number;
  date: Date;
  category: Category;
}

async function getTransactions(userId: string): Promise<Transaction[]> {
  // Implementation
}

// ❌ BAD: Using any
function processData(data: any) {
  return data.amount; // No type safety
}

// ✅ GOOD: Use unknown for truly dynamic data
function processData(data: unknown) {
  if (isTransaction(data)) {
    return data.amount; // Type-safe after validation
  }
}
```

**Naming Conventions**:
```typescript
// Files: kebab-case
transaction-service.ts
bill-split-calculator.ts

// Interfaces/Types: PascalCase
interface UserProfile {}
type TransactionType = 'debit' | 'credit';

// Variables/Functions: camelCase
const userName = 'John';
function calculateTotal() {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = 'https://api...';

// Classes: PascalCase
class TransactionProcessor {}

// Enums: PascalCase (members: PascalCase)
enum TransactionStatus {
  Pending = 'pending',
  Posted = 'posted',
  Reconciled = 'reconciled'
}
```

### 2.3 Code Organization

**Project Structure** (enforced):
```
src/
├── modules/              # Feature modules
│   ├── transactions/
│   │   ├── dto/         # Data Transfer Objects
│   │   ├── entities/    # Database entities
│   │   ├── services/    # Business logic
│   │   ├── controllers/ # API endpoints
│   │   └── tests/       # Unit tests
│   ├── budgets/
│   └── bill-splits/
├── common/              # Shared utilities
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── config/              # Configuration
└── database/            # Database migrations, seeds
```

### 2.4 Error Handling

**Standard Error Handling**:
```typescript
// ✅ GOOD: Typed errors with context
class InsufficientFundsError extends Error {
  constructor(
    public readonly userId: string,
    public readonly required: number,
    public readonly available: number
  ) {
    super(`Insufficient funds: need ${required}, have ${available}`);
    this.name = 'InsufficientFundsError';
  }
}

// ✅ GOOD: Proper try-catch with logging
async function processPayment(userId: string, amount: number) {
  try {
    await paymentService.charge(userId, amount);
    logger.info('Payment processed', { userId, amount });
  } catch (error) {
    logger.error('Payment failed', { userId, amount, error });
    
    if (error instanceof InsufficientFundsError) {
      throw new HttpException('Insufficient funds', 402);
    }
    
    throw new HttpException('Payment processing failed', 500);
  }
}

// ❌ BAD: Silent failures
async function processPayment(userId: string) {
  try {
    await paymentService.charge(userId);
  } catch (error) {
    // Silent failure - never do this
  }
}
```

### 2.5 API Design Standards

**REST API Conventions**:
```typescript
// URL structure: /api/v{version}/{resource}
GET    /api/v1/transactions        // List
POST   /api/v1/transactions        // Create
GET    /api/v1/transactions/:id    // Read
PUT    /api/v1/transactions/:id    // Update (full)
PATCH  /api/v1/transactions/:id    // Update (partial)
DELETE /api/v1/transactions/:id    // Delete

// Query parameters for filtering/pagination
GET /api/v1/transactions?category=food&start_date=2025-01-01&page=2

// Response format (consistent)
{
  "data": { /* resource */ },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2025-12-30T12:00:00Z"
  }
}
```

### 2.6 Database Standards

**Query Best Practices**:
```typescript
// ✅ GOOD: Parameterized queries (prevents SQL injection)
await db.query(
  'SELECT * FROM transactions WHERE user_id = $1 AND date > $2',
  [userId, startDate]
);

// ❌ BAD: String concatenation
await db.query(
  `SELECT * FROM transactions WHERE user_id = '${userId}'`
);

// ✅ GOOD: Use transactions for multi-step operations
await db.transaction(async (trx) => {
  await trx('accounts').where('id', fromAccount).decrement('balance', amount);
  await trx('accounts').where('id', toAccount).increment('balance', amount);
  await trx('transactions').insert({ from: fromAccount, to: toAccount, amount });
});

// ✅ GOOD: Indexes for frequently queried columns
CREATE INDEX idx_transactions_user_date ON transactions(user_id, date DESC);
```

---

## 3. Security Standards

### 3.1 Authentication & Authorization

**JWT Requirements**:
```typescript
// Algorithm: RS256 (asymmetric)
// Token lifetime: 1 hour (access), 30 days (refresh)
// Required claims: sub, email, permissions, iat, exp

// ✅ GOOD: Validate all JWT claims
function validateToken(token: string): UserPayload {
  const decoded = jwt.verify(token, publicKey, {
    algorithms: ['RS256'],
    issuer: 'finance-app',
    audience: 'finance-app-api'
  });
  
  if (!decoded.permissions) {
    throw new UnauthorizedError('Missing permissions');
  }
  
  return decoded as UserPayload;
}

// ❌ BAD: No validation
const decoded = jwt.decode(token); // Never use decode without verify
```

**Password Requirements**:
```typescript
// Minimum: 12 characters
// Must contain: uppercase, lowercase, number, special character
// Hashing: bcrypt with cost factor 12

import bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

async function hashPassword(password: string): Promise<string> {
  // Validate password strength first
  if (!isStrongPassword(password)) {
    throw new Error('Password does not meet requirements');
  }
  return bcrypt.hash(password, SALT_ROUNDS);
}
```

**Permission Model** (enforced):
```typescript
// Format: action:resource or action:resource:id
permissions = [
  'read:transactions',
  'write:transactions',
  'delete:own_transactions',
  'admin:household:uuid'
];

// ✅ GOOD: Check permissions on every request
@UseGuards(PermissionGuard('write:transactions'))
async createTransaction(dto: CreateTransactionDto) {
  // Implementation
}
```

### 3.2 Data Encryption

**Encryption Requirements**:
```yaml
Data at Rest:
  Database: AES-256 (RDS encryption)
  S3 Objects: SSE-S3 or SSE-KMS
  Sensitive Fields: Application-level encryption with KMS
    - Bank access tokens
    - Payment method details
    - SSN/Tax IDs (future)
  
Data in Transit:
  TLS Version: 1.3 minimum
  Certificate: ACM-managed
  Mobile Apps: Certificate pinning required
  
Key Management:
  Service: AWS KMS
  Key Rotation: Automatic annual rotation
  Access: Least privilege via IAM
```

**Implementation**:
```typescript
import { KMS } from 'aws-sdk';

class EncryptionService {
  private kms = new KMS();
  
  async encrypt(plaintext: string): Promise<string> {
    const result = await this.kms.encrypt({
      KeyId: process.env.KMS_KEY_ID,
      Plaintext: Buffer.from(plaintext)
    }).promise();
    
    return result.CiphertextBlob.toString('base64');
  }
  
  async decrypt(ciphertext: string): Promise<string> {
    const result = await this.kms.decrypt({
      CiphertextBlob: Buffer.from(ciphertext, 'base64')
    }).promise();
    
    return result.Plaintext.toString('utf8');
  }
}
```

### 3.3 Input Validation

**Validation Rules** (mandatory):
```typescript
import { z } from 'zod';

// ✅ GOOD: Strict validation with Zod
const TransactionSchema = z.object({
  amount: z.number()
    .positive()
    .max(1000000)
    .multipleOf(0.01), // Max 2 decimal places
  merchant: z.string()
    .min(1)
    .max(255)
    .trim(),
  date: z.string().datetime(),
  category_id: z.string().uuid(),
  notes: z.string()
    .max(1000)
    .optional()
});

// Validate before processing
const validated = TransactionSchema.parse(req.body);
```

**SQL Injection Prevention** (required):
```typescript
// ✅ ALWAYS use parameterized queries
await db.query('SELECT * FROM users WHERE email = $1', [email]);

// ✅ Use ORM with proper escaping
await User.findOne({ where: { email } });

// ❌ NEVER concatenate user input
await db.query(`SELECT * FROM users WHERE email = '${email}'`);
```

**XSS Prevention**:
```typescript
// React automatically escapes (safe by default)
<div>{userInput}</div>

// ❌ Dangerous: Only use if you control the content
<div dangerouslySetInnerHTML={{ __html: content }} />

// ✅ If you must render HTML, sanitize first
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(dirtyHTML);
```

### 3.4 Rate Limiting

**Required Limits**:
```yaml
Global:
  Authenticated: 1000 req/min
  Anonymous: 100 req/min

Per Endpoint:
  POST /auth/login: 10 req/min
  POST /auth/register: 5 req/min
  POST /transactions: 100 req/min
  GET /*: 200 req/min

Burst: 
  Allow: 50 requests
  Window: 10 seconds
```

### 3.5 Security Headers

**Required Headers** (enforced at API Gateway):
```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

---

## 4. Compliance Requirements

### 4.1 SOC 2 Type II Compliance

**Status**: In Progress (Target: Q2 2026)

**Requirements**:
```yaml
Access Controls:
  - MFA required for all production access
  - Least privilege principle
  - Access reviews quarterly
  - Automated access revocation on termination

Encryption:
  - All data encrypted at rest (AES-256)
  - All data encrypted in transit (TLS 1.3)
  - Key rotation automated

Logging & Monitoring:
  - All access logged with timestamp, user, action
  - Logs retained for 1 year
  - Real-time alerting on suspicious activity
  - Quarterly log reviews

Change Management:
  - All changes via pull request
  - Code review required (2 approvers)
  - Automated testing before merge
  - Deployment logs maintained

Incident Response:
  - Incident response plan documented
  - Quarterly tabletop exercises
  - Post-incident reviews required
  - Customer notification within 72 hours
```

### 4.2 GDPR Compliance

**Data Subject Rights** (implemented):
```yaml
Right to Access:
  - API: GET /api/v1/users/me/export-data
  - Response time: Within 30 days
  - Format: JSON and CSV

Right to Deletion:
  - API: DELETE /api/v1/users/me
  - Soft delete with 30-day grace period
  - Hard delete after grace period
  - Anonymize transaction data (keep aggregates)

Right to Rectification:
  - Users can update all personal data via UI/API
  - Audit log of all changes

Right to Data Portability:
  - Export in machine-readable format (JSON)
  - Includes all personal data

Consent Management:
  - Granular consent options
  - Easy withdrawal mechanism
  - Consent logs maintained
```

**Implementation Requirements**:
```typescript
// Data minimization
interface User {
  email: string;         // Required
  name: string;          // Required
  phone?: string;        // Optional
  date_of_birth?: Date;  // Optional, only if needed
  // ❌ Do not collect: race, religion, political views
}

// Purpose limitation
// Only collect/use data for stated purposes
// Document purpose in data catalog

// Storage limitation
const RETENTION_PERIODS = {
  transactions: 7 * 365, // 7 years (financial records)
  sessions: 30,          // 30 days
  logs: 365,             // 1 year
  deleted_users: 30      // 30 days grace period
};
```

### 4.3 CCPA Compliance

**California Consumer Rights**:
```yaml
Right to Know:
  - Disclose what personal info collected
  - Categories and sources
  - Business purpose

Right to Delete:
  - Same as GDPR deletion

Right to Opt-Out:
  - Do Not Sell toggle in settings
  - No selling of personal information
  
Non-Discrimination:
  - Same service/price regardless of privacy choices
```

### 4.4 PCI DSS Compliance

**Status**: N/A (using Stripe - PCI compliant processor)

**Requirements if handling card data**:
```yaml
Never Store:
  - Full card numbers (only last 4 digits)
  - CVV/CVC codes
  - Expiration dates in plain text

If Storing:
  - Must achieve PCI DSS Level 1 certification
  - Quarterly security scans
  - Annual penetration testing
  - Dedicated secure network
```

**Current Implementation** (Stripe):
```typescript
// ✅ GOOD: Never touch card data
// Stripe.js handles card input in iframe
// We only receive tokens

async function addPaymentMethod(customerId: string, tokenId: string) {
  // tokenId from Stripe.js (card data never touches our servers)
  await stripe.paymentMethods.attach(tokenId, {
    customer: customerId
  });
}
```

### 4.5 Financial Data Handling

**Requirements**:
```yaml
Accuracy:
  - All financial calculations use Decimal type (not Float)
  - Rounding rules documented and tested
  - All amounts stored in cents (integers)

Audit Trail:
  - All transactions immutable once posted
  - All modifications logged
  - Audit logs retained for 7 years

Data Integrity:
  - ACID transactions for all financial operations
  - Daily reconciliation checks
  - Automated alerts on discrepancies

Backup & Recovery:
  - Daily automated backups
  - 30-day retention
  - Point-in-time recovery (5-minute RPO)
  - Quarterly restore testing
```

**Implementation**:
```typescript
import { Decimal } from 'decimal.js';

// ✅ GOOD: Use Decimal for money
function calculateTotal(amounts: number[]): Decimal {
  return amounts.reduce(
    (sum, amount) => sum.plus(new Decimal(amount)),
    new Decimal(0)
  );
}

// ❌ BAD: Never use floating point for money
const total = amounts.reduce((sum, amt) => sum + amt, 0); // Precision errors!

// ✅ GOOD: Store as cents (integers)
interface Transaction {
  amount_cents: number; // -4550 = -$45.50
}
```

---

## 5. Performance Standards

### 5.1 Performance Targets

```yaml
API Response Times:
  p50: < 200ms
  p95: < 500ms
  p99: < 1000ms

Database Queries:
  p95: < 100ms
  p99: < 500ms

Page Load Time:
  First Contentful Paint: < 1.5s
  Time to Interactive: < 3.0s

Mobile App:
  Cold start: < 3s
  Screen transitions: < 100ms
  60 FPS target for animations
```

### 5.2 Scalability Requirements

```yaml
Horizontal Scaling:
  - All services stateless
  - Auto-scaling configured
  - Load testing to 10x current traffic

Database:
  - Read replicas for analytics
  - Connection pooling (max 20 per service)
  - Query timeout: 30s max

Caching:
  - Redis for hot data
  - CDN for static assets
  - Cache hit rate target: > 80%
```

---

## 6. Testing Standards

### 6.1 Test Coverage Requirements

```yaml
Unit Tests:
  Business Logic: 80% minimum
  Financial Calculations: 100% required
  Utilities: 70% minimum

Integration Tests:
  API Endpoints: 70% minimum
  Database Operations: 80% minimum
  External Integrations: Mock-based, 60% minimum

E2E Tests:
  Critical User Flows: 100% coverage
    - Registration & Login
    - Bank Connection
    - Transaction Sync
    - Budget Creation
    - Bill Split Creation & Settlement
```

### 6.2 Testing Tools

```yaml
Unit: Jest
Integration: Jest + Supertest
E2E: Detox (mobile), Playwright (web)
Performance: k6
Security: OWASP ZAP
```

---

## 7. Deployment Standards

### 7.1 CI/CD Requirements

```yaml
Pull Request Checks (must pass):
  - All tests passing
  - Lint checks passing
  - Security scan passing (Snyk)
  - Code coverage ≥ threshold
  - 2 code review approvals

Deployment Strategy:
  - Blue-Green deployment
  - Gradual traffic shift: 10% → 50% → 100%
  - Automatic rollback if error rate > 1%
  - Database migrations backward compatible
```

### 7.2 Monitoring Requirements

```yaml
Required Dashboards:
  - Service health (error rate, latency, throughput)
  - Database performance
  - Cache hit rates
  - Business metrics (signups, transactions, etc.)

Alerting:
  - Critical: Page on-call (< 5 min response)
  - High: Slack notification (< 30 min response)
  - Medium: Email notification (< 2 hour response)

On-Call Rotation:
  - 24/7 coverage required
  - 1-week rotations
  - Escalation path documented
```

---

**Document Maintenance**: Review quarterly or after major architecture changes  
**Approval Required**: CTO for all exceptions to these standards  
**Version Control**: All changes tracked in Git with approval workflow