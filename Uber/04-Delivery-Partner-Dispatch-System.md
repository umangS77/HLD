# Design Delivery Partner Dispatch System

## Interview Opening Statement
> "I'll design a delivery partner dispatch system that optimally assigns delivery partners to orders based on proximity, availability, and various ranking factors, while handling concurrent requests and ensuring no double assignments."

---

## Clarifying Questions to Ask

1. **Single delivery per partner?** → Yes, one active delivery at a time
2. **Batching allowed?** → Yes, can batch 2-3 orders for same route
3. **Partner preferences?** → Partners can set preferred zones
4. **Assignment strategy?** → Offer-based (partner can accept/reject)
5. **Reassignment?** → Yes, if partner cancels or doesn't pickup

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Active Delivery Partners | 200K |
| Orders per day | 5M |
| Peak assignments/second | 500 |
| Location updates/partner | Every 5 seconds |
| Average assignment time | < 30 seconds |
| Partner acceptance rate | 80% |

---

## Functional Requirements

### Order Assignment
- Assign optimal partner when order is ready for pickup
- Support immediate and scheduled orders
- Handle multi-stop deliveries (batching)

### Partner Management
- Track partner real-time location
- Manage partner availability status
- Handle partner shift schedules
- Track partner capacity (vehicle type)

### Matching Logic
- Find nearby available partners
- Rank partners by multiple factors
- Send delivery offers to selected partners
- Handle offer acceptance/rejection
- Reassign on partner cancellation

### Fairness & Load Balancing
- Distribute orders fairly among partners
- Prevent starvation (partners not getting orders)
- Balance earnings across partners

---

## Non-Functional Requirements

### Performance
- Partner location query: **< 50ms**
- Assignment decision: **< 500ms**
- End-to-end assignment: **< 30 seconds**

### Availability
- **99.99%** for assignment service
- Graceful degradation under load

### Consistency
- **Strong consistency** for partner availability
- No double assignments

### Scalability
- Handle 10x peak load
- Horizontal scaling per region

---

## Core Entities / Data Model

### DeliveryPartner
```
DeliveryPartner {
  partnerId: UUID
  name: String
  phone: String
  email: String
  
  // Vehicle
  vehicleType: BIKE | SCOOTER | CAR
  vehicleNumber: String
  maxCapacity: Int (concurrent orders)
  
  // Status
  status: ONLINE | BUSY | OFFLINE
  currentLocation: {lat, lng, timestamp}
  currentOrderIds: List<UUID>
  
  // Metrics
  rating: Float
  totalDeliveries: Int
  acceptanceRate: Float
  cancellationRate: Float
  avgDeliveryTime: Float
  
  // Preferences
  preferredZones: List<ZoneId>
  maxDeliveryRadius: Float (km)
  shiftStart: Time
  shiftEnd: Time
  
  createdAt: Timestamp
  updatedAt: Timestamp
}
```

### DeliveryOffer
```
DeliveryOffer {
  offerId: UUID
  orderId: UUID
  partnerId: UUID
  
  restaurantLocation: {lat, lng}
  deliveryLocation: {lat, lng}
  estimatedDistance: Float
  estimatedTime: Int (minutes)
  estimatedEarnings: Decimal
  
  status: PENDING | ACCEPTED | REJECTED | EXPIRED
  
  createdAt: Timestamp
  expiresAt: Timestamp
  respondedAt: Timestamp
}
```

### Assignment
```
Assignment {
  assignmentId: UUID
  orderId: UUID
  partnerId: UUID
  
  status: ASSIGNED | PICKED_UP | DELIVERED | CANCELLED
  
  assignedAt: Timestamp
  pickedUpAt: Timestamp
  deliveredAt: Timestamp
  
  actualDistance: Float
  actualTime: Int
  earnings: Decimal
}
```

### PartnerLocation (Hot Data - Redis)
```
PartnerLocation {
  partnerId: UUID
  lat: Float
  lng: Float
  geohash: String
  heading: Float
  speed: Float
  timestamp: Timestamp
  accuracy: Float
}
```

---

## High Level Architecture

```
                    +-------------------+
                    |   Partner App     |
                    +---------+---------+
                              |
              +---------------+---------------+
              |                               |
              v                               v
    +-------------------+           +-------------------+
    | Location Service  |           | Dispatch Service  |
    | (gRPC Streaming)  |           |    (REST API)     |
    +---------+---------+           +---------+---------+
              |                               |
              v                               v
    +-------------------+           +-------------------+
    |      Kafka        |           |   Assignment      |
    | (location topic)  |           |   Orchestrator    |
    +---------+---------+           +---------+---------+
              |                               |
              v                               |
    +-------------------+                     |
    | Location Consumer |                     |
    +---------+---------+                     |
              |                               |
              v                               v
    +-------------------------------------------+
    |              Redis Cluster                 |
    |  +-------------+    +------------------+  |
    |  | Geo Index   |    | Partner State    |  |
    |  | (geohash)   |    | (availability)   |  |
    |  +-------------+    +------------------+  |
    +-------------------------------------------+
              |
              v
    +-------------------+
    |   PostgreSQL      |
    | (partner profile) |
    +-------------------+
```

---

## Key API Endpoints

### Update Partner Location
```
gRPC Streaming:

service LocationService {
  rpc StreamLocation(stream LocationUpdate) returns (Ack);
}

message LocationUpdate {
  string partner_id = 1;
  double lat = 2;
  double lng = 3;
  float heading = 4;
  float speed = 5;
  int64 timestamp = 6;
}
```

### Update Partner Status
```
PATCH /v1/partners/{partnerId}/status
{
  "status": "ONLINE" | "OFFLINE"
}
```

### Accept/Reject Offer
```
POST /v1/offers/{offerId}/respond
{
  "action": "ACCEPT" | "REJECT",
  "reason": "TOO_FAR"  // optional for reject
}
```

### Request Assignment (Internal)
```
POST /v1/internal/assignments
{
  "order_id": "uuid",
  "restaurant_location": {"lat": 12.97, "lng": 77.59},
  "delivery_location": {"lat": 12.93, "lng": 77.63},
  "vehicle_preference": "BIKE",
  "priority": "NORMAL" | "HIGH"
}
```

---

## Deep Dive 1: Location Tracking & Geo-Indexing

### Location Ingestion Flow
```
Partner App (GPS every 5 sec)
         |
         | gRPC stream
         v
Location Service (Load Balanced)
         |
         | Validate & enrich
         v
Kafka (partitioned by partnerId)
         |
         v
Location Consumer Workers
         |
         +-----> Update partner:location:{partnerId} (Redis)
         |       {lat, lng, timestamp, geohash}
         |
         +-----> Update geo index (Redis)
                 GEOADD partner_locations {lng} {lat} {partnerId}
```

### Redis Geo Index Operations
```python
# Add/update partner location
redis.geoadd("partner_locations", lng, lat, partner_id)

# Find partners within radius
nearby = redis.geosearch(
    "partner_locations",
    longitude=restaurant_lng,
    latitude=restaurant_lat,
    radius=5,
    unit="km",
    sort="ASC",  # Nearest first
    count=50
)

# Get distance to specific partner
distance = redis.geodist(
    "partner_locations",
    restaurant_id,  # Stored as reference point
    partner_id,
    unit="km"
)
```

### Geohash-Based Sharding
```
World divided into geohash cells:
- 4 chars: ~39km x 19km (region level)
- 5 chars: ~4.9km x 4.9km (city zone)
- 6 chars: ~1.2km x 0.6km (neighborhood)

Sharding strategy:
- Shard Redis by geohash prefix (first 3-4 chars)
- Each shard handles ~1000 sq km
- Cross-shard queries for boundary cases
```

---

## Deep Dive 2: Assignment Algorithm

### Matching Flow
```
Order Ready Event
       |
       v
Assignment Orchestrator
       |
       v
+------------------+
| 1. Find Nearby   |
|    Partners      |
+--------+---------+
         |
         v
+------------------+
| 2. Filter by     |
|    Eligibility   |
+--------+---------+
         |
         v
+------------------+
| 3. Rank & Score  |
+--------+---------+
         |
         v
+------------------+
| 4. Send Offers   |
|    (Top N)       |
+--------+---------+
         |
    +----+----+----+
    |    |    |    |
    v    v    v    v
   P1   P2   P3   P4
    |
    | First Accept
    v
+------------------+
| 5. Atomic Lock   |
|    & Assign      |
+------------------+
```

### Step 1: Find Nearby Partners
```python
def find_nearby_partners(restaurant_location, radius_km=5.0):
    # Query Redis Geo index
    nearby = redis.geosearch(
        "partner_locations",
        longitude=restaurant_location.lng,
        latitude=restaurant_location.lat,
        radius=radius_km,
        unit="km",
        sort="ASC",
        count=100
    )
    return nearby
```

### Step 2: Filter Eligibility
```python
def filter_eligible_partners(partner_ids, order):
    eligible = []
    
    for pid in partner_ids:
        partner = get_partner_state(pid)
        
        # Status check
        if partner.status != "ONLINE":
            continue
        
        # Capacity check (not maxed out)
        if len(partner.current_orders) >= partner.max_capacity:
            continue
        
        # Vehicle type match
        if order.vehicle_preference and partner.vehicle_type != order.vehicle_preference:
            continue
        
        # Within partner's preferred zone
        if partner.preferred_zones and order.zone not in partner.preferred_zones:
            continue
        
        # Within partner's max radius
        distance = calculate_distance(partner.location, order.restaurant_location)
        if distance > partner.max_delivery_radius:
            continue
        
        eligible.append(partner)
    
    return eligible
```

### Step 3: Ranking Algorithm
```python
def calculate_partner_score(partner, order):
    # Distance score (0-100, lower distance = higher score)
    distance = calculate_distance(partner.location, order.restaurant_location)
    distance_score = max(0, 100 - (distance * 20))  # 5km = 0 score
    
    # Rating score (0-100)
    rating_score = partner.rating * 20  # 5.0 rating = 100
    
    # Acceptance rate score (0-100)
    acceptance_score = partner.acceptance_rate * 100
    
    # Fairness score (partners with fewer recent orders get boost)
    recent_orders = get_recent_order_count(partner.id, hours=2)
    fairness_score = max(0, 100 - (recent_orders * 10))
    
    # ETA score (estimated time to reach restaurant)
    eta_minutes = calculate_eta(partner.location, order.restaurant_location)
    eta_score = max(0, 100 - (eta_minutes * 5))  # 20 min = 0 score
    
    # Weighted combination
    total_score = (
        distance_score * 0.30 +
        rating_score * 0.15 +
        acceptance_score * 0.15 +
        fairness_score * 0.20 +
        eta_score * 0.20
    )
    
    return total_score
```

### Step 4: Send Offers
```python
def send_offers(ranked_partners, order, max_offers=3):
    offer_timeout = 30  # seconds
    
    for partner in ranked_partners[:max_offers]:
        offer = DeliveryOffer(
            offer_id=uuid4(),
            order_id=order.id,
            partner_id=partner.id,
            restaurant_location=order.restaurant_location,
            delivery_location=order.delivery_location,
            estimated_earnings=calculate_earnings(order),
            expires_at=now() + timedelta(seconds=offer_timeout)
        )
        
        # Store offer
        db.save(offer)
        redis.setex(f"offer:{offer.id}", offer_timeout, serialize(offer))
        
        # Send push notification
        notification_service.send(
            partner.id,
            "New Delivery Request",
            offer.to_notification()
        )
    
    return offers
```

### Step 5: Atomic Assignment
```python
def handle_offer_acceptance(offer_id, partner_id):
    # Distributed lock on order
    lock_key = f"order_assignment:{offer.order_id}"
    
    with redis.lock(lock_key, timeout=10):
        # Check offer still valid
        offer = get_offer(offer_id)
        if offer.status != "PENDING" or offer.expires_at < now():
            return AssignmentResult.EXPIRED
        
        # Check order not already assigned
        order = get_order(offer.order_id)
        if order.delivery_partner_id:
            return AssignmentResult.ALREADY_ASSIGNED
        
        # Check partner still available
        partner = get_partner_state(partner_id)
        if partner.status != "ONLINE":
            return AssignmentResult.PARTNER_UNAVAILABLE
        
        # Atomic partner status update
        acquired = redis.setnx(f"partner_busy:{partner_id}", offer.order_id)
        if not acquired:
            return AssignmentResult.PARTNER_BUSY
        
        # Update all states
        offer.status = "ACCEPTED"
        order.delivery_partner_id = partner_id
        partner.status = "BUSY"
        partner.current_orders.append(order.id)
        
        # Save to DB
        db.save_all([offer, order])
        
        # Expire other offers for this order
        expire_pending_offers(order.id, except_offer_id=offer_id)
        
        # Publish assignment event
        kafka.publish("assignment.created", Assignment(...))
        
        return AssignmentResult.SUCCESS
```

---

## Deep Dive 3: Handling Race Conditions

### Scenario: Multiple Partners Accept Same Offer
```
Partner A: Accept offer_123 ─────┐
                                 │
Partner B: Accept offer_123 ─────┼──> Only one wins
                                 │
Partner C: Accept offer_123 ─────┘
```

### Solution: Redis-Based Locking
```python
def accept_offer_atomic(offer_id, partner_id):
    # Use Redis SETNX for atomic claim
    claim_key = f"offer_claim:{offer_id}"
    
    # Try to claim the offer
    claimed = redis.setnx(claim_key, partner_id)
    
    if not claimed:
        # Someone else claimed it
        winner = redis.get(claim_key)
        return {"success": False, "winner": winner}
    
    # Set expiry for safety
    redis.expire(claim_key, 300)
    
    # Proceed with assignment
    return complete_assignment(offer_id, partner_id)
```

### Scenario: Partner Accepts While Order Gets Cancelled
```python
def accept_offer_with_order_check(offer_id, partner_id):
    # Use Lua script for atomic multi-key operation
    lua_script = """
    local offer_status = redis.call('HGET', KEYS[1], 'status')
    local order_status = redis.call('HGET', KEYS[2], 'status')
    
    if offer_status ~= 'PENDING' then
        return {0, 'OFFER_EXPIRED'}
    end
    
    if order_status == 'CANCELLED' then
        return {0, 'ORDER_CANCELLED'}
    end
    
    -- Claim the offer
    local claimed = redis.call('SETNX', KEYS[3], ARGV[1])
    if claimed == 0 then
        return {0, 'ALREADY_CLAIMED'}
    end
    
    -- Update offer status
    redis.call('HSET', KEYS[1], 'status', 'ACCEPTED')
    
    return {1, 'SUCCESS'}
    """
    
    result = redis.eval(
        lua_script,
        keys=[f"offer:{offer_id}", f"order:{order_id}", f"claim:{offer_id}"],
        args=[partner_id]
    )
    
    return result
```

---

## Deep Dive 4: Retry & Reassignment

### No Partner Accepts Scenario
```python
class AssignmentRetryManager:
    def __init__(self):
        self.max_retries = 3
        self.initial_radius = 3.0  # km
        self.radius_increment = 2.0  # km
        self.retry_delay = 30  # seconds
    
    async def assign_with_retry(self, order):
        for attempt in range(self.max_retries):
            radius = self.initial_radius + (attempt * self.radius_increment)
            
            # Find and offer
            partners = find_nearby_partners(order.restaurant_location, radius)
            eligible = filter_eligible_partners(partners, order)
            
            if not eligible:
                await asyncio.sleep(self.retry_delay)
                continue
            
            ranked = rank_partners(eligible, order)
            offers = send_offers(ranked, order)
            
            # Wait for acceptance
            accepted = await wait_for_acceptance(
                order.id, 
                timeout=self.retry_delay
            )
            
            if accepted:
                return accepted
            
            # Log for monitoring
            log_assignment_failure(order.id, attempt, len(eligible))
        
        # All retries exhausted
        escalate_to_manual_assignment(order)
        notify_customer_delay(order)
```

### Partner Cancellation Handling
```python
def handle_partner_cancellation(assignment_id, reason):
    assignment = get_assignment(assignment_id)
    order = get_order(assignment.order_id)
    partner = get_partner(assignment.partner_id)
    
    # Update assignment status
    assignment.status = "CANCELLED"
    assignment.cancellation_reason = reason
    
    # Update partner metrics
    partner.cancellation_count += 1
    partner.cancellation_rate = recalculate_rate(partner)
    
    # Check if order already picked up
    if assignment.picked_up_at:
        # Critical - food is with partner
        handle_post_pickup_cancellation(assignment)
        return
    
    # Release partner
    partner.status = "ONLINE"
    redis.delete(f"partner_busy:{partner.id}")
    
    # Reassign order
    order.delivery_partner_id = None
    reassign_order(order, exclude_partners=[partner.id])
    
    # Notify customer
    notify_customer_reassignment(order)
```

---

## Deep Dive 5: Batching Multiple Orders

### When to Batch
```
Conditions for batching:
1. Same restaurant (pickup location)
2. Delivery locations within 2km of each other
3. Combined delivery time < 20 min more than single
4. Partner has capacity
```

### Batching Algorithm
```python
def find_batch_opportunity(new_order):
    # Find partners with active orders near same restaurant
    nearby_orders = find_orders_near_restaurant(
        new_order.restaurant_location,
        radius_km=0.5,
        status="PREPARING"
    )
    
    for existing_order in nearby_orders:
        partner = get_assigned_partner(existing_order)
        
        if not partner or partner.current_orders >= partner.max_capacity:
            continue
        
        # Check delivery proximity
        delivery_distance = calculate_distance(
            existing_order.delivery_location,
            new_order.delivery_location
        )
        
        if delivery_distance > 2.0:  # km
            continue
        
        # Calculate combined route
        combined_route = calculate_optimal_route([
            existing_order.delivery_location,
            new_order.delivery_location
        ])
        
        # Check time impact
        additional_time = combined_route.total_time - existing_order.estimated_time
        if additional_time > 15:  # minutes
            continue
        
        # Valid batch opportunity
        return BatchOpportunity(
            existing_order=existing_order,
            partner=partner,
            additional_time=additional_time,
            combined_route=combined_route
        )
    
    return None

def execute_batch(batch_opportunity, new_order):
    partner = batch_opportunity.partner
    
    # Update partner's current orders
    partner.current_orders.append(new_order.id)
    
    # Assign new order to same partner
    new_order.delivery_partner_id = partner.id
    new_order.is_batched = True
    new_order.batch_sequence = len(partner.current_orders)
    
    # Update route for both orders
    update_delivery_route(partner, batch_opportunity.combined_route)
    
    # Notify partner of additional pickup
    notify_partner_batch_added(partner, new_order)
```

---

## Monitoring & Metrics

### Key Metrics to Track
```
Assignment Metrics:
- assignment_latency_p99: < 30s
- assignment_success_rate: > 95%
- offers_per_assignment: avg 1.5
- partner_acceptance_rate: > 80%

Location Metrics:
- location_update_lag_p99: < 2s
- geo_query_latency_p99: < 50ms
- stale_location_percentage: < 5%

Fairness Metrics:
- orders_per_partner_variance: low
- earnings_distribution_gini: < 0.3
- partner_idle_time_avg: < 10 min
```

### Alerting Rules
```yaml
alerts:
  - name: HighAssignmentLatency
    condition: assignment_latency_p99 > 45s
    severity: critical
    
  - name: LowAcceptanceRate
    condition: partner_acceptance_rate < 60%
    severity: warning
    
  - name: PartnerLocationStale
    condition: stale_location_percentage > 10%
    severity: warning
```

---

## Interview Talking Points

1. "Geo-indexing with Redis GEOADD enables O(log N) proximity queries"
2. "Ranking considers multiple factors for optimal assignment, not just distance"
3. "Atomic locking prevents double assignment race conditions"
4. "Retry with expanding radius handles sparse partner availability"
5. "Batching improves partner earnings and delivery efficiency"
6. "Fairness scoring prevents partner starvation"

---

## Common Follow-up Questions

### Q: How to handle surge in orders?
> Increase partner incentives dynamically; expand search radius; prioritize high-value orders; queue lower-priority orders.

### Q: How to prevent gaming by partners?
> Track suspicious patterns (always rejecting, going offline near restaurants); temporary bans; acceptance rate thresholds.

### Q: How to handle new partners with no history?
> Boost scores initially for fairness; gradually weight metrics as history builds; pair with experienced partners.

### Q: What if GPS is inaccurate?
> Validate against last known location; reject impossible jumps; use cell tower fallback; mark accuracy in data.

---

## Time-Boxed Interview Flow

| Time | Focus Area |
|------|------------|
| 0-5 min | Clarify requirements, define matching criteria |
| 5-15 min | Architecture + location tracking |
| 15-25 min | Assignment algorithm deep dive |
| 25-35 min | Race conditions + atomic locking |
| 35-45 min | Retry/reassignment OR batching |
| 45-50 min | Monitoring + failure handling |
