# System Architecture Document
## Personal Financial Management Application

**Document Owner**: Engineering Leadership Team  
**Last Updated**: December 2025  
**Document Status**: Active  
**Version**: 2.0  
**Approved By**: CTO, VP Engineering

---

## Table of Contents

1. Executive Summary
2. System Overview
3. Architecture Principles & Design Philosophy
4. High-Level Architecture
5. System Components
6. Services & Modules
7. Interfaces & APIs
8. Data Architecture
9. Infrastructure Architecture
10. Security Architecture
11. Scalability & Performance
12. Dependencies & Third-Party Integrations
13. Deployment Architecture
14. Disaster Recovery & Business Continuity
15. Monitoring & Observability
16. Appendices

---

## 1. Executive Summary

### 1.1 Document Purpose

This document describes the technical architecture of our personal financial management application, a unified platform that enables users to manage personal finances, split bills with friends, coordinate household budgets, and receive intelligent financial recommendations.

The architecture is designed to support:
- **Current scale**: 150,000 monthly active users
- **Target scale**: 500,000 MAU by Q4 2026, 1M+ by Q4 2027
- **High availability**: 99.9% uptime SLA
- **Performance**: <500ms API response time (p95)
- **Security**: SOC 2 Type II compliant, bank-grade encryption

### 1.2 Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **Microservices Architecture** | Enables independent scaling, team autonomy, and resilience |
| **Cloud-Native (AWS)** | Scalability, managed services, global reach |
| **React Native for Mobile** | Single codebase for iOS/Android, faster development |
| **PostgreSQL for Primary DB** | ACID compliance for financial data, proven reliability |
| **Redis for Caching** | Sub-millisecond latency for frequently accessed data |
| **REST APIs** | Standard, well-understood, easy to integrate |
| **Event-Driven Architecture** | Loose coupling, real-time updates, async processing |

### 1.3 System Characteristics

- **Availability**: 99.9% uptime (8.76 hours downtime/year max)
- **Scalability**: Auto-scaling to handle 10x traffic spikes
- **Performance**: p95 API latency <500ms, p99 <1000ms
- **Security**: End-to-end encryption, SOC 2 Type II compliant
- **Data Consistency**: Eventual consistency with conflict resolution
- **Multi-tenancy**: Logical isolation per user/household

---

## 2. System Overview

### 2.1 System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        EXTERNAL ACTORS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │   iOS    │  │ Android  │  │   Web    │  │  Admin   │       │
│  │   App    │  │   App    │  │  Portal  │  │  Portal  │       │
│  └─────┬────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘       │
│        │             │              │             │             │
└────────┼─────────────┼──────────────┼─────────────┼─────────────┘
         │             │              │             │
         └─────────────┴──────────────┴─────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │      API Gateway / Load Balancer    │
         │     (AWS ALB + API Gateway)         │
         └──────────────────┬──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │    PERSONAL FINANCE MANAGEMENT      │
         │         APPLICATION CORE            │
         │                                      │
         │  ┌────────────────────────────┐    │
         │  │  Microservices Layer       │    │
         │  │  - User Service            │    │
         │  │  - Transaction Service     │    │
         │  │  - Budget Service          │    │
         │  │  - Bill Split Service      │    │
         │  │  - Household Service       │    │
         │  │  - Analytics Service       │    │
         │  │  - Notification Service    │    │
         │  │  - ML/AI Service           │    │
         │  └────────────────────────────┘    │
         │                                      │
         │  ┌────────────────────────────┐    │
         │  │  Data Layer                │    │
         │  │  - PostgreSQL (Primary)    │    │
         │  │  - Redis (Cache)           │    │
         │  │  - S3 (Object Storage)     │    │
         │  └────────────────────────────┘    │
         │                                      │
         └──────────────────┬──────────────────┘
                            │
         ┌──────────────────▼──────────────────┐
         │    EXTERNAL INTEGRATIONS            │
         ├─────────────────────────────────────┤
         │  • Bank APIs (Plaid, Yodlee)        │
         │  • Payment Gateways (Stripe)        │
         │  • Notification Services            │
         │    - Firebase (Push)                │
         │    - SendGrid (Email)               │
         │    - Twilio (SMS)                   │
         │  • Analytics Platforms              │
         │    - Mixpanel, Segment              │
         │  • Monitoring & Logging             │
         │    - DataDog, Sentry                │
         └─────────────────────────────────────┘
```

### 2.2 Key System Capabilities

| Capability | Description |
|------------|-------------|
| **Financial Data Aggregation** | Connect to 10,000+ financial institutions via Plaid/Yodlee |
| **Transaction Processing** | Real-time sync, categorization, and analysis |
| **Budget Management** | Personal and household budget creation and tracking |
| **Bill Splitting** | Equal, custom, itemized, and percentage-based splitting |
| **Household Coordination** | Multi-user financial management with permissions |
| **Intelligent Analytics** | ML-powered insights and recommendations |
| **Real-Time Sync** | Multi-device synchronization with conflict resolution |
| **Notifications** | Push, email, SMS alerts for budgets, bills, payments |

---

## 3. Architecture Principles & Design Philosophy

### 3.1 Core Principles

**1. Security First**
- All data encrypted at rest (AES-256) and in transit (TLS 1.3)
- Zero-trust architecture with authentication on every request
- Principle of least privilege for all services and users
- Regular security audits and penetration testing

**2. Scalability by Design**
- Horizontal scaling for all stateless services
- Database partitioning and read replicas
- CDN for static assets and media
- Auto-scaling based on metrics

**3. High Availability**
- Multi-AZ deployment in AWS
- Redundancy at every layer
- Graceful degradation when dependencies fail
- Circuit breakers for external services

**4. Performance Optimization**
- Caching at multiple layers (CDN, Redis, application)
- Async processing for non-critical operations
- Database query optimization and indexing
- Lazy loading and pagination

**5. Maintainability**
- Microservices for separation of concerns
- Well-defined interfaces and contracts
- Comprehensive logging and monitoring
- Infrastructure as Code (IaC)

**6. Data Integrity**
- ACID transactions for critical financial operations
- Idempotency for all state-changing operations
- Audit logging for all financial transactions
- Backup and point-in-time recovery

### 3.2 Technology Stack

**Frontend**
- **Mobile**: React Native 0.73+
- **Web**: React 18+ with TypeScript
- **State Management**: Redux Toolkit
- **UI Components**: Custom component library + shadcn/ui
- **API Client**: Axios with interceptors

**Backend**
- **Language**: Node.js 18+ (TypeScript)
- **Framework**: Express.js / NestJS
- **API**: RESTful with OpenAPI 3.0 spec
- **Authentication**: JWT with refresh tokens
- **Real-time**: WebSockets (Socket.io)

**Data Storage**
- **Primary Database**: PostgreSQL 15+
- **Cache**: Redis 7+
- **Object Storage**: AWS S3
- **Search**: Elasticsearch (optional, future)
- **Data Warehouse**: AWS Redshift / BigQuery (analytics)

**Infrastructure**
- **Cloud Provider**: AWS
- **Container Orchestration**: Amazon ECS / EKS
- **Load Balancer**: AWS Application Load Balancer
- **CDN**: CloudFront
- **DNS**: Route 53
- **IaC**: Terraform

**DevOps & Monitoring**
- **CI/CD**: GitHub Actions / GitLab CI
- **Monitoring**: DataDog / New Relic
- **Logging**: CloudWatch + ELK Stack
- **Error Tracking**: Sentry
- **APM**: DataDog APM

**Third-Party Services**
- **Bank Aggregation**: Plaid (primary), Yodlee (fallback)
- **Payments**: Stripe
- **Push Notifications**: Firebase Cloud Messaging
- **Email**: SendGrid
- **SMS**: Twilio
- **Analytics**: Mixpanel, Segment

---

## 4. High-Level Architecture

### 4.1 Logical Architecture Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  iOS App          Android App         Web App       Admin Portal│
│  (React Native)   (React Native)      (React)       (React)     │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    API GATEWAY LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  • Authentication & Authorization (JWT validation)               │
│  • Rate Limiting & Throttling                                    │
│  • Request Routing & Load Balancing                             │
│  • API Versioning (v1, v2)                                      │
│  • Request/Response Transformation                              │
│  • SSL Termination                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                   APPLICATION LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   User       │  │ Transaction  │  │   Budget     │         │
│  │  Service     │  │   Service    │  │  Service     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ Bill Split   │  │  Household   │  │  Analytics   │         │
│  │  Service     │  │   Service    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │Notification  │  │    ML/AI     │  │  Payment     │         │
│  │  Service     │  │   Service    │  │  Service     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                   BUSINESS LOGIC LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  • Domain Models & Entities                                      │
│  • Business Rules & Validation                                   │
│  • Calculation Engines (splits, budgets, goals)                 │
│  • Workflow Orchestration                                        │
│  • Event Handling                                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     DATA ACCESS LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│  • Repository Pattern                                            │
│  • ORM (TypeORM / Prisma)                                       │
│  • Query Optimization                                            │
│  • Transaction Management                                        │
│  • Caching Strategy                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    DATA STORAGE LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  PostgreSQL  │  │    Redis     │  │     S3       │         │
│  │  (Primary)   │  │   (Cache)    │  │  (Objects)   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  CROSS-CUTTING CONCERNS                          │
├─────────────────────────────────────────────────────────────────┤
│  • Logging & Monitoring                                          │
│  • Error Handling & Retry Logic                                 │
│  • Security & Encryption                                         │
│  • Configuration Management                                      │
│  • Event Bus / Message Queue                                    │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Physical Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         AWS CLOUD                                │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    VPC (Virtual Private Cloud)          │    │
│  │                                                          │    │
│  │  ┌──────────────────────────────────────────────────┐  │    │
│  │  │          PUBLIC SUBNET (Multi-AZ)                │  │    │
│  │  │                                                    │  │    │
│  │  │  ┌──────────────┐        ┌──────────────┐       │  │    │
│  │  │  │     ALB      │        │  CloudFront  │       │  │    │
│  │  │  │(Load Balancer│        │     CDN      │       │  │    │
│  │  │  └──────┬───────┘        └──────────────┘       │  │    │
│  │  │         │                                          │  │    │
│  │  │  ┌──────▼───────┐        ┌──────────────┐       │  │    │
│  │  │  │ API Gateway  │        │   Route 53   │       │  │    │
│  │  │  │              │        │     DNS      │       │  │    │
│  │  │  └──────────────┘        └──────────────┘       │  │    │
│  │  └──────────────────────────────────────────────────┘  │    │
│  │                                                          │    │
│  │  ┌──────────────────────────────────────────────────┐  │    │
│  │  │         PRIVATE SUBNET (Multi-AZ)                │  │    │
│  │  │                                                    │  │    │
│  │  │  ┌─────────────────────────────────────────┐    │  │    │
│  │  │  │   ECS / EKS Cluster (Container Hosts)   │    │  │    │
│  │  │  │                                           │    │  │    │
│  │  │  │  [User Svc]  [Transaction Svc]          │    │  │    │
│  │  │  │  [Budget Svc] [BillSplit Svc]           │    │  │    │
│  │  │  │  [Household Svc] [Analytics Svc]        │    │  │    │
│  │  │  │  [Notification Svc] [ML Svc]            │    │  │    │
│  │  │  │                                           │    │  │    │
│  │  │  └─────────────────────────────────────────┘    │  │    │
│  │  │                                                    │  │    │
│  │  │  ┌──────────────┐        ┌──────────────┐       │  │    │
│  │  │  │ ElastiCache  │        │     SQS      │       │  │    │
│  │  │  │   (Redis)    │        │ Message Queue│       │  │    │
│  │  │  └──────────────┘        └──────────────┘       │  │    │
│  │  └──────────────────────────────────────────────────┘  │    │
│  │                                                          │    │
│  │  ┌──────────────────────────────────────────────────┐  │    │
│  │  │       DATABASE SUBNET (Multi-AZ)                 │  │    │
│  │  │                                                    │  │    │
│  │  │  ┌──────────────┐        ┌──────────────┐       │  │    │
│  │  │  │     RDS      │        │  RDS Read    │       │  │    │
│  │  │  │ PostgreSQL   │───────▶│   Replica    │       │  │    │
│  │  │  │  (Primary)   │        │              │       │  │    │
│  │  │  └──────────────┘        └──────────────┘       │  │    │
│  │  │                                                    │  │    │
│  │  └──────────────────────────────────────────────────┘  │    │
│  │                                                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌──────────────┐        ┌──────────────┐                      │
│  │      S3      │        │  CloudWatch  │                      │
│  │(Object Store)│        │  Monitoring  │                      │
│  └──────────────┘        └──────────────┘                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

                  ┌──────────────────────────┐
                  │  EXTERNAL SERVICES       │
                  │  • Plaid / Yodlee        │
                  │  • Stripe                │
                  │  • SendGrid / Twilio     │
                  │  • Firebase              │
                  └──────────────────────────┘
```

---

## 5. System Components

### 5.1 Frontend Components

#### 5.1.1 Mobile Applications (iOS & Android)

**Technology**: React Native 0.73+

**Key Modules**:
```
mobile-app/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── common/          # Buttons, inputs, cards
│   │   ├── charts/          # Financial charts
│   │   └── forms/           # Form components
│   ├── screens/             # Screen components
│   │   ├── auth/            # Login, signup
│   │   ├── dashboard/       # Home dashboard
│   │   ├── transactions/    # Transaction list/detail
│   │   ├── budgets/         # Budget management
│   │   ├── splits/          # Bill splitting
│   │   ├── household/       # Household management
│   │   └── settings/        # User settings
│   ├── navigation/          # React Navigation config
│   ├── services/            # API clients
│   ├── store/               # Redux store
│   ├── utils/               # Helper functions
│   └── hooks/               # Custom React hooks
├── ios/                     # iOS-specific code
└── android/                 # Android-specific code
```

**Responsibilities**:
- User interface rendering
- Local state management
- API communication
- Offline data persistence
- Push notification handling
- Biometric authentication
- Camera/photo integration

**Dependencies**:
- React Navigation (routing)
- Redux Toolkit (state management)
- Axios (HTTP client)
- AsyncStorage (local storage)
- React Native Firebase (push notifications)
- React Native Biometrics (fingerprint/face)

#### 5.1.2 Web Application

**Technology**: React 18+ with TypeScript

**Structure**: Similar to mobile app but optimized for desktop:
- Responsive layouts (320px to 4K)
- Keyboard navigation
- Desktop-specific interactions (hover states, right-click menus)
- Enhanced data visualization (larger charts, tables)

### 5.2 Backend Components

#### 5.2.1 API Gateway

**Technology**: AWS API Gateway + Custom Express middleware

**Responsibilities**:
- Request routing to appropriate microservices
- Authentication & authorization (JWT validation)
- Rate limiting (per user, per IP)
- Request/response transformation
- API versioning (v1, v2)
- CORS handling
- SSL/TLS termination

**Configuration**:
```yaml
rate_limits:
  authenticated_user: 1000 requests/minute
  anonymous: 100 requests/minute
  ip_based: 500 requests/minute

routes:
  /api/v1/auth/*: auth-service
  /api/v1/users/*: user-service
  /api/v1/transactions/*: transaction-service
  /api/v1/budgets/*: budget-service
  /api/v1/splits/*: billsplit-service
  /api/v1/households/*: household-service
  /api/v1/analytics/*: analytics-service
```

#### 5.2.2 Authentication Service

**Responsibilities**:
- User registration and login
- JWT token generation and validation
- Refresh token management
- Multi-factor authentication (SMS, TOTP)
- OAuth integration (Google, Apple)
- Password reset flows
- Session management

**Endpoints**:
```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/reset-password
POST   /api/v1/auth/mfa/setup
POST   /api/v1/auth/mfa/verify
GET    /api/v1/auth/me
```

**Database Tables**:
- `users` - User credentials and profile
- `sessions` - Active sessions
- `mfa_devices` - MFA configuration
- `password_resets` - Password reset tokens

---

## 6. Services & Modules

### 6.1 User Service

**Purpose**: Manage user profiles, preferences, and settings

**Core Functions**:
- User profile CRUD operations
- Preference management (notifications, privacy, display)
- Account settings (email, password, linked accounts)
- User verification and KYC (future)
- Data export (GDPR compliance)
- Account deletion

**API Endpoints**:
```
GET    /api/v1/users/:id
PUT    /api/v1/users/:id
DELETE /api/v1/users/:id
GET    /api/v1/users/:id/preferences
PUT    /api/v1/users/:id/preferences
POST   /api/v1/users/:id/export-data
```

**Database Schema**:
```sql
users
├── id (UUID, PK)
├── email (VARCHAR, UNIQUE)
├── password_hash (VARCHAR)
├── first_name (VARCHAR)
├── last_name (VARCHAR)
├── phone (VARCHAR)
├── created_at (TIMESTAMP)
├── updated_at (TIMESTAMP)
└── deleted_at (TIMESTAMP, nullable)

user_preferences
├── user_id (UUID, FK)
├── notification_settings (JSONB)
├── privacy_settings (JSONB)
├── display_preferences (JSONB)
└── updated_at (TIMESTAMP)
```

---

### 6.2 Transaction Service

**Purpose**: Core financial data management - syncing, categorization, and CRUD

**Core Functions**:
- Bank account connection management
- Transaction sync orchestration
- Transaction CRUD operations
- Automatic categorization (ML integration)
- Manual categorization and recategorization
- Transaction search and filtering
- Recurring transaction detection

**API Endpoints**:
```
GET    /api/v1/transactions
GET    /api/v1/transactions/:id
POST   /api/v1/transactions (manual entry)
PUT    /api/v1/transactions/:id
DELETE /api/v1/transactions/:id
POST   /api/v1/transactions/:id/categorize
GET    /api/v1/transactions/search

POST   /api/v1/accounts/connect (initiate bank connection)
GET    /api/v1/accounts
GET    /api/v1/accounts/:id
DELETE /api/v1/accounts/:id (disconnect)
POST   /api/v1/accounts/:id/sync (manual sync)
```

**Database Schema**:
```sql
bank_accounts
├── id (UUID, PK)
├── user_id (UUID, FK)
├── institution_id (VARCHAR)
├── account_type (ENUM: checking, savings, credit)
├── account_name (VARCHAR)
├── mask (VARCHAR, last 4 digits)
├── balance (DECIMAL)
├── currency (VARCHAR)
├── plaid_account_id (VARCHAR)
├── plaid_access_token (VARCHAR, encrypted)
├── last_sync (TIMESTAMP)
├── sync_status (ENUM: success, pending, error)
└── created_at (TIMESTAMP)

transactions
├── id (UUID, PK)
├── user_id (UUID, FK)
├── account_id (UUID, FK)
├── date (DATE)
├── amount (DECIMAL)
├── merchant (VARCHAR)
├── description (TEXT)
├── category_id (UUID, FK)
├── type (ENUM: debit, credit)
├── status (ENUM: pending, posted, reconciled)
├── is_manual (BOOLEAN)
├── categorization_confidence (DECIMAL)
├── plaid_transaction_id (VARCHAR)
├── created_at (TIMESTAMP)
└── updated_at (TIMESTAMP)

categories
├── id (UUID, PK)
├── name (VARCHAR)
├── parent_id (UUID, FK, nullable)
├── icon (VARCHAR)
├── color (VARCHAR)
└── is_system (BOOLEAN)

merchant_rules
├── id (UUID, PK)
├── user_id (UUID, FK)
├── merchant_pattern (VARCHAR)
├── category_id (UUID, FK)
└── created_at (TIMESTAMP)
```

**External Dependencies**:
- Plaid API (primary bank aggregation)
- Yodlee API (fallback bank aggregation)
- ML Service (categorization)

---

### 6.3 Budget Service

**Purpose**: Budget creation, tracking, and alerts

**Core Functions**:
- Budget CRUD operations
- Budget period management (monthly, bi-weekly, custom)
- Spending calculation against budgets
- Budget alert generation (75%, 90%, 100%, projected)
- Budget rollover logic
- Budget templates and suggestions

**API Endpoints**:
```
GET    /api/v1/budgets
POST   /api/v1/budgets
GET    /api/v1/budgets/:id
PUT    /api/v1/budgets/:id
DELETE /api/v1/budgets/:id
GET    /api/v1/budgets/:id/progress
GET    /api/v1/budgets/suggestions
POST   /api/v1/budgets/:id/rollover
```

**Database Schema**:
```sql
budgets
├── id (UUID, PK)
├── user_id (UUID, FK)
├── name (VARCHAR)
├── period_type (ENUM: monthly, bi-weekly, custom)
├── start_date (DATE)
├── end_date (DATE)
├── created_at (TIMESTAMP)
└── updated_at (TIMESTAMP)

budget_categories
├── id (UUID, PK)
├── budget_id (UUID, FK)
├── category_id (UUID, FK)
├── limit_amount (DECIMAL)
├── spent_amount (DECIMAL)
├── alert_75_sent (BOOLEAN)
├── alert_90_sent (BOOLEAN)
├── alert_100_sent (BOOLEAN)
└── alert_projected_sent (BOOLEAN)
```

**Event Publications**:
- `budget.threshold.reached` (75%, 90%, 100%)
- `budget.projected.overspend`
- `budget.period.ended`

---

### 6.4 Bill Split Service

**Purpose**: Bill splitting calculations, settlement tracking, and optimization

**Core Functions**:
- Split creation (equal, custom, percentage, itemized)
- Split calculation with rounding logic
- Participant management
- Settlement tracking
- Settlement optimization algorithm
- Payment reminders
- Split history and archiving

**API Endpoints**:
```
GET    /api/v1/splits
POST   /api/v1/splits
GET    /api/v1/splits/:id
PUT    /api/v1/splits/:id
DELETE /api/v1/splits/:id
POST   /api/v1/splits/:id/send
POST   /api/v1/splits/:id/participants/:participantId/mark-paid
POST   /api/v1/splits/:id/settle
GET    /api/v1/splits/:id/settlement-plan
POST   /api/v1/splits/:id/remind
```

**Database Schema**:
```sql
bill_splits
├── id (UUID, PK)
├── creator_id (UUID, FK)
├── title (VARCHAR)
├── total_amount (DECIMAL)
├── tax (DECIMAL, nullable)
├── tip (DECIMAL, nullable)
├── split_type (ENUM: equal, custom, percentage, itemized)
├──