# System Architecture - Final Sections
## Personal Financial Management Application

**Sections**: 8-14 - Data Architecture, Security, Infrastructure, Deployment, Monitoring  
**Last Updated**: December 2025

---

## 8. Data Architecture

### 8.1 Database Design

**Primary Database**: PostgreSQL 15+ (AWS RDS Multi-AZ)

**Key Design Principles**:
- Normalized schema for data integrity
- Partitioning for large tables (transactions by month)
- Read replicas for analytics queries
- Soft deletes for audit trail
- UUID primary keys for distributed systems

**Core Tables** (Simplified):
```sql
-- Users & Authentication
users, sessions, mfa_devices, password_resets

-- Financial Data
bank_accounts, transactions, categories, merchant_rules

-- Budgeting
budgets, budget_categories

-- Bill Splitting
bill_splits, split_participants, split_items, settlement_transactions

-- Household
households, household_members, household_budgets, 
household_expenses, household_contributions

-- Goals & Analytics
savings_goals, goal_contributions, recurring_transactions,
user_insights, recommendations

-- Notifications & Subscriptions
notifications, notification_preferences, push_devices,
subscriptions, payment_methods, invoices
```

**Partitioning Strategy**:
```sql
-- Partition transactions by month
CREATE TABLE transactions_2025_01 PARTITION OF transactions
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE transactions_2025_02 PARTITION OF transactions
  FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
```

**Indexing Strategy**:
```sql
-- Frequently queried columns
CREATE INDEX idx_transactions_user_date 
  ON transactions(user_id, date DESC);
  
CREATE INDEX idx_transactions_category 
  ON transactions(category_id, date);
  
CREATE INDEX idx_transactions_merchant 
  ON transactions(merchant);
  
-- Full-text search
CREATE INDEX idx_transactions_search 
  ON transactions USING gin(to_tsvector('english', description));
```

### 8.2 Caching Strategy

**Redis Cache Layers**:

**Session Cache** (TTL: 1 hour):
```
Key: session:{user_id}
Value: { user_data, permissions }
```

**Transaction List Cache** (TTL: 5 minutes):
```
Key: transactions:{user_id}:recent
Value: [ transaction_objects ]
```

**Budget Progress Cache** (TTL: 1 hour):
```
Key: budget:{budget_id}:progress
Value: { spent, remaining, percent_used }
```

**ML Model Cache** (TTL: 24 hours):
```
Key: categorization:{merchant_hash}
Value: { category_id, confidence }
```

**Cache Invalidation**:
- Write-through for critical data
- TTL-based expiration for analytics
- Event-driven invalidation (transaction created → invalidate budget cache)

### 8.3 Data Warehouse

**Purpose**: Analytics, reporting, ML training

**Technology**: AWS Redshift / Google BigQuery

**ETL Pipeline**:
```
PostgreSQL → Daily Batch → S3 → Redshift
              (3 AM UTC)

Tables:
- fact_transactions
- fact_budget_performance  
- fact_user_engagement
- dim_users
- dim_categories
- dim_time
```

**Analytics Queries**:
- User cohort analysis
- Spending trend analysis
- Feature adoption metrics
- Retention analysis
- ML model training datasets

---

## 9. Security Architecture

### 9.1 Security Layers

**Defense in Depth**:
```
Layer 1: Network (VPC, Security Groups, NACLs)
Layer 2: Application (API Gateway, WAF)
Layer 3: Authentication (JWT, MFA)
Layer 4: Authorization (RBAC, Permissions)
Layer 5: Data (Encryption at rest/transit)
Layer 6: Monitoring (SIEM, Alerting)
```

### 9.2 Encryption

**Data at Rest**:
- Database: AES-256 encryption (RDS encryption)
- S3 Objects: SSE-S3 or SSE-KMS
- Sensitive fields: Application-level encryption
  - Bank tokens: Encrypted with AWS KMS
  - SSNs (future): Field-level encryption

**Data in Transit**:
- TLS 1.3 for all API communication
- Certificate pinning in mobile apps
- End-to-end encryption for sensitive operations

**Encryption Implementation**:
```typescript
// Sensitive data encryption
import { KMS } from 'aws-sdk';

async function encryptSensitiveData(data: string): Promise<string> {
  const kms = new KMS();
  const encrypted = await kms.encrypt({
    KeyId: process.env.KMS_KEY_ID,
    Plaintext: Buffer.from(data)
  }).promise();
  return encrypted.CiphertextBlob.toString('base64');
}
```

### 9.3 Authentication & Authorization

**JWT Structure**:
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "permissions": [
    "read:own_transactions",
    "write:own_transactions",
    "admin:household:xyz"
  ],
  "iat": 1640000000,
  "exp": 1640003600
}
```

**Permission Model**:
```
Users → Roles → Permissions

Permissions:
- read:transactions
- write:transactions
- delete:transactions
- read:budgets
- write:budgets
- admin:household:{id}
- member:household:{id}
```

**Authorization Check**:
```typescript
function requirePermission(permission: string) {
  return (req, res, next) => {
    const userPermissions = req.user.permissions;
    if (!userPermissions.includes(permission)) {
      return res.status(403).json({ 
        error: 'Insufficient permissions' 
      });
    }
    next();
  };
}

// Usage
app.get('/api/v1/transactions', 
  authenticate(),
  requirePermission('read:transactions'),
  getTransactions
);
```

### 9.4 Security Best Practices

**Input Validation**:
```typescript
import { z } from 'zod';

const transactionSchema = z.object({
  amount: z.number().positive().max(1000000),
  merchant: z.string().min(1).max(255),
  date: z.string().datetime(),
  category_id: z.string().uuid()
});

// Validate all inputs
const validated = transactionSchema.parse(req.body);
```

**SQL Injection Prevention**:
- Use parameterized queries (never string concatenation)
- ORM with proper escaping (TypeORM/Prisma)

**XSS Prevention**:
- Content Security Policy headers
- Output encoding
- React auto-escaping

**CSRF Prevention**:
- SameSite cookies
- CSRF tokens for state-changing operations

---

## 10. Infrastructure Architecture

### 10.1 AWS Infrastructure

**VPC Configuration**:
```
VPC: 10.0.0.0/16

Public Subnets (Multi-AZ):
- us-east-1a: 10.0.1.0/24 (ALB, NAT Gateway)
- us-east-1b: 10.0.2.0/24 (ALB, NAT Gateway)

Private Subnets (Multi-AZ):
- us-east-1a: 10.0.10.0/24 (ECS containers)
- us-east-1b: 10.0.11.0/24 (ECS containers)

Database Subnets (Multi-AZ):
- us-east-1a: 10.0.20.0/24 (RDS Primary)
- us-east-1b: 10.0.21.0/24 (RDS Replica)
```

**Security Groups**:
```
ALB Security Group:
  Inbound: 443 from 0.0.0.0/0
  Outbound: All to App SG

App Security Group:
  Inbound: 8080 from ALB SG
  Outbound: 5432 to DB SG, 6379 to Redis SG, All to 0.0.0.0/0

DB Security Group:
  Inbound: 5432 from App SG
  Outbound: None

Redis Security Group:
  Inbound: 6379 from App SG
  Outbound: None
```

### 10.2 Container Architecture

**ECS Configuration**:
```yaml
# Task Definition (per service)
family: transaction-service
network_mode: awsvpc
requires_compatibilities: [FARGATE]
cpu: 1024 # 1 vCPU
memory: 2048 # 2 GB

containers:
  - name: transaction-service
    image: 123456789.dkr.ecr.us-east-1.amazonaws.com/transaction-service:v1.2.3
    port_mappings:
      - container_port: 8080
        protocol: tcp
    environment:
      - NODE_ENV: production
      - DB_HOST: rds-endpoint
    secrets:
      - name: DB_PASSWORD
        valueFrom: arn:aws:secretsmanager:...
    health_check:
      command: ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"]
      interval: 30
      timeout: 5
      retries: 3
```

**Auto-Scaling**:
```yaml
# Service Auto-Scaling
min_capacity: 2
max_capacity: 20

scaling_policies:
  - type: TargetTrackingScaling
    metric: CPUUtilization
    target: 70%
  
  - type: TargetTrackingScaling
    metric: RequestCountPerTarget
    target: 1000
```

### 10.3 CDN & Static Assets

**CloudFront Distribution**:
```
Origin: S3 bucket (static assets)
Alternate Domains: cdn.financeapp.com
SSL Certificate: ACM certificate
Cache Behaviors:
  - /images/*: Cache for 1 year
  - /js/*: Cache for 1 day
  - /api/*: No cache (proxy to ALB)

Geo-Restriction: None
WAF: Enabled (AWS WAF rules)
```

---

## 11. Deployment Architecture

### 11.1 CI/CD Pipeline

**GitHub Actions Workflow**:
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Tests
        run: npm test
      - name: Run Security Scan
        run: npm audit

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker Image
        run: docker build -t transaction-service:${{ github.sha }} .
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin
          docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/transaction-service:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Update ECS Service
        run: |
          aws ecs update-service \
            --cluster production \
            --service transaction-service \
            --force-new-deployment \
            --task-definition transaction-service:${{ github.sha }}
      
      - name: Wait for Deployment
        run: aws ecs wait services-stable --cluster production --services transaction-service
```

### 11.2 Deployment Strategy

**Blue-Green Deployment**:
```
1. Deploy new version (Green) alongside current (Blue)
2. Run smoke tests on Green
3. Gradually shift traffic: 10% → 50% → 100%
4. Monitor error rates and latency
5. Rollback if error rate > 1% or latency > 2x baseline
6. Keep Blue for 24 hours before termination
```

**Database Migrations**:
```typescript
// Backward-compatible migrations
// 1. Add new column (nullable)
ALTER TABLE transactions ADD COLUMN new_field VARCHAR(255);

// 2. Deploy code that writes to both old and new
// 3. Backfill data
UPDATE transactions SET new_field = old_field WHERE new_field IS NULL;

// 4. Make column non-nullable
ALTER TABLE transactions ALTER COLUMN new_field SET NOT NULL;

// 5. Deploy code that reads from new column only
// 6. Drop old column
ALTER TABLE transactions DROP COLUMN old_field;
```

### 11.3 Environment Management

**Environments**:
```
Development (dev)
- Purpose: Active development
- Data: Synthetic/anonymized
- Scale: Minimal (1 instance per service)

Staging (staging)
- Purpose: Pre-production testing
- Data: Production-like (anonymized snapshot)
- Scale: ~25% of production

Production (prod)
- Purpose: Live user traffic
- Data: Real user data
- Scale: Auto-scaling 2-20 instances
```

---

## 12. Monitoring & Observability

### 12.1 Logging

**Structured Logging**:
```typescript
import winston from 'winston';

const logger = winston.createLogger({
  format: winston.format.json(),
  defaultMeta: { 
    service: 'transaction-service',
    environment: process.env.NODE_ENV 
  },
  transports: [
    new winston.transports.Console(),
    new winston.transports.CloudWatch({
      logGroupName: '/aws/ecs/transaction-service'
    })
  ]
});

// Usage
logger.info('Transaction created', {
  user_id: '123',
  transaction_id: '456',
  amount: 50.00,
  duration_ms: 120
});
```

**Log Aggregation**: AWS CloudWatch Logs → ElasticSearch → Kibana

### 12.2 Metrics

**Key Metrics Tracked**:
```
Application Metrics:
- Request rate (req/sec)
- Response time (p50, p95, p99)
- Error rate (%)
- Active users
- Transaction volume

Business Metrics:
- User signups
- Premium conversions
- Bank connections
- Transactions synced
- Bills split

Infrastructure Metrics:
- CPU utilization
- Memory usage
- Network I/O
- Database connections
- Cache hit rate
```

**DataDog Dashboard**:
```
Service Health:
  - Error rate by service
  - Latency percentiles
  - Throughput (req/sec)

Database Performance:
  - Query duration
  - Connection pool usage
  - Slow query log

Cache Performance:
  - Hit rate
  - Eviction rate
  - Memory usage

Business KPIs:
  - Daily active users
  - Transaction sync success rate
  - Budget alert delivery rate
```

### 12.3 Alerting

**Alert Rules**:
```yaml
alerts:
  - name: High Error Rate
    condition: error_rate > 1% for 5 minutes
    severity: critical
    notify: pagerduty, slack

  - name: High Latency
    condition: p95_latency > 1000ms for 10 minutes
    severity: warning
    notify: slack

  - name: Database Connection Pool Exhausted
    condition: db_connections > 90% for 5 minutes
    severity: critical
    notify: pagerduty

  - name: Cache Hit Rate Low
    condition: cache_hit_rate < 70% for 15 minutes
    severity: warning
    notify: slack

  - name: Failed Payment Processor
    condition: stripe_errors > 10 in 5 minutes
    severity: critical
    notify: pagerduty, slack
```

### 12.4 Distributed Tracing

**AWS X-Ray Integration**:
```typescript
import AWSXRay from 'aws-xray-sdk';

// Instrument HTTP clients
const http = AWSXRay.captureHTTPs(require('http'));

// Instrument database calls
const postgres = AWSXRay.capturePostgres(require('pg'));

// Custom subsegments
app.get('/api/v1/transactions', async (req, res) => {
  const segment = AWSXRay.getSegment();
  const subsegment = segment.addNewSubsegment('categorize');
  
  try {
    const transactions = await getTransactions(req.user.id);
    subsegment.close();
    res.json({ data: transactions });
  } catch (error) {
    subsegment.addError(error);
    subsegment.close();
    throw error;
  }
});
```

---

## 13. Disaster Recovery & Business Continuity

### 13.1 Backup Strategy

**Database Backups**:
```
Automated Daily Backups:
  - RDS automated backups
  - Retention: 30 days
  - Window: 3:00 AM - 4:00 AM UTC

Manual Snapshots:
  - Before major deployments
  - Retention: 90 days

Point-in-Time Recovery:
  - Enabled (5-minute RPO)
```

**Application Data Backups**:
```
S3 Versioning: Enabled
S3 Cross-Region Replication: us-east-1 → us-west-2
Retention: 90 days
```

### 13.2 Disaster Recovery Plan

**RTO/RPO Targets**:
```
Critical Services (Transaction, Auth):
  - RTO: 1 hour
  - RPO: 5 minutes

Non-Critical Services (Analytics):
  - RTO: 4 hours
  - RPO: 1 hour
```

**DR Procedures**:
```
1. Database Failure:
   - Automatic failover to read replica (5 min)
   - Promote replica to primary
   - Create new replica

2. Region Failure:
   - Activate DR region (us-west-2)
   - Route 53 health check triggers failover
   - Restore from latest backup

3. Application Failure:
   - Auto-scaling creates new instances
   - Load balancer routes around failed instances
   - Alert on-call engineer
```

---

## 14. Performance Optimization

### 14.1 Database Optimization

**Query Optimization**:
```sql
-- Bad: N+1 query
SELECT * FROM transactions WHERE user_id = '123';
-- Then for each transaction:
SELECT * FROM categories WHERE id = transaction.category_id;

-- Good: JOIN
SELECT t.*, c.* 
FROM transactions t
JOIN categories c ON t.category_id = c.id
WHERE t.user_id = '123';
```

**Connection Pooling**:
```typescript
const pool = new Pool({
  max: 20, // max connections
  min: 5,  // min connections
  idle: 10000, // idle timeout (ms)
  acquire: 30000, // acquire timeout (ms)
});
```

### 14.2 API Optimization

**Response Compression**:
```typescript
import compression from 'compression';
app.use(compression({ threshold: 1024 })); // Compress responses >1KB
```

**Pagination**:
```typescript
// Cursor-based pagination for large datasets
GET /api/v1/transactions?cursor=encoded_cursor&limit=50

// Response includes next cursor
{
  "data": [...],
  "next_cursor": "encoded_cursor_for_next_page"
}
```

**Field Selection**:
```typescript
// Allow clients to request only needed fields
GET /api/v1/transactions?fields=id,date,amount,merchant

// Reduces response size and database load
```

---

## 15. Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React Native, React | Mobile and web UI |
| **Backend** | Node.js, TypeScript | Application logic |
| **API** | Express.js, REST | API framework |
| **Database** | PostgreSQL | Primary data store |
| **Cache** | Redis | Session and data caching |
| **Object Storage** | AWS S3 | Files and images |
| **Container** | Docker, ECS/Fargate | Application deployment |
| **Load Balancer** | AWS ALB | Traffic distribution |
| **CDN** | CloudFront | Static asset delivery |
| **Message Queue** | AWS SQS | Async processing |
| **Monitoring** | DataDog, CloudWatch | Observability |
| **Error Tracking** | Sentry | Error monitoring |
| **Analytics** | Mixpanel, Segment | User analytics |
| **Payments** | Stripe | Payment processing |
| **Bank APIs** | Plaid, Yodlee | Bank integration |
| **Push Notifications** | Firebase, APNS | Mobile notifications |
| **Email** | SendGrid | Email delivery |
| **SMS** | Twilio | SMS delivery |
| **CI/CD** | GitHub Actions | Deployment automation |
| **IaC** | Terraform | Infrastructure provisioning |

---

**End of System Architecture Document**

**Total Sections**: 15  
**Document Owner**: Engineering Leadership  
**Review Cycle**: Quarterly  
**Next Review**: March 2026