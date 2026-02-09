# Design ETA Prediction Service

## Interview Opening Statement
> "I'll design an ETA prediction service that estimates delivery times using real-time courier location, restaurant prep time, historical traffic data, and machine-learning signals."

---

## Clarifying Questions to Ask

1. **Primary use cases?** → Pre-order ETA and live ETA updates
2. **Accuracy target?** → Within ±5 minutes for P90
3. **Update frequency?** → Every 30-60 seconds
4. **Traffic data source?** → Internal telemetry + third-party APIs
5. **Include prep time?** → Yes, restaurant-specific

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| ETA requests per second | 50K |
| Active orders needing ETA | 1M |
| ETA updates per order | 20-40 |
| P95 latency | < 200ms |

---

## Functional Requirements

### Pre-order ETA
- Estimate delivery time before checkout
- Incorporate restaurant prep time
- Account for courier availability

### Live ETA
- Update ETA as courier moves
- Adjust for traffic and route changes
- Trigger updates on significant deviation

### Accuracy Feedback
- Compare predicted vs actual times
- Feed errors back for model training

---

## Non-Functional Requirements

### Performance
- ETA computation: **< 200ms P95**
- Batch ETA updates for large order volumes

### Availability
- **99.99%** for ETA service

### Scalability
- Horizontal scaling with stateless compute

### Consistency
- Eventual consistency acceptable for UI

---

## Core Entities / Data Model

### ETARequest
```
ETARequest {
  orderId: UUID
  userId: UUID
  restaurantId: UUID
  deliveryLocation: {lat, lng}
  requestTime: Timestamp
  requestType: PRE_ORDER | LIVE
}
```

### ETAPrediction
```
ETAPrediction {
  orderId: UUID
  predictedTimeMinutes: Float
  confidence: Float
  components: {
    prepTime: Float
    pickupWait: Float
    travelTime: Float
  }
  createdAt: Timestamp
}
```

---

## High Level Architecture

```
Clients (Checkout/Tracking)
   |
   v
ETA API Gateway
   |
   v
ETA Service (Stateless)
   |
   +--------------------------+
   |                          |
   v                          v
Feature Store          Routing/Traffic API
   |                          |
   v                          v
Model Inference Service   Prep Time Service
   |
   v
Redis Cache (ETAs)
```

---

## Deep Dive 1: ETA Calculation Formula

```
ETA = prep_time + pickup_wait + travel_time + buffer
```

### Components
- **prep_time**: restaurant historical median + live queue
- **pickup_wait**: expected courier arrival to restaurant
- **travel_time**: route distance / speed with traffic multiplier
- **buffer**: safety margin (2-3 minutes)

---

## Deep Dive 2: Model Features

### Feature Set
- Restaurant prep time distribution
- Courier density in area
- Historical traffic patterns
- Weather conditions
- Time of day / day of week
- Distance and route complexity

### Feature Store Example
```
FeatureKey: restaurant:{id}:prep_time:hour:{h}
FeatureValue: {p50: 12, p90: 20}
```

---

## Deep Dive 3: Live ETA Updates

### Update Triggers
- Courier moves > 200m
- Delivery route deviation detected
- Prep time status changes (restaurant updates)
- Traffic spike detected

### Batch Update Pipeline
```
Kafka (location updates)
   |
   v
ETA Stream Processor
   |
   v
Recalculate ETAs (batch)
   |
   v
Redis + Push notifications
```

---

## Deep Dive 4: Caching Strategy

| Data | Store | TTL |
|------|-------|-----|
| ETA for order | Redis | 60 sec |
| Restaurant prep time | Redis | 5 min |
| Traffic snapshot | Redis | 2 min |

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| Traffic API down | Use historical traffic averages |
| Feature store stale | Fallback to default prep time |
| Model inference failure | Use rules-based baseline |

---

## Interview Talking Points

1. "ETA is decomposed into prep + pickup + travel for clarity"
2. "We combine ML predictions with deterministic safeguards"
3. "Caching reduces repeated computation at scale"
4. "Live updates are event-driven to minimize noise"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements |
| 5-15 min | Architecture |
| 15-25 min | ETA formula & model features |
| 25-35 min | Live updates pipeline |
| 35-45 min | Caching + failure handling |
| 45-50 min | Tradeoffs |
