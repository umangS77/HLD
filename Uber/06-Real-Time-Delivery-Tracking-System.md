# Design Real-Time Delivery Tracking System

## Interview Opening Statement
> "I'll design a real-time delivery tracking system that ingests courier GPS updates, processes them at scale, and streams live location and ETA updates to customers and restaurants with low latency."

---

## Clarifying Questions to Ask

1. **Update frequency?** → Every 3-5 seconds per courier
2. **Who needs tracking?** → Customer + restaurant + support
3. **Transport?** → WebSockets preferred for live updates
4. **Accuracy requirement?** → Within 10-20 meters
5. **Historical tracking?** → Keep last 24 hours

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Active couriers | 200K |
| Location updates | 5 sec per courier |
| Updates per second | 40K |
| Concurrent tracking sessions | 1M |
| P95 latency | < 1 second |

---

## Functional Requirements

### Location Ingestion
- Receive GPS updates from courier app
- Validate and normalize coordinates
- Detect stale or invalid updates

### Live Tracking
- Stream courier location to customers in real-time
- Show courier path on map
- Update ETA dynamically

### Observability
- Provide support view with courier trail
- Detect offline or stuck couriers

---

## Non-Functional Requirements

### Performance
- End-to-end location update latency: **< 1s P95**
- ETA update latency: **< 2s P95**

### Availability
- **99.99%** for tracking pipeline

### Scalability
- Support 10x spikes (peak events)

### Consistency
- Eventual consistency acceptable for map UI
- Strong consistency for courier status (online/offline)

---

## Core Entities / Data Model

### CourierLocation (Hot)
```
CourierLocation {
  courierId: UUID
  lat: Float
  lng: Float
  speed: Float
  heading: Float
  accuracy: Float
  timestamp: Timestamp
  geohash: String
}
```

### TrackingSession
```
TrackingSession {
  sessionId: UUID
  orderId: UUID
  customerId: UUID
  courierId: UUID
  status: ACTIVE | ENDED
  createdAt: Timestamp
  endedAt: Timestamp
}
```

### CourierTrail (Cold)
```
CourierTrail {
  courierId: UUID
  orderId: UUID
  path: List<LocationPoint>
  storedAt: Timestamp
}
```

---

## High Level Architecture

```
Courier App
   |
   v
Location Ingest API (gRPC/WebSocket)
   |
   v
Kafka (location topic, partition by courierId)
   |
   +-------------------+
   |                   |
   v                   v
Stream Processor    ETA Service
   |                   |
   v                   v
Redis (hot)       Redis (ETAs)
   |
   v
WebSocket Gateway
   |
   v
Customer App / Restaurant App
```

---

## Deep Dive 1: Location Ingestion & Validation

### Pipeline
```
Courier GPS -> Ingest API -> Kafka -> Stream Processor -> Redis
```

### Validation Rules
- Reject impossible jumps (> 1km in 5s)
- Reject stale timestamps (> 30s old)
- Clamp accuracy if > 100m

---

## Deep Dive 2: Real-Time Streaming

### WebSocket Flow
```
Client opens /tracking/{orderId}
   |
   v
WS Gateway subscribes to Redis pub/sub channel
   |
   v
Courier updates -> Redis -> Pub/Sub -> WS -> Client
```

### Update Throttling
- Only send updates if distance change > 20m
- Max 1 update / second per client

---

## Deep Dive 3: ETA Updates

### ETA Calculation
```
ETA = (distance / avg_speed) * traffic_multiplier + buffer
```

### Inputs
- Current courier location
- Destination location
- Traffic model (historical)
- Restaurant prep completion time

---

## Deep Dive 4: Storage Strategy

| Data | Store | TTL |
|------|-------|-----|
| Latest courier location | Redis | 2 min |
| Active tracking session | Redis | 30 min |
| Courier trails | Object store | 7 days |

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| Courier offline | Use last known location with “stale” badge |
| Kafka lag | Backpressure + autoscale consumers |
| WS server down | Clients reconnect to another node |

---

## Interview Talking Points

1. "We use Kafka to decouple ingestion from streaming"
2. "Redis stores hot location data for low latency"
3. "WebSockets provide efficient real-time updates"
4. "Validation prevents GPS noise from polluting the UI"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements |
| 5-15 min | Architecture |
| 15-25 min | Streaming design |
| 25-35 min | ETA + validation |
| 35-45 min | Scaling + failures |
| 45-50 min | Tradeoffs |
