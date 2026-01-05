# System Architecture - Services & Modules
## Personal Financial Management Application

**Section**: 6 - Complete Services & Modules Documentation  
**Last Updated**: December 2025

---

## 6.4 Bill Split Service (Continued)

**Database Schema** (continued):
```sql
bill_splits
├── id (UUID, PK)
├── creator_id (UUID, FK)
├── title (VARCHAR)
├── total_amount (DECIMAL)
├── tax (DECIMAL, nullable)
├── tip (DECIMAL, nullable)
├── split_type (ENUM: equal, custom, percentage, itemized)
├── status (ENUM: draft, sent, partially_paid, settled, cancelled)
├── created_at (TIMESTAMP)
├── updated_at (TIMESTAMP)
└── settled_at (TIMESTAMP, nullable)

split_participants
├── id (UUID, PK)
├── split_id (UUID, FK)
├── user_id (UUID, FK, nullable) -- null if not registered
├── name (VARCHAR)
├── email (VARCHAR, nullable)
├── phone (VARCHAR, nullable)
├── amount_owed (DECIMAL)
├── amount_paid (DECIMAL)
├── payment_status (ENUM: pending, paid)
├── payment_method (VARCHAR, nullable)
├── payment_date (TIMESTAMP, nullable)
└── created_at (TIMESTAMP)

split_items (for itemized splits)
├── id (UUID, PK)
├── split_id (UUID, FK)
├── name (VARCHAR)
├── price (DECIMAL)
└── created_at (TIMESTAMP)

split_item_assignments
├── split_item_id (UUID, FK)
├── participant_id (UUID, FK)
└── PRIMARY KEY (split_item_id, participant_id)

settlement_transactions
├── id (UUID, PK)
├── split_id (UUID, FK)
├── from_participant_id (UUID, FK)
├── to_participant_id (UUID, FK)
├── amount (DECIMAL)
├── status (ENUM: pending, completed)
└── created_at (TIMESTAMP)
```

**Business Logic Components**:
- `SplitCalculator`: Handles all split calculation types
- `RoundingEngine`: Ensures exact total reconciliation
- `SettlementOptimizer`: Graph-based optimization algorithm
- `ReminderScheduler`: Smart reminder timing logic

**Event Publications**:
- `split.created`
- `split.sent`
- `split.participant.paid`
- `split.settled`
- `split.reminder.sent`

---

## 6.5 Household Service

**Purpose**: Multi-user household financial management with permissions

**Core Functions**:
- Household creation and management
- Member invitation and onboarding
- Permission management (admin, member, view-only, custom)
- Shared budget management
- Contribution tracking and equity calculation
- Household expense attribution
- Member activity audit logging

**API Endpoints**:
```
GET    /api/v1/households
POST   /api/v1/households
GET    /api/v1/households/:id
PUT    /api/v1/households/:id
DELETE /api/v1/households/:id

POST   /api/v1/households/:id/members/invite
GET    /api/v1/households/:id/members
PUT    /api/v1/households/:id/members/:memberId/permissions
DELETE /api/v1/households/:id/members/:memberId

GET    /api/v1/households/:id/budget
PUT    /api/v1/households/:id/budget
GET    /api/v1/households/:id/expenses
POST   /api/v1/households/:id/expenses
GET    /api/v1/households/:id/contributions
POST   /api/v1/households/:id/settle
```

**Database Schema**:
```sql
households
├── id (UUID, PK)
├── name (VARCHAR)
├── type (ENUM: family, roommates, partners, other)
├── created_by (UUID, FK -> users)
├── created_at (TIMESTAMP)
└── updated_at (TIMESTAMP)

household_members
├── id (UUID, PK)
├── household_id (UUID, FK)
├── user_id (UUID, FK)
├── role (ENUM: admin, member, view_only)
├── permissions (JSONB)
│   ├── can_view_budget (BOOLEAN)
│   ├── can_edit_budget (BOOLEAN)
│   ├── can_add_expenses (BOOLEAN)
│   ├── can_view_contributions (BOOLEAN)
│   └── can_invite_members (BOOLEAN)
├── income (DECIMAL, nullable) -- for equity calculations
├── joined_at (TIMESTAMP)
└── left_at (TIMESTAMP, nullable)

household_budgets
├── id (UUID, PK)
├── household_id (UUID, FK)
├── category_id (UUID, FK)
├── limit_amount (DECIMAL)
├── spent_amount (DECIMAL)
├── contribution_method (ENUM: equal, income_based, custom_ratios)
└── created_at (TIMESTAMP)

household_expenses
├── id (UUID, PK)
├── household_id (UUID, FK)
├── transaction_id (UUID, FK, nullable)
├── paid_by_member_id (UUID, FK)
├── amount (DECIMAL)
├── category_id (UUID, FK)
├── description (TEXT)
├── date (DATE)
└── created_at (TIMESTAMP)

household_contributions
├── household_id (UUID, FK)
├── member_id (UUID, FK)
├── expected_contribution (DECIMAL)
├── actual_paid (DECIMAL)
├── balance (DECIMAL) -- positive = overpaid, negative = owes
└── updated_at (TIMESTAMP)
└── PRIMARY KEY (household_id, member_id)

household_invitations
├── id (UUID, PK)
├── household_id (UUID, FK)
├── invited_by (UUID, FK)
├── email (VARCHAR)
├── phone (VARCHAR, nullable)
├── role (ENUM)
├── token (VARCHAR)
├── status (ENUM: pending, accepted, expired)
├── created_at (TIMESTAMP)
└── expires_at (TIMESTAMP)
```

**Business Logic Components**:
- `ContributionCalculator`: Income-based equity calculations
- `PermissionManager`: Role-based access control
- `ExpenseAttributor`: Automatic expense categorization as household
- `SettlementEngine`: Household balance settlement

**Event Publications**:
- `household.created`
- `household.member.invited`
- `household.member.joined`
- `household.member.removed`
- `household.expense.added`
- `household.budget.exceeded`

---

## 6.6 Analytics Service

**Purpose**: Data analysis, insights generation, and recommendations

**Core Functions**:
- Spending pattern analysis
- Trend detection and forecasting
- Anomaly detection
- Insight generation (day-of-week patterns, merchant concentration, subscriptions)
- Personalized recommendation engine
- Cash flow prediction
- Goal achievement probability modeling

**API Endpoints**:
```
GET    /api/v1/analytics/dashboard
GET    /api/v1/analytics/spending/patterns
GET    /api/v1/analytics/spending/trends
GET    /api/v1/analytics/spending/anomalies
GET    /api/v1/analytics/insights
GET    /api/v1/analytics/recommendations
GET    /api/v1/analytics/cash-flow/forecast?days=30
GET    /api/v1/analytics/subscriptions
GET    /api/v1/analytics/merchants/top
POST   /api/v1/analytics/reports/custom
GET    /api/v1/analytics/reports/:reportId
```

**Database Schema**:
```sql
analytics_cache
├── user_id (UUID, PK)
├── metric_type (VARCHAR, PK)
├── period (VARCHAR, PK) -- e.g., "2025-01"
├── data (JSONB)
└── calculated_at (TIMESTAMP)

user_insights
├── id (UUID, PK)
├── user_id (UUID, FK)
├── insight_type (ENUM: pattern, anomaly, subscription, merchant)
├── title (VARCHAR)
├── description (TEXT)
├── data (JSONB)
├── priority (ENUM: low, medium, high)
├── status (ENUM: active, dismissed, actioned)
├── created_at (TIMESTAMP)
└── expires_at (TIMESTAMP)

recommendations
├── id (UUID, PK)
├── user_id (UUID, FK)
├── recommendation_type (ENUM: savings, budget, subscription, spending)
├── title (VARCHAR)
├── description (TEXT)
├── potential_impact (DECIMAL) -- savings amount
├── priority_score (DECIMAL)
├── status (ENUM: active, dismissed, completed)
├── created_at (TIMESTAMP)
└── expires_at (TIMESTAMP)

recurring_transactions
├── id (UUID, PK)
├── user_id (UUID, FK)
├── merchant (VARCHAR)
├── category_id (UUID, FK)
├── frequency (ENUM: weekly, bi-weekly, monthly, quarterly, annual)
├── average_amount (DECIMAL)
├── is_variable_amount (BOOLEAN)
├── next_expected_date (DATE)
├── confidence (DECIMAL)
├── detected_at (TIMESTAMP)
└── last_verified (TIMESTAMP)
```

**Technology Stack**:
- **Data Processing**: Python (pandas, numpy)
- **Machine Learning**: scikit-learn, TensorFlow
- **Time Series**: Prophet (Facebook)
- **Data Warehouse**: AWS Redshift / BigQuery

**Business Logic Components**:
- `PatternAnalyzer`: Spending pattern detection
- `TrendForecaster`: Time series forecasting
- `AnomalyDetector`: Statistical anomaly detection
- `RecommendationEngine`: Prioritization and scoring
- `CashFlowPredictor`: ML-based cash flow forecasting
- `SubscriptionDetector`: Recurring payment identification

**Background Jobs**:
- Daily analytics calculation (runs at 3 AM)
- Weekly trend analysis
- Monthly comparison reports
- Recommendation refresh (daily)

---

## 6.7 Notification Service

**Purpose**: Multi-channel notification delivery and management

**Core Functions**:
- Push notification delivery (iOS, Android)
- Email notification delivery
- SMS notification delivery
- Notification preference management
- Notification scheduling and batching
- Digest creation (daily, weekly)
- Delivery tracking and analytics
- Notification fatigue prevention

**API Endpoints**:
```
GET    /api/v1/notifications
GET    /api/v1/notifications/:id
PUT    /api/v1/notifications/:id/read
DELETE /api/v1/notifications/:id
POST   /api/v1/notifications/read-all

GET    /api/v1/notifications/preferences
PUT    /api/v1/notifications/preferences

GET    /api/v1/notifications/devices
POST   /api/v1/notifications/devices (register device token)
DELETE /api/v1/notifications/devices/:deviceId
```

**Database Schema**:
```sql
notifications
├── id (UUID, PK)
├── user_id (UUID, FK)
├── type (ENUM: budget_alert, payment_reminder, split_invite, etc.)
├── title (VARCHAR)
├── message (TEXT)
├── data (JSONB) -- contextual data
├── priority (ENUM: low, medium, high, urgent)
├── channels (ARRAY[VARCHAR]) -- [push, email, sms]
├── status (ENUM: pending, sent, failed, cancelled)
├── read_at (TIMESTAMP, nullable)
├── created_at (TIMESTAMP)
└── sent_at (TIMESTAMP, nullable)

notification_preferences
├── user_id (UUID, PK)
├── budget_alerts (JSONB)
│   ├── enabled (BOOLEAN)
│   ├── channels (ARRAY)
│   └── quiet_hours (JSONB)
├── payment_reminders (JSONB)
├── split_notifications (JSONB)
├── household_updates (JSONB)
├── marketing (JSONB)
└── updated_at (TIMESTAMP)

push_devices
├── id (UUID, PK)
├── user_id (UUID, FK)
├── device_token (VARCHAR)
├── platform (ENUM: ios, android, web)
├── device_name (VARCHAR)
├── registered_at (TIMESTAMP)
└── last_active (TIMESTAMP)

notification_queue
├── id (UUID, PK)
├── notification_id (UUID, FK)
├── channel (ENUM: push, email, sms)
├── scheduled_for (TIMESTAMP)
├── attempts (INT)
├── status (ENUM: queued, processing, sent, failed)
└── created_at (TIMESTAMP)
```

**External Dependencies**:
- Firebase Cloud Messaging (push notifications)
- Apple Push Notification Service (iOS push)
- SendGrid (email)
- Twilio (SMS)

**Business Logic Components**:
- `NotificationRouter`: Determines appropriate channels
- `SchedulerEngine`: Optimal timing calculation
- `DigestBuilder`: Batches notifications into digests
- `FatiguePrevention`: Limits notification frequency
- `TemplateEngine`: Renders notification content
- `DeliveryTracker`: Tracks delivery status

**Message Queue Integration**:
- Uses AWS SQS for reliable delivery
- Dead letter queue for failed notifications
- Retry logic with exponential backoff

---

## 6.8 ML/AI Service

**Purpose**: Machine learning models for categorization, predictions, and recommendations

**Core Functions**:
- Transaction categorization (primary ML model)
- Merchant name normalization
- Spending pattern prediction
- Goal achievement probability
- Budget suggestion generation
- Cash flow forecasting
- Anomaly scoring
- Model training and versioning

**API Endpoints**:
```
POST   /api/v1/ml/categorize
       Input: { merchant, amount, date, description }
       Output: { category, confidence, alternatives[] }

POST   /api/v1/ml/predict/spending
       Input: { user_id, category, time_horizon }
       Output: { predicted_amount, confidence_interval }

POST   /api/v1/ml/predict/goal-achievement
       Input: { goal_id }
       Output: { probability, scenarios[] }

POST   /api/v1/ml/suggest/budget
       Input: { user_id }
       Output: { suggested_budgets[] }

POST   /api/v1/ml/normalize/merchant
       Input: { merchant_name }
       Output: { normalized_name, matched_merchant }
```

**Model Architecture**:

**Transaction Categorization Model**:
```
Type: Multi-class classification
Algorithm: Gradient Boosting (XGBoost)
Features:
  - Merchant name (TF-IDF vectorized)
  - Amount (log-transformed)
  - Day of week (one-hot encoded)
  - Time of day
  - Transaction type (debit/credit)
  - User's historical patterns
  - Account type

Training:
  - Dataset: 10M+ labeled transactions
  - Validation: 80/20 split
  - Cross-validation: 5-fold
  - Target accuracy: 85%+
  
Model serving: TensorFlow Serving on AWS SageMaker
```

**Spending Prediction Model**:
```
Type: Time series forecasting
Algorithm: Prophet (Facebook) + LSTM
Features:
  - Historical spending by category
  - Seasonality (weekly, monthly, yearly)
  - Trends
  - External factors (holidays, events)
  
Output: Point estimate + 90% confidence interval
Update frequency: Weekly
```

**Database Schema**:
```sql
ml_models
├── id (UUID, PK)
├── name (VARCHAR)
├── version (VARCHAR)
├── type (ENUM: categorization, prediction, recommendation)
├── status (ENUM: training, active, deprecated)
├── accuracy_metrics (JSONB)
├── model_path (VARCHAR) -- S3 path
├── deployed_at (TIMESTAMP)
└── created_at (TIMESTAMP)

categorization_feedback
├── id (UUID, PK)
├── user_id (UUID, FK)
├── transaction_id (UUID, FK)
├── predicted_category (UUID, FK)
├── actual_category (UUID, FK)
├── confidence (DECIMAL)
├── created_at (TIMESTAMP)
└── used_for_training (BOOLEAN)

merchant_mappings
├── id (UUID, PK)
├── raw_merchant_name (VARCHAR)
├── normalized_name (VARCHAR)
├── category_id (UUID, FK)
├── confidence (DECIMAL)
├── source (ENUM: automatic, user_generated, manual)
└── created_at (TIMESTAMP)
```

**Technology Stack**:
- **Language**: Python 3.10+
- **ML Frameworks**: TensorFlow, scikit-learn, XGBoost
- **Data Processing**: pandas, numpy
- **Model Serving**: TensorFlow Serving, AWS SageMaker
- **Feature Store**: AWS SageMaker Feature Store
- **Model Registry**: MLflow

**Model Training Pipeline**:
```
1. Data Collection
   - Extract labeled transactions from database
   - Collect user feedback data
   - Aggregate merchant patterns

2. Feature Engineering
   - Merchant name vectorization (TF-IDF)
   - User behavior profiling
   - Temporal feature extraction

3. Training
   - Train on 80% of data
   - Validate on 20%
   - Hyperparameter tuning (GridSearch)
   - Cross-validation

4. Evaluation
   - Accuracy, precision, recall, F1
   - Confusion matrix analysis
   - Per-category performance

5. Deployment
   - Version model in registry
   - A/B testing (10% traffic)
   - Gradual rollout
   - Monitor performance

6. Monitoring
   - Prediction accuracy tracking
   - Data drift detection
   - Model degradation alerts
   - Automatic retraining triggers
```

**Retraining Schedule**:
- **Categorization model**: Monthly (or when accuracy drops below 80%)
- **Prediction models**: Weekly
- **Recommendation models**: Bi-weekly

---

## 6.9 Payment Service

**Purpose**: Handle premium subscriptions and payment processing

**Core Functions**:
- Subscription creation and management
- Payment method management (credit cards)
- Billing cycle management
- Invoice generation
- Payment processing via Stripe
- Subscription analytics
- Failed payment handling and retry
- Refund processing

**API Endpoints**:
```
GET    /api/v1/payments/subscription
POST   /api/v1/payments/subscription/create
PUT    /api/v1/payments/subscription/upgrade
PUT    /api/v1/payments/subscription/cancel
POST   /api/v1/payments/subscription/reactivate

GET    /api/v1/payments/methods
POST   /api/v1/payments/methods
PUT    /api/v1/payments/methods/:id
DELETE /api/v1/payments/methods/:id

GET    /api/v1/payments/invoices
GET    /api/v1/payments/invoices/:id
POST   /api/v1/payments/invoices/:id/retry
```

**Database Schema**:
```sql
subscriptions
├── id (UUID, PK)
├── user_id (UUID, FK)
├── plan (ENUM: basic_monthly, basic_annual, family_monthly, family_annual)
├── status (ENUM: active, past_due, cancelled, expired)
├── stripe_subscription_id (VARCHAR)
├── current_period_start (TIMESTAMP)
├── current_period_end (TIMESTAMP)
├── cancel_at_period_end (BOOLEAN)
├── created_at (TIMESTAMP)
└── cancelled_at (TIMESTAMP, nullable)

payment_methods
├── id (UUID, PK)
├── user_id (UUID, FK)
├── stripe_payment_method_id (VARCHAR)
├── type (ENUM: card, bank_account)
├── brand (VARCHAR) -- visa, mastercard, etc.
├── last4 (VARCHAR)
├── exp_month (INT)
├── exp_year (INT)
├── is_default (BOOLEAN)
└── created_at (TIMESTAMP)

invoices
├── id (UUID, PK)
├── user_id (UUID, FK)
├── subscription_id (UUID, FK)
├── stripe_invoice_id (VARCHAR)
├── amount (DECIMAL)
├── currency (VARCHAR)
├── status (ENUM: draft, open, paid, uncollectible, void)
├── invoice_pdf_url (VARCHAR)
├── created_at (TIMESTAMP)
└── paid_at (TIMESTAMP, nullable)

payment_events
├── id (UUID, PK)
├── user_id (UUID, FK)
├── event_type (VARCHAR) -- stripe webhook events
├── stripe_event_id (VARCHAR)
├── data (JSONB)
└── created_at (TIMESTAMP)
```

**External Dependencies**:
- Stripe API (payment processing)
- Stripe Webhooks (event notifications)

**Business Logic Components**:
- `SubscriptionManager`: Lifecycle management
- `PaymentProcessor`: Stripe integration wrapper
- `InvoiceGenerator`: PDF generation
- `RetryHandler`: Failed payment retry logic
- `WebhookHandler`: Stripe event processing

**Webhook Events Handled**:
```
customer.subscription.created
customer.subscription.updated
customer.subscription.deleted
invoice.payment_succeeded
invoice.payment_failed
payment_method.attached
payment_method.detached
```

---

## 6.10 Integration Service

**Purpose**: Manage all external API integrations

**Core Functions**:
- Bank API integration orchestration (Plaid, Yodlee)
- Connection health monitoring
- API rate limiting management
- Webhook processing
- Error handling and fallback logic
- Integration analytics

**API Endpoints**:
```
GET    /api/v1/integrations/banks/status
POST   /api/v1/integrations/banks/webhook (Plaid webhooks)
POST   /api/v1/integrations/stripe/webhook (Stripe webhooks)
```

**Database Schema**:
```sql
integration_logs
├── id (UUID, PK)
├── user_id (UUID, FK, nullable)
├── integration (ENUM: plaid, yodlee, stripe, etc.)
├── operation (VARCHAR)
├── request (JSONB)
├── response (JSONB)
├── status_code (INT)
├── duration_ms (INT)
├── error_message (TEXT, nullable)
└── created_at (TIMESTAMP)

integration_health
├── integration (VARCHAR, PK)
├── status (ENUM: healthy, degraded, down)
├── success_rate_24h (DECIMAL)
├── avg_response_time_24h (INT)
├── last_check (TIMESTAMP)
└── updated_at (TIMESTAMP)
```

**Integration Wrappers**:

**PlaidWrapper**:
```typescript
class PlaidWrapper {
  async createLinkToken(userId: string): Promise<LinkToken>
  async exchangePublicToken(publicToken: string): Promise<AccessToken>
  async getTransactions(accessToken: string, startDate: Date, endDate: Date): Promise<Transaction[]>
  async getAccounts(accessToken: string): Promise<Account[]>
  async refreshTransactions(accessToken: string): Promise<void>
  async handleWebhook(payload: PlaidWebhook): Promise<void>
}
```

**StripeWrapper**:
```typescript
class StripeWrapper {
  async createCustomer(userId: string, email: string): Promise<Customer>
  async createSubscription(customerId: string, plan: string): Promise<Subscription>
  async cancelSubscription(subscriptionId: string): Promise<void>
  async attachPaymentMethod(customerId: string, paymentMethodId: string): Promise<void>
  async handleWebhook(payload: StripeWebhook): Promise<void>
}
```

---

## 6.11 Background Job Service

**Purpose**: Asynchronous task processing and scheduling

**Core Functions**:
- Scheduled job execution (cron-like)
- Background task processing
- Job queue management
- Retry logic for failed jobs
- Job monitoring and alerting

**Job Types**:

**Daily Jobs** (Run at 2-4 AM):
```
- TransactionSyncJob: Sync transactions for all users
- AnalyticsCalculationJob: Calculate daily analytics
- RecurringPaymentDetectionJob: Detect new recurring payments
- BudgetAlertCheckJob: Check budget thresholds
- NotificationDigestJob: Send daily digests
```

**Hourly Jobs**:
```
- PaymentReminderJob: Send scheduled payment reminders
- InactiveUserEngagementJob: Re-engage lapsed users
- DataBackupJob: Incremental backups
```

**Event-Driven Jobs**:
```
- TransactionCategorizationJob: ML categorization
- InsightGenerationJob: Generate insights from new data
- RecommendationRefreshJob: Update recommendations
```

**Technology Stack**:
- **Queue**: AWS SQS / RabbitMQ
- **Scheduler**: Bull (Redis-based)
- **Workers**: Node.js worker processes

**Job Schema**:
```sql
jobs
├── id (UUID, PK)
├── job_type (VARCHAR)
├── payload (JSONB)
├── status (ENUM: queued, processing, completed, failed)
├── attempts (INT)
├── max_attempts (INT)
├── scheduled_for (TIMESTAMP)
├── started_at (TIMESTAMP, nullable)
├── completed_at (TIMESTAMP, nullable)
├── error_message (TEXT, nullable)
└── created_at (TIMESTAMP)
```

---

## Service Communication Patterns

### Synchronous Communication (REST)
- Direct HTTP calls between services
- Used for: User-facing operations requiring immediate response
- Timeout: 30 seconds max
- Retry: 3 attempts with exponential backoff

### Asynchronous Communication (Event-Driven)
- Message broker (SQS/RabbitMQ)
- Used for: Non-critical operations, cross-service coordination
- Guarantees: At-least-once delivery
- Dead letter queue for failed messages

### Event Bus Architecture
```
Service A → Event Bus → Service B, C, D (subscribers)

Example Events:
- user.registered
- transaction.created
- transaction.categorized
- budget.threshold.reached
- split.created
- household.member.joined
```

---

## Service Dependencies Matrix

| Service | Depends On |
|---------|------------|
| User Service | Auth Service |
| Transaction Service | User Service, ML Service, Integration Service |
| Budget Service | Transaction Service, Notification Service |
| Bill Split Service | User Service, Notification Service |
| Household Service | User Service, Budget Service, Notification Service |
| Analytics Service | Transaction Service, Budget Service, ML Service |
| Notification Service | - (no dependencies) |
| ML Service | - (no dependencies) |
| Payment Service | User Service, Notification Service |
| Integration Service | - (no dependencies) |

**Dependency Management Principles**:
- Minimize circular dependencies
- Use eventual consistency for cross-service data
- Implement circuit breakers for external dependencies
- Cache frequently accessed cross-service data

---

**End of Services & Modules Section**