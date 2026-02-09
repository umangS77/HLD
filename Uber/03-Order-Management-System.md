# Design Order Management System

## Interview Opening Statement
> "I'll design an order management system that handles the complete order lifecycle from placement to completion, focusing on state management, idempotency, reliability, and handling partial failures in a distributed system."

---

## Clarifying Questions to Ask

1. **Order types?** → Food delivery orders (single restaurant)
2. **Concurrent modifications?** → Multiple actors (customer, restaurant, delivery partner)
3. **Audit requirements?** → Full history of all state changes
4. **SLA for order confirmation?** → < 1 second
5. **Cancellation policy?** → Time-based refund rules
6. **Retry behavior?** → Idempotent operations required

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Orders per day | 5M |
| Peak orders/second | 5K |
| Average order items | 3-4 |
| Order state changes/order | 6-8 |
| Concurrent updates/order | Up to 3 actors |

---

## Functional Requirements

### Order Creation
- Place order with items, customizations, delivery address
- Calculate totals (subtotal, taxes, fees, discounts)
- Validate inventory availability
- Reserve payment
- Generate unique order ID

### Order State Management
- Track order through all stages
- Support state transitions by multiple actors
- Prevent invalid state transitions
- Handle concurrent updates safely

### Order Modification
- Allow item modifications before confirmation
- Support partial cancellations
- Handle out-of-stock scenarios

### Order Completion
- Mark order as delivered
- Capture payment
- Generate receipt
- Trigger settlements

### Order History
- Full audit trail of changes
- Query orders by status, date, user

---

## Non-Functional Requirements

### Consistency
- **Strong consistency** for order state
- No lost updates under concurrent modifications

### Reliability
- Zero duplicate orders (idempotency)
- Exactly-once state transitions
- Recovery from partial failures

### Performance
- Order creation: **< 500ms**
- State updates: **< 200ms**
- Query latency: **< 100ms**

### Availability
- **99.99%** for order operations
- Graceful degradation for non-critical features

---

## Core Entities / Data Model

### Order (Main Entity)
```
Order {
  orderId: UUID (primary key)
  customerId: UUID
  restaurantId: UUID
  deliveryPartnerId: UUID (nullable)
  
  // Items
  items: List<OrderItem>
  
  // Pricing
  subtotal: Decimal
  deliveryFee: Decimal
  serviceFee: Decimal
  taxes: Decimal
  discount: Decimal
  total: Decimal
  
  // Delivery
  deliveryAddress: Address
  specialInstructions: String
  
  // Status
  status: OrderStatus
  statusHistory: List<StatusChange>
  
  // Timestamps
  placedAt: Timestamp
  confirmedAt: Timestamp
  prepStartedAt: Timestamp
  readyAt: Timestamp
  pickedUpAt: Timestamp
  deliveredAt: Timestamp
  cancelledAt: Timestamp
  
  // Metadata
  promoCode: String
  paymentId: UUID
  idempotencyKey: String (unique)
  version: Int  // Optimistic locking
  
  createdAt: Timestamp
  updatedAt: Timestamp
}
```

### OrderItem
```
OrderItem {
  itemId: UUID
  menuItemId: UUID
  name: String
  quantity: Int
  unitPrice: Decimal
  totalPrice: Decimal
  customizations: List<Customization>
  specialInstructions: String
  status: PENDING | PREPARING | READY | CANCELLED
}
```

### StatusChange (Audit)
```
StatusChange {
  changeId: UUID
  orderId: UUID
  fromStatus: OrderStatus
  toStatus: OrderStatus
  changedBy: ActorType  // CUSTOMER | RESTAURANT | PARTNER | SYSTEM
  actorId: UUID
  reason: String (nullable)
  timestamp: Timestamp
  metadata: JSON
}
```

### OrderStatus Enum
```
DRAFT           // Cart state, not yet placed
PLACED          // Customer submitted order
PAYMENT_PENDING // Awaiting payment authorization
CONFIRMED       // Restaurant accepted
PREPARING       // Kitchen started cooking
READY           // Food ready for pickup
ASSIGNED        // Delivery partner assigned
PICKED_UP       // Partner picked up food
OUT_FOR_DELIVERY // En route to customer
DELIVERED       // Successfully delivered
CANCELLED       // Order cancelled
REFUNDED        // Refund processed
```

---

## High Level Architecture

```
                      +------------------+
                      |   API Gateway    |
                      +--------+---------+
                               |
              +----------------+----------------+
              |                |                |
              v                v                v
       +------------+   +------------+   +------------+
       |   Order    |   |  Order     |   |   Order    |
       |  Command   |   |  Query     |   |   Event    |
       |  Service   |   |  Service   |   |  Processor |
       +-----+------+   +-----+------+   +-----+------+
             |                |                |
             v                v                |
       +------------+   +------------+         |
       | PostgreSQL |   | Read       |         |
       | (Primary)  |   | Replicas   |         |
       +-----+------+   +------------+         |
             |                                 |
             v                                 v
       +------------------------------------------+
       |              Kafka                       |
       |  (order.placed, order.confirmed, ...)   |
       +------------------------------------------+
                               |
         +---------------------+---------------------+
         |                     |                     |
         v                     v                     v
  +------------+        +------------+        +------------+
  | Payment    |        | Restaurant |        | Delivery   |
  | Service    |        | Service    |        | Service    |
  +------------+        +------------+        +------------+
```

---

## State Machine Design

### Valid State Transitions
```
                            DRAFT
                              |
                              | placeOrder()
                              v
                           PLACED
                              |
                              | authorizePayment()
                              v
                       PAYMENT_PENDING
                              |
              +---------------+---------------+
              | paymentSuccess()              | paymentFailed()
              v                               v
          CONFIRMED                       CANCELLED
              |
              | startPreparing()
              v
          PREPARING
              |
              | markReady()
              v
            READY
              |
              | assignPartner()
              v
          ASSIGNED
              |
              | partnerPickup()
              v
         PICKED_UP
              |
              | startDelivery()
              v
      OUT_FOR_DELIVERY
              |
              | confirmDelivery()
              v
          DELIVERED

Cancellation Paths:
PLACED → CANCELLED (customer, timeout)
CONFIRMED → CANCELLED (restaurant, customer with penalty)
PREPARING → CANCELLED (partial refund)
READY → CANCELLED (rare, dispute)
```

### State Transition Rules
```java
public class OrderStateMachine {
    
    private static final Map<OrderStatus, Set<OrderStatus>> VALID_TRANSITIONS = Map.of(
        DRAFT, Set.of(PLACED, CANCELLED),
        PLACED, Set.of(PAYMENT_PENDING, CANCELLED),
        PAYMENT_PENDING, Set.of(CONFIRMED, CANCELLED),
        CONFIRMED, Set.of(PREPARING, CANCELLED),
        PREPARING, Set.of(READY, CANCELLED),
        READY, Set.of(ASSIGNED, CANCELLED),
        ASSIGNED, Set.of(PICKED_UP, READY), // READY for reassignment
        PICKED_UP, Set.of(OUT_FOR_DELIVERY),
        OUT_FOR_DELIVERY, Set.of(DELIVERED, CANCELLED)
    );
    
    public boolean canTransition(OrderStatus from, OrderStatus to) {
        return VALID_TRANSITIONS.getOrDefault(from, Set.of()).contains(to);
    }
    
    public void validateTransition(Order order, OrderStatus newStatus, Actor actor) {
        if (!canTransition(order.getStatus(), newStatus)) {
            throw new InvalidStateTransitionException(
                order.getStatus(), newStatus
            );
        }
        
        // Actor-specific validations
        validateActorPermission(order, newStatus, actor);
    }
}
```

---

## Deep Dive 1: Order Creation with Idempotency

### Flow
```
Client Request (with idempotency_key)
              |
              v
       +-------------+
       | API Gateway |
       +------+------+
              |
              v
       Check idempotency store (Redis)
              |
       +------+------+
       |             |
       v             v
    Key exists    Key not found
       |             |
       | Return      | Acquire distributed lock
       | cached      |
       | response    v
       |        Validate request
       |             |
       |             v
       |        Calculate pricing
       |             |
       |             v
       |        Create order (DRAFT)
       |             |
       |             v
       |        Authorize payment
       |             |
       |        +----+----+
       |        |         |
       |        v         v
       |    Success    Failure
       |        |         |
       |        v         |
       |   Order PLACED   |
       |        |         |
       |        v         v
       |   Store response in idempotency cache
       |        |
       +--------+--------+
                |
                v
         Return response
```

### Idempotency Implementation
```python
class OrderService:
    def place_order(self, request: OrderRequest) -> Order:
        idempotency_key = request.idempotency_key
        
        # 1. Check if already processed
        cached = self.redis.get(f"idempotency:{idempotency_key}")
        if cached:
            return deserialize(cached)
        
        # 2. Acquire distributed lock
        lock = self.redis.lock(
            f"order_lock:{idempotency_key}",
            timeout=30
        )
        
        if not lock.acquire(blocking=True, blocking_timeout=5):
            raise ConcurrentRequestException()
        
        try:
            # Double-check after acquiring lock
            cached = self.redis.get(f"idempotency:{idempotency_key}")
            if cached:
                return deserialize(cached)
            
            # 3. Create order
            order = self._create_order(request)
            
            # 4. Store for idempotency (24h TTL)
            self.redis.setex(
                f"idempotency:{idempotency_key}",
                86400,
                serialize(order)
            )
            
            return order
        finally:
            lock.release()
```

---

## Deep Dive 2: Concurrent Update Handling

### Problem
Multiple actors updating the same order simultaneously:
- Customer cancels
- Restaurant marks as preparing
- Partner accepts delivery

### Solution: Optimistic Locking
```sql
-- Order table
CREATE TABLE orders (
    order_id UUID PRIMARY KEY,
    status VARCHAR(50),
    version INT DEFAULT 1,
    ...
);

-- Update with version check
UPDATE orders
SET status = 'PREPARING',
    version = version + 1,
    updated_at = NOW()
WHERE order_id = ?
  AND version = ?
  AND status = 'CONFIRMED';

-- If affected_rows = 0, version conflict occurred
```

### Conflict Resolution
```python
def update_order_status(order_id: str, new_status: str, 
                        expected_version: int, actor: Actor) -> Order:
    max_retries = 3
    
    for attempt in range(max_retries):
        # Fetch current state
        order = db.get_order(order_id)
        
        # Validate transition
        state_machine.validate_transition(order, new_status, actor)
        
        # Attempt update with optimistic lock
        updated = db.execute("""
            UPDATE orders
            SET status = ?, version = version + 1
            WHERE order_id = ? AND version = ?
        """, new_status, order_id, order.version)
        
        if updated:
            # Publish event
            publish_event(OrderStatusChanged(order_id, new_status))
            return db.get_order(order_id)
        
        # Conflict - another update happened
        if attempt < max_retries - 1:
            time.sleep(0.1 * (attempt + 1))  # Backoff
    
    raise ConcurrentModificationException(order_id)
```

---

## Deep Dive 3: Event Sourcing for Audit Trail

### Event Store Schema
```sql
CREATE TABLE order_events (
    event_id UUID PRIMARY KEY,
    order_id UUID NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    event_data JSONB NOT NULL,
    actor_type VARCHAR(20) NOT NULL,
    actor_id UUID NOT NULL,
    timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    sequence_number BIGINT NOT NULL,
    
    UNIQUE(order_id, sequence_number)
);

CREATE INDEX idx_order_events_order_id ON order_events(order_id);
```

### Event Types
```
OrderPlaced
OrderPaymentAuthorized
OrderPaymentFailed
OrderConfirmed
OrderPreparationStarted
OrderReady
DeliveryPartnerAssigned
OrderPickedUp
OrderOutForDelivery
OrderDelivered
OrderCancelled
OrderItemModified
RefundInitiated
RefundCompleted
```

### Event Publishing
```python
class OrderEventPublisher:
    def publish(self, order: Order, event_type: str, 
                actor: Actor, metadata: dict = None):
        event = OrderEvent(
            event_id=uuid4(),
            order_id=order.order_id,
            event_type=event_type,
            event_data={
                "order_snapshot": order.to_dict(),
                "metadata": metadata or {}
            },
            actor_type=actor.type,
            actor_id=actor.id,
            timestamp=datetime.utcnow(),
            sequence_number=self._get_next_sequence(order.order_id)
        )
        
        # Store in event table (same transaction as order update)
        db.insert_event(event)
        
        # Publish to Kafka (async)
        kafka.publish(f"order.{event_type.lower()}", event)
```

### Rebuilding Order State
```python
def rebuild_order_from_events(order_id: str) -> Order:
    events = db.query("""
        SELECT * FROM order_events
        WHERE order_id = ?
        ORDER BY sequence_number ASC
    """, order_id)
    
    order = Order()
    
    for event in events:
        order = apply_event(order, event)
    
    return order

def apply_event(order: Order, event: OrderEvent) -> Order:
    handlers = {
        "OrderPlaced": lambda o, e: o.copy(
            status="PLACED",
            items=e.event_data["items"]
        ),
        "OrderConfirmed": lambda o, e: o.copy(
            status="CONFIRMED",
            confirmed_at=e.timestamp
        ),
        # ... more handlers
    }
    
    handler = handlers.get(event.event_type)
    return handler(order, event) if handler else order
```

---

## Deep Dive 4: Saga Pattern for Distributed Transactions

### Order Placement Saga
```
                    Saga Orchestrator
                          |
     +--------------------+--------------------+
     |                    |                    |
     v                    v                    v
 1. Reserve          2. Authorize         3. Confirm
    Inventory           Payment              Order
     |                    |                    |
     v                    v                    v
 Success/Fail        Success/Fail        Success/Fail

Compensation (if any step fails):
- Step 3 fails → Refund payment → Release inventory
- Step 2 fails → Release inventory
- Step 1 fails → Return error
```

### Saga Implementation
```python
class OrderPlacementSaga:
    def execute(self, order_request: OrderRequest) -> SagaResult:
        saga_id = uuid4()
        steps_completed = []
        
        try:
            # Step 1: Reserve inventory
            inventory_reservation = self.inventory_service.reserve(
                order_request.items,
                saga_id=saga_id
            )
            steps_completed.append(("inventory", inventory_reservation))
            
            # Step 2: Authorize payment
            payment_auth = self.payment_service.authorize(
                amount=order_request.total,
                payment_method=order_request.payment_method,
                saga_id=saga_id
            )
            steps_completed.append(("payment", payment_auth))
            
            # Step 3: Create order
            order = self.order_service.create(
                order_request,
                inventory_reservation_id=inventory_reservation.id,
                payment_auth_id=payment_auth.id
            )
            steps_completed.append(("order", order))
            
            return SagaResult.success(order)
            
        except Exception as e:
            # Compensate in reverse order
            self._compensate(steps_completed, saga_id)
            return SagaResult.failure(str(e))
    
    def _compensate(self, steps: List, saga_id: str):
        for step_name, step_result in reversed(steps):
            try:
                if step_name == "order":
                    self.order_service.cancel(step_result.order_id)
                elif step_name == "payment":
                    self.payment_service.void(step_result.auth_id)
                elif step_name == "inventory":
                    self.inventory_service.release(step_result.reservation_id)
            except Exception as comp_error:
                # Log and alert - manual intervention needed
                self.alert_service.critical(
                    f"Saga {saga_id} compensation failed: {comp_error}"
                )
```

---

## Deep Dive 5: Order Query Service (CQRS)

### Separate Read Model
```
Write Path:                      Read Path:
                                 
Order Command  ──> PostgreSQL    User Query ──> Order Query Service
Service            (Primary)                          |
    |                  |                              v
    v                  v                     +----------------+
Kafka Topic    CDC/Debezium                 | Elasticsearch  |
                       |                     | (denormalized) |
                       v                     +----------------+
              Order Event Processor                   |
                       |                              v
                       +──────────────────────> Read Replicas
```

### Denormalized Read Model
```json
{
  "order_id": "uuid",
  "customer": {
    "id": "uuid",
    "name": "John Doe",
    "phone": "+1234567890"
  },
  "restaurant": {
    "id": "uuid",
    "name": "Pizza Palace",
    "address": "123 Main St"
  },
  "delivery_partner": {
    "id": "uuid",
    "name": "Mike",
    "phone": "+1234567891",
    "vehicle": "Bike"
  },
  "items": [
    {
      "name": "Margherita Pizza",
      "quantity": 2,
      "price": 15.99,
      "customizations": ["Extra cheese"]
    }
  ],
  "status": "OUT_FOR_DELIVERY",
  "total": 38.99,
  "placed_at": "2024-01-15T10:00:00Z",
  "estimated_delivery": "2024-01-15T10:45:00Z",
  "tracking_url": "https://..."
}
```

---

## API Design

### Place Order
```
POST /v1/orders
Headers:
  Idempotency-Key: unique-client-key

Request: {
  "restaurant_id": "uuid",
  "items": [...],
  "delivery_address": {...},
  "payment_method": "CARD",
  "promo_code": "SAVE20"
}

Response: {
  "order_id": "uuid",
  "status": "PLACED",
  "total": 45.99,
  "estimated_delivery": "2024-01-15T11:30:00Z"
}
```

### Update Order Status
```
PATCH /v1/orders/{order_id}/status
Headers:
  X-Actor-Type: RESTAURANT
  X-Actor-Id: restaurant-uuid

Request: {
  "status": "PREPARING",
  "expected_version": 3,
  "metadata": {
    "estimated_prep_time": 20
  }
}

Response: {
  "order_id": "uuid",
  "status": "PREPARING",
  "version": 4
}
```

### Get Order History
```
GET /v1/orders/{order_id}/history

Response: {
  "order_id": "uuid",
  "events": [
    {
      "event_type": "OrderPlaced",
      "timestamp": "2024-01-15T10:00:00Z",
      "actor": "CUSTOMER"
    },
    {
      "event_type": "OrderConfirmed",
      "timestamp": "2024-01-15T10:02:00Z",
      "actor": "RESTAURANT"
    }
  ]
}
```

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| DB write fails | Retry with backoff; saga compensation |
| Kafka publish fails | Transactional outbox pattern |
| Version conflict | Retry with fresh read |
| Payment timeout | Async status check; timeout after 60s |
| Partial saga failure | Compensating transactions |

### Transactional Outbox Pattern
```sql
-- Same transaction as order update
BEGIN;

UPDATE orders SET status = 'CONFIRMED' WHERE order_id = ?;

INSERT INTO outbox (
    id, aggregate_type, aggregate_id, event_type, payload, created_at
) VALUES (
    uuid(), 'Order', order_id, 'OrderConfirmed', '{"order_id": "..."}', NOW()
);

COMMIT;

-- Separate process polls outbox and publishes to Kafka
-- Deletes from outbox after successful publish
```

---

## Interview Talking Points

1. "State machine enforces valid transitions — invalid transitions are rejected at the application layer"
2. "Idempotency keys prevent duplicate orders from retries or double-clicks"
3. "Optimistic locking handles concurrent updates without blocking"
4. "Event sourcing provides full audit trail and enables state reconstruction"
5. "Saga pattern manages distributed transactions with compensation"
6. "CQRS separates read/write concerns for better scalability"

---

## Common Follow-up Questions

### Q: How to handle network partition during order creation?
> Use idempotency keys so client can safely retry. If payment authorized but order creation fails, saga compensation voids the payment.

### Q: How to ensure event ordering?
> Use partition key (order_id) in Kafka to ensure all events for an order go to same partition, preserving order.

### Q: How to handle very high write throughput?
> Shard orders by hash of order_id. Each shard has its own DB partition and Kafka partition.

### Q: What if compensation fails?
> Log to dead-letter queue for manual review. Set up alerts. Eventually consistent — manual reconciliation as last resort.

---

## Time-Boxed Interview Flow

| Time | Focus Area |
|------|------------|
| 0-5 min | Clarify scope, define order lifecycle |
| 5-15 min | State machine design |
| 15-25 min | Idempotency + concurrent update handling |
| 25-35 min | Event sourcing OR saga pattern |
| 35-45 min | CQRS for query optimization |
| 45-50 min | Failure handling + scaling |
