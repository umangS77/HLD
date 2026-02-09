# Design Food Delivery System (UberEats)

## Interview Opening Statement
> "I'll design an end-to-end food delivery platform covering restaurant discovery, ordering, restaurant acceptance, delivery partner assignment, real-time tracking, and payments. I'll focus on the backend services and data flow."

---

## Clarifying Questions to Ask

1. **Geographic scope?** → Multi-city, same country initially
2. **Order types?** → Delivery only (exclude pickup/dine-in)
3. **Multi-restaurant orders?** → Single restaurant per order
4. **Real-time tracking required?** → Yes
5. **Support scheduled orders?** → Yes, up to 7 days ahead
6. **Payment methods?** → Card, wallet, cash on delivery

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Daily Active Users | 10M |
| Daily Orders | 5M |
| Active Restaurants | 500K |
| Active Delivery Partners | 200K |
| Peak Orders/Second | 5K |
| Average Order Value | $25 |

---

## Functional Requirements

### Customer Features
- Browse nearby restaurants
- Search by cuisine, dish, restaurant name
- View restaurant menu with item details
- Add items to cart with customizations
- Place order with delivery address
- Track order in real-time
- Pay via multiple methods
- Rate restaurant and delivery partner
- View order history
- Apply promo codes

### Restaurant Features
- Manage menu (add/update/remove items)
- Set availability hours
- Accept/reject orders
- Update order preparation status
- Pause accepting orders
- View order history and analytics

### Delivery Partner Features
- Go online/offline
- Accept/reject delivery requests
- Navigate to restaurant and customer
- Mark pickup and delivery complete
- View earnings

### System Features
- Match orders with optimal delivery partners
- Calculate delivery fees and ETAs
- Handle surge pricing
- Process payments and settlements
- Send notifications at each stage

---

## Non-Functional Requirements

### Performance
- Restaurant feed load: **< 200ms**
- Order placement: **< 1 second**
- Delivery partner matching: **< 30 seconds**

### Availability
- **99.99%** for ordering flow
- **99.9%** for discovery/browsing

### Scalability
- Handle 10x traffic during peak hours
- Support flash sales and promotions

### Consistency
- Order state → **Strong consistency**
- Restaurant availability → **Eventual consistency** (acceptable)
- Inventory → **Eventual consistency** with compensation

### Reliability
- No duplicate orders
- Guaranteed payment processing
- Order state recovery on failures

---

## Core Entities / Data Model

### Restaurant
```
Restaurant {
  restaurantId: UUID
  name: String
  location: {lat, lng}
  address: Address
  cuisines: List<String>
  rating: Float
  avgPrepTime: Int (minutes)
  deliveryRadius: Float (km)
  isActive: Boolean
  operatingHours: List<TimeWindow>
  createdAt: Timestamp
}
```

### MenuItem
```
MenuItem {
  itemId: UUID
  restaurantId: UUID
  name: String
  description: String
  price: Decimal
  category: String
  imageUrl: String
  isAvailable: Boolean
  customizations: List<CustomizationGroup>
  prepTime: Int (minutes)
}

CustomizationGroup {
  name: String  // e.g., "Size", "Toppings"
  required: Boolean
  maxSelections: Int
  options: List<{name, price}>
}
```

### Order
```
Order {
  orderId: UUID
  customerId: UUID
  restaurantId: UUID
  deliveryPartnerId: UUID (nullable)
  items: List<OrderItem>
  status: OrderStatus
  deliveryAddress: Address
  subtotal: Decimal
  deliveryFee: Decimal
  taxes: Decimal
  discount: Decimal
  total: Decimal
  promoCode: String (nullable)
  specialInstructions: String
  placedAt: Timestamp
  estimatedDeliveryTime: Timestamp
  actualDeliveryTime: Timestamp (nullable)
  version: Int
}

OrderStatus: PLACED | CONFIRMED | PREPARING | READY_FOR_PICKUP | 
             PICKED_UP | OUT_FOR_DELIVERY | DELIVERED | CANCELLED
```

### DeliveryPartner
```
DeliveryPartner {
  partnerId: UUID
  name: String
  phone: String
  vehicleType: BIKE | SCOOTER | CAR
  currentLocation: {lat, lng}
  status: AVAILABLE | BUSY | OFFLINE
  rating: Float
  activeOrderId: UUID (nullable)
  lastLocationUpdate: Timestamp
}
```

### Payment
```
Payment {
  paymentId: UUID
  orderId: UUID
  amount: Decimal
  method: CARD | WALLET | COD
  status: PENDING | AUTHORIZED | CAPTURED | FAILED | REFUNDED
  transactionId: String
  idempotencyKey: String
  createdAt: Timestamp
}
```

---

## High Level Architecture

```
                    +-------------------+
                    |   Mobile Apps     |
                    | (Customer/Partner)|
                    +---------+---------+
                              |
                              v
                    +-------------------+
                    |   API Gateway     |
                    | (Auth, Rate Limit)|
                    +---------+---------+
                              |
    +-------------------------+-------------------------+
    |           |             |            |            |
    v           v             v            v            v
+-------+  +---------+  +---------+  +---------+  +---------+
|Search |  |Restaurant|  | Order  |  |Delivery |  | Payment |
|Service|  | Service |  | Service|  | Service |  | Service |
+-------+  +---------+  +---------+  +---------+  +---------+
    |           |             |            |            |
    +-------------------------+-------------------------+
                              |
                              v
                    +-------------------+
                    |   Message Broker  |
                    |     (Kafka)       |
                    +---------+---------+
                              |
         +--------------------+--------------------+
         |                    |                    |
         v                    v                    v
  +------------+       +------------+       +------------+
  | Pricing    |       |Notification|       | Analytics  |
  | Service    |       | Service    |       | Service    |
  +------------+       +------------+       +------------+

Data Stores:
+----------------+  +----------------+  +----------------+
| PostgreSQL     |  | Elasticsearch  |  | Redis          |
| (Orders, Users)|  | (Search Index) |  | (Cache, Geo)   |
+----------------+  +----------------+  +----------------+
```

---

## Key API Endpoints

### Get Nearby Restaurants
```
GET /v1/restaurants?lat=12.97&lng=77.59&cuisine=italian&page=1

Response: {
  "restaurants": [
    {
      "id": "uuid",
      "name": "Pizza Palace",
      "rating": 4.5,
      "deliveryTime": "25-35 mins",
      "deliveryFee": 2.99,
      "distance": "1.2 km",
      "cuisines": ["Italian", "Pizza"],
      "imageUrl": "..."
    }
  ],
  "nextPage": 2
}
```

### Place Order
```
POST /v1/orders
{
  "restaurantId": "uuid",
  "items": [
    {
      "itemId": "uuid",
      "quantity": 2,
      "customizations": [{"groupId": "size", "optionId": "large"}]
    }
  ],
  "deliveryAddress": {
    "lat": 12.97,
    "lng": 77.59,
    "addressLine": "123 Main St",
    "instructions": "Ring doorbell"
  },
  "promoCode": "SAVE20",
  "paymentMethod": "CARD",
  "idempotencyKey": "unique-client-key"
}

Response: {
  "orderId": "uuid",
  "status": "PLACED",
  "estimatedDelivery": "2024-01-15T11:30:00Z",
  "total": 45.99
}
```

### Update Order Status (Restaurant)
```
PATCH /v1/orders/{orderId}/status
{
  "status": "CONFIRMED" | "PREPARING" | "READY_FOR_PICKUP",
  "estimatedPrepTime": 20
}
```

### Accept Delivery
```
POST /v1/deliveries/{orderId}/accept
{
  "partnerId": "uuid"
}
```

---

## Deep Dive 1: Order Lifecycle & State Machine

### State Transitions
```
Customer Places Order
         |
         v
      PLACED ──────────────────────────────> CANCELLED
         |                                   (timeout/customer)
         | Restaurant confirms
         v
     CONFIRMED ────────────────────────────> CANCELLED
         |                                   (restaurant rejects)
         | Kitchen starts
         v
     PREPARING
         |
         | Food ready
         v
  READY_FOR_PICKUP
         |
         | Partner picks up
         v
     PICKED_UP
         |
         | En route
         v
  OUT_FOR_DELIVERY
         |
         | Delivered
         v
     DELIVERED

Compensation Flows:
- PLACED → CANCELLED: Full refund
- CONFIRMED → CANCELLED: Full refund + restaurant penalty
- PREPARING → CANCELLED: Partial refund based on prep %
- PICKED_UP → CANCELLED: No refund, dispute process
```

### Idempotency Implementation
```python
def place_order(request, idempotency_key):
    # Check if order already exists with this key
    existing = db.query(
        "SELECT * FROM orders WHERE idempotency_key = ?",
        idempotency_key
    )
    
    if existing:
        return existing  # Return cached response
    
    # Create new order
    order = create_order(request)
    
    # Store with idempotency key
    db.insert(order, idempotency_key=idempotency_key)
    
    # Publish event
    kafka.publish("order.placed", order)
    
    return order
```

---

## Deep Dive 2: Restaurant Discovery & Search

### Architecture
```
User Query: "pizza near me"
         |
         v
+------------------+
|  Search Service  |
+--------+---------+
         |
    +----+----+
    |         |
    v         v
+-------+  +---------------+
| Redis |  | Elasticsearch |
| Geo   |  | Full-text     |
+-------+  +---------------+
    |              |
    +------+-------+
           |
           v
    Merge & Rank Results
           |
           v
    Apply Personalization
           |
           v
    Return Top N
```

### Elasticsearch Index Structure
```json
{
  "restaurant": {
    "mappings": {
      "properties": {
        "name": {"type": "text", "analyzer": "autocomplete"},
        "cuisines": {"type": "keyword"},
        "location": {"type": "geo_point"},
        "rating": {"type": "float"},
        "avgPrepTime": {"type": "integer"},
        "priceRange": {"type": "keyword"},
        "isActive": {"type": "boolean"},
        "menuItems": {
          "type": "nested",
          "properties": {
            "name": {"type": "text"},
            "description": {"type": "text"}
          }
        }
      }
    }
  }
}
```

### Ranking Factors
1. **Distance** (weight: 30%)
2. **Rating** (weight: 25%)
3. **Delivery time** (weight: 20%)
4. **Relevance to query** (weight: 15%)
5. **Personalization score** (weight: 10%)

### Caching Strategy
- Cache restaurant list by geohash + filters
- TTL: 5 minutes
- Invalidate on restaurant status change

---

## Deep Dive 3: Delivery Partner Assignment

### Matching Flow
```
Order Ready for Pickup Event
              |
              v
    +-------------------+
    | Assignment Service|
    +-------------------+
              |
              v
    Query nearby available partners
    (Redis Geo: restaurant location)
              |
              v
    Filter candidates:
    - Status = AVAILABLE
    - Vehicle type matches
    - Within delivery radius
              |
              v
    Rank by:
    - Distance to restaurant
    - Partner rating
    - Historical acceptance rate
    - Current earnings (load balancing)
              |
              v
    Send offers to top 3 partners
              |
    +---------+---------+
    |         |         |
    v         v         v
Partner A  Partner B  Partner C
    |
    | Accept (first wins)
    v
Atomic Assignment (Redis SETNX)
    |
    v
Update order.deliveryPartnerId
```

### Offer Expiration & Retry
```python
def assign_delivery_partner(order_id):
    max_attempts = 3
    offer_timeout = 30  # seconds
    
    for attempt in range(max_attempts):
        candidates = find_nearby_partners(order.restaurant_location)
        
        for partner in candidates[:3]:
            offer = create_offer(order_id, partner.id, expires_in=offer_timeout)
            send_push_notification(partner, offer)
        
        # Wait for acceptance
        accepted = wait_for_acceptance(order_id, timeout=offer_timeout)
        
        if accepted:
            return accepted.partner_id
        
        # Expand search radius for next attempt
        search_radius *= 1.5
    
    # No partner found - notify customer
    escalate_to_support(order_id)
```

---

## Deep Dive 4: Real-Time Order Tracking

### Architecture
```
Delivery Partner App
         |
         | Location update (every 5 sec)
         v
+------------------+
| Location Service |
+--------+---------+
         |
         v
+------------------+
|     Kafka        |
| (location topic) |
+--------+---------+
         |
    +----+----+
    |         |
    v         v
+-------+  +------------------+
| Redis |  | WebSocket Server |
| Store |  +--------+---------+
+-------+           |
                    v
             Customer App
             (live map update)
```

### WebSocket Connection Flow
```
1. Customer opens order tracking
2. Connect to WebSocket: ws://tracking.uber.com/orders/{orderId}
3. Server subscribes to Redis pub/sub channel: order:{orderId}:location
4. Location updates flow: Partner → Kafka → Redis → WebSocket → Customer
5. Disconnect when order delivered
```

### ETA Recalculation
```python
def calculate_eta(partner_location, destination, traffic_data):
    base_distance = calculate_distance(partner_location, destination)
    
    # Factor in traffic
    traffic_multiplier = get_traffic_multiplier(
        partner_location, 
        destination, 
        current_time
    )
    
    # Factor in historical data
    historical_time = get_historical_delivery_time(
        partner_location,
        destination,
        time_of_day=current_time.hour
    )
    
    # Weighted average
    estimated_time = (
        (base_distance / avg_speed) * traffic_multiplier * 0.6 +
        historical_time * 0.4
    )
    
    return estimated_time + buffer_time
```

---

## Deep Dive 5: Payment Flow

### Payment Sequence
```
Order Placement
      |
      v
Payment Service
      |
      | Authorize payment
      v
Payment Gateway (Stripe/Braintree)
      |
      | Auth successful
      v
Order Confirmed
      |
      | ... order lifecycle ...
      |
      v
Order Delivered
      |
      | Capture payment
      v
Payment Captured
      |
      | Settlement to restaurant (T+1)
      | Settlement to partner (weekly)
```

### Split Payment Logic
```python
def settle_order(order):
    total = order.total
    
    # Calculate splits
    platform_fee = total * 0.25  # 25% platform fee
    delivery_fee = order.delivery_fee
    restaurant_share = order.subtotal - platform_fee
    partner_share = delivery_fee * 0.80  # 80% to partner
    
    # Create settlement records
    create_settlement(order.restaurant_id, restaurant_share, "T+1")
    create_settlement(order.delivery_partner_id, partner_share, "weekly")
    
    return {
        "restaurant": restaurant_share,
        "partner": partner_share,
        "platform": platform_fee + (delivery_fee * 0.20)
    }
```

---

## Caching Strategy

| Data | Store | TTL | Invalidation |
|------|-------|-----|--------------|
| Restaurant list | Redis | 5 min | On status change |
| Menu items | Redis | 15 min | On menu update |
| Partner location | Redis | Real-time | Continuous updates |
| Order status | Redis | Until delivered | On status change |
| Surge pricing | Redis | 1 min | Automatic |
| User sessions | Redis | 24 hours | On logout |

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| Restaurant doesn't respond | Auto-cancel after 5 min; full refund |
| Partner cancels mid-delivery | Reassign to next available; compensate customer |
| Payment authorization fails | Don't create order; show error |
| Payment capture fails | Retry with backoff; manual review after 3 failures |
| Service outage | Circuit breaker; graceful degradation |

---

## Scaling Strategy

### Database Sharding
- **Orders**: Shard by `order_id` (hash-based)
- **Restaurants**: Shard by `city_id`
- **Users**: Shard by `user_id` (hash-based)

### Regional Deployment
```
                    Global DNS
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
    US-West         US-East          Europe
        |               |               |
   +----+----+     +----+----+     +----+----+
   |         |     |         |     |         |
Orders    Search  Orders   Search  Orders  Search
Cluster   Cluster Cluster  Cluster Cluster Cluster
```

---

## Interview Talking Points

1. "Order state machine is the backbone — all transitions are event-driven"
2. "Search uses Elasticsearch for full-text, Redis Geo for proximity"
3. "Delivery assignment uses first-accept-wins with atomic locking"
4. "Payment is two-phase: authorize at order, capture at delivery"
5. "We use WebSockets for real-time tracking to reduce polling"
6. "Caching is aggressive for read-heavy paths like restaurant discovery"

---

## Common Follow-up Questions

### Q: How to handle restaurant overload?
> Implement kitchen capacity limits; pause orders when queue exceeds threshold; show increased prep time to customers.

### Q: How to ensure order delivery accuracy?
> Require photo confirmation; GPS verification at delivery location; customer confirmation.

### Q: How to handle peak hour scaling?
> Auto-scale based on order queue depth; pre-warm caches; increase partner incentives dynamically.

### Q: How to prevent promo code abuse?
> Rate limit per user; device fingerprinting; track anomalous patterns; fraud scoring.

---

## Time-Boxed Interview Flow

| Time | Focus Area |
|------|------------|
| 0-5 min | Clarify scope, state assumptions |
| 5-15 min | High-level architecture |
| 15-25 min | Order lifecycle + state machine |
| 25-35 min | Delivery assignment deep dive |
| 35-45 min | Search/discovery OR payment flow |
| 45-50 min | Scaling + failure handling |
