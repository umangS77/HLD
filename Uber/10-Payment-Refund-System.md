# Design Payment & Refund System

## Interview Opening Statement
> "I'll design a payment and refund system that supports authorization and capture, idempotent retries, refunds, and settlements to restaurants and delivery partners."

---

## Clarifying Questions to Ask

1. **Payment methods?** → Card, wallet, cash on delivery
2. **Capture timing?** → Authorize at order, capture at delivery
3. **Refund scenarios?** → Cancellation, partial refund, disputes
4. **Settlement timing?** → Restaurants T+1, partners weekly
5. **Fraud checks?** → Basic risk scoring

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Daily payments | 5M |
| Peak TPS | 5K |
| Refund rate | 2-5% |
| P95 latency | < 500ms |

---

## Functional Requirements

### Payments
- Authorize payment at order placement
- Capture payment at delivery
- Support multiple payment methods
- Store transaction history

### Refunds
- Full and partial refunds
- Automatic refund on cancellation
- Manual refund for disputes

### Settlements
- Split payment between platform, restaurant, partner
- Support scheduled payouts

---

## Non-Functional Requirements

### Reliability
- Idempotent payment operations
- No double charges

### Availability
- **99.99%** for payment flow

### Security
- PCI compliance
- Tokenized payment data

---

## Core Entities / Data Model

### Payment
```
Payment {
  paymentId: UUID
  orderId: UUID
  amount: Decimal
  method: CARD | WALLET | COD
  status: AUTHORIZED | CAPTURED | FAILED | REFUNDED
  transactionId: String
  idempotencyKey: String
  createdAt: Timestamp
}
```

### Refund
```
Refund {
  refundId: UUID
  paymentId: UUID
  amount: Decimal
  reason: String
  status: PENDING | COMPLETED | FAILED
  createdAt: Timestamp
}
```

### Settlement
```
Settlement {
  settlementId: UUID
  orderId: UUID
  restaurantId: UUID
  partnerId: UUID
  amountRestaurant: Decimal
  amountPartner: Decimal
  amountPlatform: Decimal
  status: PENDING | PAID
  payoutDate: Date
}
```

---

## High Level Architecture

```
Order Service
   |
   v
Payment Service
   |
   +----------------------+
   |                      |
   v                      v
Payment Gateway      Ledger Service
   |                      |
   v                      v
Bank/Card Network    PostgreSQL
```

---

## Deep Dive 1: Two-Phase Payment

```
1. Authorize at order placement
2. Capture at delivery completion
```

---

## Deep Dive 2: Idempotency

### Key Strategy
```
idempotencyKey = orderId + operationType
```

---

## Deep Dive 3: Refund Flow

```
Refund Request -> Payment Service -> Gateway -> Update Refund Status
```

---

## Deep Dive 4: Settlement

### Split Example
```
Order Total: $40
Platform fee: $8
Restaurant: $28
Partner: $4
```

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| Gateway timeout | Retry with idempotency |
| Capture failed | Mark order unpaid, retry later |
| Refund failed | Manual review |

---

## Interview Talking Points

1. "Two-phase payment reduces risk of charging for failed orders"
2. "Idempotency prevents double charges during retries"
3. "Ledger ensures accurate settlement and audit"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements |
| 5-15 min | Architecture |
| 15-25 min | Payment flow |
| 25-35 min | Refund + settlement |
| 35-45 min | Reliability + security |
| 45-50 min | Tradeoffs |
