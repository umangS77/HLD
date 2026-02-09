# Design Uber Ride-Sharing System

## Interview Opening Statement
> "I'll focus on the core ride-hailing flow — rider requests ride → driver matching → trip lifecycle → location tracking → payment. I'll exclude the maps routing engine and focus on the backend platform."

---

## Clarifying Questions to Ask

1. **Single city or global?** → Assume multi-city
2. **Real-time location required?** → Yes
3. **Scale expectations?** → Millions of users
4. **Include payments?** → Yes, but high-level
5. **Surge pricing?** → Include basic model

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Active Riders | 5M |
| Active Drivers | 1M |
| Peak RPS | 200K |
| Location Updates | Every 2-5 seconds per driver |
| Trips/Day | 20M+ |

---

## Functional Requirements

### Rider Features
- Request a ride
- View nearby drivers
- Get ETA
- Track driver in real-time
- Cancel ride
- Pay for ride
- Rate driver

### Driver Features
- Go online/offline
- Send live location
- Accept/reject ride requests
- Start/end trip

### System Features
- Match rider with nearest available driver
- Track trip lifecycle
- Real-time location tracking
- Fare estimation
- Trip history
- Push notifications

---

## Non-Functional Requirements

### Performance
- Matching latency: **< 1-2 seconds**
- Location update processing: **< 500ms**
- High ETA accuracy

### Availability
- **99.99%** for trip flow
- Matching service must be highly available

### Scalability
- Handle millions of drivers sending location pings
- Horizontal scaling required

### Consistency
- Driver availability → **Strong consistency**
- Location updates → **Eventual consistency** (acceptable)

### Reliability
- No double booking of drivers
- Idempotent trip creation

### Observability
- Trip state logs
- Driver availability metrics
- Matching latency tracking

---

## Core Entities / Data Model

### User
```
User {
  userId: UUID
  type: RIDER | DRIVER
  rating: Float
  profile: Profile
  createdAt: Timestamp
}
```

### DriverState (Hot Data - Redis)
```
DriverState {
  driverId: UUID
  currentLocation: {lat, lng}
  status: AVAILABLE | BUSY | OFFLINE
  lastUpdateTime: Timestamp
  vehicleType: String
  currentTripId: UUID (nullable)
}
```

### RideRequest
```
RideRequest {
  requestId: UUID
  riderId: UUID
  pickupLocation: {lat, lng}
  dropLocation: {lat, lng}
  status: PENDING | MATCHED | EXPIRED | CANCELLED
  timestamp: Timestamp
  expiresAt: Timestamp
}
```

### Trip
```
Trip {
  tripId: UUID
  driverId: UUID
  riderId: UUID
  startTime: Timestamp
  endTime: Timestamp
  route: List<Location>
  fare: Decimal
  status: REQUESTED | MATCHED | DRIVER_EN_ROUTE | STARTED | COMPLETED | CANCELLED
  version: Int  // For optimistic locking
}
```

### Payment
```
Payment {
  paymentId: UUID
  tripId: UUID
  amount: Decimal
  paymentStatus: PENDING | COMPLETED | FAILED | REFUNDED
  method: CARD | WALLET | CASH
  idempotencyKey: String
}
```

---

## High Level Architecture

```
                        +------------------+
                        |   Mobile Apps    |
                        | (Rider / Driver) |
                        +--------+---------+
                                 |
                                 v
                        +------------------+
                        |   API Gateway    |
                        | (Auth, Rate Limit)|
                        +--------+---------+
                                 |
     +---------------------------+---------------------------+
     |              |            |            |              |
     v              v            v            v              v
+---------+  +-------------+  +--------+  +-----------+  +--------+
|  User   |  |RideRequest  |  | Driver |  | Matching  |  |  Trip  |
| Service |  |  Service    |  | Service|  | Service   |  | Service|
+---------+  +-------------+  +--------+  +-----------+  +--------+
     |              |            |            |              |
     +---------------------------+---------------------------+
                                 |
                                 v
                        +------------------+
                        |   Event Stream   |
                        |     (Kafka)      |
                        +--------+---------+
                                 |
               +-----------------+-----------------+
               |                 |                 |
               v                 v                 v
         +-----------+     +-----------+     +------------+
         | Location  |     | Pricing   |     |Notification|
         | Pipeline  |     | Service   |     | Service    |
         +-----------+     +-----------+     +------------+
               |                 |
               v                 v
          +---------+       +----------+
          | Redis   |       |  Redis   |
          | GeoIdx  |       |  Surge   |
          +---------+       +----------+

+------------------+     +------------------+
|   Trip DB (SQL)  |     |  User DB (SQL)   |
+------------------+     +------------------+
```

---

## Key API Endpoints

### Request Ride
```
POST /v1/rides/request
{
  "riderId": "uuid",
  "pickupLocation": {"lat": 12.97, "lng": 77.59},
  "dropLocation": {"lat": 12.93, "lng": 77.63},
  "vehicleType": "SEDAN"
}

Response: {
  "requestId": "uuid",
  "estimatedFare": 250,
  "eta": "5 mins",
  "surgeMultiplier": 1.2
}
```

### Driver Location Update
```
POST /v1/driver/location
{
  "driverId": "uuid",
  "location": {"lat": 12.97, "lng": 77.59},
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Accept Ride
```
POST /v1/rides/{requestId}/accept
{
  "driverId": "uuid"
}
```

### Trip Status Update
```
PATCH /v1/trips/{tripId}/status
{
  "status": "STARTED" | "COMPLETED",
  "location": {"lat": 12.97, "lng": 77.59}
}
```

---

## Deep Dive 1: Driver Location Tracking

### Problem
Millions of drivers sending location updates every 3-5 seconds.

### Solution Architecture

```
Driver App
    |
    | GPS update (every 3 sec)
    v
Location Ingest API (WebSocket / gRPC Streaming)
    |
    v
Load Balancer
    |
    v
Location Stream Service
    |
    | - Validate coordinates
    | - Enrich with driver metadata
    | - Compute geohash
    v
Kafka Location Topic (partitioned by driverId)
    |
    v
Location Processor Workers
    |
    | - Update driver state
    | - Update geo index
    v
Redis Cluster
    |
    +-- driverId → {lat, lng, timestamp, status}
    +-- geohash:abc123 → Set<driverId>
```

### Storage Strategy
- **Hot Store**: Redis with geohash indexing
- **Key Patterns**:
  - `driver:{driverId}:location` → Latest location
  - `geo:{geohash}:drivers` → Set of driver IDs in that cell

### Geohash Explanation
- Geohash divides the world into grid cells
- 6-character geohash ≈ 1.2km x 0.6km
- Query nearby: fetch current cell + 8 neighbors

---

## Deep Dive 2: Matching Algorithm

### Flow
```
        Ride Request Event (from Kafka)
                    |
                    v
            Matching Worker
                    |
                    v
          Compute Geohash Cell (pickup location)
                    |
                    v
    Query Redis Geo Index (cell + 8 neighbors)
                    |
                    v
           Candidate Driver List
                    |
                    v
          Filter: AVAILABLE status only
                    |
                    v
              Ranking Algorithm
              - Distance (weight: 40%)
              - Driver rating (weight: 20%)
              - ETA (weight: 25%)
              - Acceptance rate (weight: 15%)
                    |
                    v
          Top N Drivers Selected
                    |
                    v
          Offer Dispatch (parallel)
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
    Driver A    Driver B    Driver C
        |
        | Accept (first wins)
        v
   Atomic Driver Lock (Redis SETNX)
        |
        v
   Trip Created
```

### Preventing Double Booking
```python
# Pseudocode for atomic driver assignment
def assign_driver(driver_id, trip_id):
    lock_key = f"driver_lock:{driver_id}"
    
    # Atomic lock acquisition
    acquired = redis.setnx(lock_key, trip_id)
    if not acquired:
        return False  # Driver already assigned
    
    redis.expire(lock_key, 60)  # TTL for safety
    
    # Update driver status atomically
    redis.hset(f"driver:{driver_id}", {
        "status": "BUSY",
        "currentTripId": trip_id
    })
    
    return True
```

### Offer Expiration
- Offers expire after 15 seconds
- If no driver accepts, re-run matching with expanded radius

---

## Deep Dive 3: Trip Lifecycle State Machine

```
                    REQUESTED
                        |
                        | (driver matched)
                        v
                     MATCHED
                        |
                        | (driver starts moving)
                        v
                 DRIVER_EN_ROUTE
                        |
                        | (driver arrives, rider boards)
                        v
                     STARTED
                        |
                        | (reach destination)
                        v
                    COMPLETED

Cancel Paths:
- REQUESTED → CANCELLED (rider cancels)
- MATCHED → CANCELLED (rider/driver cancels)
- DRIVER_EN_ROUTE → CANCELLED (with penalty logic)
- STARTED → ABORTED (emergency)
```

### State Persistence
- Store in PostgreSQL with versioning
- Optimistic locking prevents race conditions
- All transitions emit events to Kafka

---

## Deep Dive 4: Surge Pricing

### Architecture
```
                    Pricing Service
                          |
    +---------------------+---------------------+
    |                     |                     |
    v                     v                     v
Supply Calculator   Demand Calculator    Surge Engine
(drivers/region)    (requests/region)    (compute multiplier)
    |                     |                     |
    +---------------------+---------------------+
                          |
                          v
                   Redis Cache
              (geohash → multiplier)
                          |
                          v
              TTL: 60 seconds
```

### Calculation
```
surge_multiplier = base_multiplier + (demand / supply - threshold) * scaling_factor

Where:
- base_multiplier = 1.0
- threshold = 0.7 (demand/supply ratio)
- scaling_factor = 0.5
- Cap at 3.0x
```

---

## Deep Dive 5: Scaling Strategy

### Geo-Partitioning
```
                Global Traffic
                      |
             Geo Routing Layer (DNS/LB)
                      |
      +---------------+---------------+
      |               |               |
      v               v               v
   Region A        Region B        Region C
   (US-West)       (US-East)       (Europe)

Each Region Contains:
├── Matching Cluster
├── Redis Geo Shard
├── Driver Pool
├── Trip DB Shard
└── Kafka Cluster
```

### Partitioning Keys
- **Driver data**: Partition by city/region
- **Trip data**: Partition by trip creation time (for time-series queries)
- **Geo index**: Partition by geohash prefix

---

## Failure Handling

| Failure Scenario | Handling Strategy |
|------------------|-------------------|
| Matching service down | Fallback queue with retry; circuit breaker |
| Driver accepts but network drops | Confirmation timeout (15s); auto-reassign |
| Location update loss | Use last known location with timestamp; stale threshold |
| Payment failure | Retry with exponential backoff; async settlement |
| Redis cluster failure | Replica failover; fallback to slower DB queries |

---

## Interview Talking Points

> **Say these while explaining:**

1. "Driver location is hot data — Redis only, never hits disk for reads"
2. "Matching must be partitioned by geohash to avoid hotspots"
3. "We use async pipeline for ingestion to handle burst load"
4. "All state changes are event-driven for auditability"
5. "Driver lock must be atomic to prevent double assignment"
6. "Trip creation must be idempotent using request ID"
7. "Geo index sharding avoids hotspot cells in popular areas"
8. "Offers expire to prevent deadlocks in matching"

---

## Common Follow-up Questions

### Q: How to handle hotspot areas (airports, stadiums)?
> Use dynamic geohash splitting — break large cells into smaller ones when driver density is high.

### Q: How to prevent driver spam accepts?
> Track acceptance score; throttle drivers with low scores; require minimum time before accepting another ride.

### Q: How to reduce matching latency?
> Pre-compute driver pools by geohash; use read replicas; cache popular routes.

### Q: How to replay trip events for debugging?
> Event sourcing with Kafka; retain events for 30 days; rebuild state by replaying.

### Q: How to support ride pooling?
> Route overlap matching; share segments of trips; dynamic pricing for shared rides.

---

## Time-Boxed Interview Flow

| Time | Focus Area |
|------|------------|
| 0-5 min | Clarify scope, state assumptions |
| 5-15 min | High-level architecture diagram |
| 15-25 min | Entities + API design |
| 25-35 min | Matching + geo indexing deep dive |
| 35-45 min | Scaling & failure handling |
| 45-50 min | Tradeoffs & extensions |
