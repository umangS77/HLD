# Design Notification System for Orders

## Interview Opening Statement
> "I'll design a notification system that reliably delivers order status updates across push, SMS, and email with low latency and high deliverability."

---

## Clarifying Questions to Ask

1. **Channels required?** → Push, SMS, email
2. **Delivery guarantees?** → At-least-once, no duplicates visible to users
3. **Localization?** → Multi-language templates
4. **Retry policy?** → Exponential backoff with DLQ
5. **User preferences?** → Opt-in/opt-out per channel

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Notifications/day | 200M |
| Peak messages/sec | 50K |
| Channels | Push, SMS, Email |
| P95 latency | < 2s |

---

## Functional Requirements

### Core
- Send order status notifications
- Support multiple channels
- Respect user preferences
- Support localized templates
- Deduplicate repeated events

### Reliability
- Retry failed notifications
- Track delivery status
- DLQ for permanent failures

---

## Non-Functional Requirements

### Performance
- Notification dispatch: **< 2s P95**

### Availability
- **99.99%** for notification pipeline

### Scalability
- Handle 10x spikes during peak hours

### Consistency
- At-least-once delivery with idempotency

---

## Core Entities / Data Model

### Notification
```
Notification {
  notificationId: UUID
  userId: UUID
  orderId: UUID
  channel: PUSH | SMS | EMAIL
  templateId: String
  payload: JSON
  status: PENDING | SENT | FAILED | DELIVERED
  idempotencyKey: String
  createdAt: Timestamp
}
```

### UserPreference
```
UserPreference {
  userId: UUID
  pushEnabled: Boolean
  smsEnabled: Boolean
  emailEnabled: Boolean
  language: String
}
```

---

## High Level Architecture

```
Order Events (Kafka)
   |
   v
Notification Orchestrator
   |
   +-----------+-----------+-----------+
   |           |           |           |
   v           v           v           v
Push Worker  SMS Worker  Email Worker  In-App
   |           |           |           |
   v           v           v           v
FCM/APNS    Twilio      SES/SendGrid   Redis
```

---

## Deep Dive 1: Event-Driven Flow

```
Order Status Change -> Kafka -> Notification Orchestrator
  -> Resolve user preferences
  -> Create notification tasks
  -> Dispatch to channel-specific workers
```

---

## Deep Dive 2: Idempotency & Dedup

### Idempotency Key
```
idempotencyKey = orderId + eventType + channel
```

### Dedup Logic
- If idempotencyKey exists → skip send
- Store in Redis with 24h TTL

---

## Deep Dive 3: Retry Strategy

### Exponential Backoff
```
Retry schedule: 1m, 5m, 15m, 1h, 6h
```

### DLQ
```
If retries exhausted -> move to DLQ -> manual review
```

---

## Deep Dive 4: Template Management

### Template Store
```
Template {
  templateId: String
  language: String
  channel: PUSH | SMS | EMAIL
  content: String
}
```

### Localization
- Default to English if missing
- Per-user language setting

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| Provider outage | Circuit breaker + fallback |
| Duplicate events | Idempotency key prevents duplicates |
| Invalid phone/email | Mark as failed, notify user |

---

## Interview Talking Points

1. "Event-driven architecture decouples order system from notifications"
2. "Idempotency prevents duplicate user notifications"
3. "Retries with DLQ ensure reliability"
4. "Channel-specific workers isolate failures"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements |
| 5-15 min | Architecture |
| 15-25 min | Idempotency + retries |
| 25-35 min | Template + localization |
| 35-45 min | Scaling + failure handling |
| 45-50 min | Tradeoffs |
