# Design Restaurant Feed / Discovery Service

## Interview Opening Statement
> "I'll design a restaurant discovery service that serves nearby restaurants with search, filters, and ranking, optimized for low latency and personalized results at scale."

---

## Clarifying Questions to Ask

1. **Primary use case?** → Browsing and searching nearby restaurants
2. **Ranking factors?** → Distance, rating, delivery time, personalization
3. **Personalization required?** → Yes, based on user history
4. **Search scope?** → Restaurant names + cuisines + menu items
5. **Real-time availability?** → Yes, exclude closed restaurants

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Daily Active Users | 10M |
| Restaurants | 500K |
| Search QPS (peak) | 100K |
| Feed QPS (peak) | 200K |
| Query Latency P95 | < 200ms |

---

## Functional Requirements

### Discovery
- Show nearby restaurants based on location
- Filter by cuisine, price, rating, delivery time
- Sort by relevance, distance, rating
- Support pagination and infinite scroll

### Search
- Search by restaurant name, cuisine, dish
- Autocomplete and typo tolerance
- Return ranked results with snippets

### Personalization
- Boost restaurants similar to past orders
- Consider user preferences (vegetarian, etc.)
- Prioritize high-conversion restaurants

### Availability
- Exclude closed or paused restaurants
- Reflect dynamic delivery fees and surge

---

## Non-Functional Requirements

### Performance
- Feed response: **< 200ms P95**
- Search response: **< 250ms P95**

### Availability
- **99.99%** for feed and search

### Scalability
- Handle flash sale traffic spikes (10x)
- Support multi-city geo scaling

### Consistency
- Eventual consistency acceptable for ranking
- Strong consistency for availability flags

---

## Core Entities / Data Model

### Restaurant
```
Restaurant {
  restaurantId: UUID
  name: String
  location: {lat, lng}
  cuisines: List<String>
  rating: Float
  priceLevel: Int (1-4)
  avgPrepTime: Int
  deliveryRadius: Float
  isOpen: Boolean
  isPaused: Boolean
  operatingHours: List<TimeWindow>
  popularityScore: Float
  createdAt: Timestamp
}
```

### MenuItem (Searchable)
```
MenuItem {
  itemId: UUID
  restaurantId: UUID
  name: String
  description: String
  price: Decimal
  tags: List<String>
  isAvailable: Boolean
}
```

### UserPreference
```
UserPreference {
  userId: UUID
  cuisineAffinity: Map<String, Float>
  priceSensitivity: Float
  favoriteRestaurants: List<UUID>
  dietaryFlags: List<String>
  lastUpdated: Timestamp
}
```

---

## High Level Architecture

```
Client App
   |
   v
API Gateway
   |
   +-------------------------+
   |                         |
   v                         v
Feed Service            Search Service
   |                         |
   v                         v
Ranking Engine         Elasticsearch
   |                         |
   +-----------+-------------+
               |
               v
         Feature Store
               |
     +---------+---------+
     |                   |
     v                   v
Redis (cache)      PostgreSQL (source)
```

---

## Deep Dive 1: Search Indexing

### Indexing Pipeline
```
Restaurant/Menu Updates
        |
        v
Kafka Change Topic
        |
        v
Indexer Workers
        |
        v
Elasticsearch Index
```

### Elasticsearch Mapping (Simplified)
```
{
  "properties": {
    "name": { "type": "text", "analyzer": "autocomplete" },
    "cuisines": { "type": "keyword" },
    "location": { "type": "geo_point" },
    "rating": { "type": "float" },
    "priceLevel": { "type": "integer" },
    "menuItems": { "type": "nested" }
  }
}
```

---

## Deep Dive 2: Ranking & Personalization

### Ranking Factors
1. Distance (30%)
2. Delivery ETA (20%)
3. Rating (20%)
4. Popularity (15%)
5. Personalization score (15%)

### Personalization Signal
```
personalization_score =
  0.5 * cuisine_affinity +
  0.3 * restaurant_repeat_rate +
  0.2 * price_match
```

---

## Deep Dive 3: Geo Filtering

### Query Flow
```
User location
   |
   v
Geo filter (max radius)
   |
   v
Elasticsearch geo_distance query
   |
   v
Rank + return top N
```

---

## Deep Dive 4: Caching Strategy

| Data | Store | TTL |
|------|-------|-----|
| Feed by geohash + filters | Redis | 5 min |
| Search results | Redis | 2 min |
| Restaurant profile | Redis | 30 min |

Cache key example:
```
feed:{geohash}:{cuisine}:{price}:{sort}
```

---

## Interview Talking Points

1. "We separate feed and search for performance and scaling"
2. "Elasticsearch handles text + geo queries efficiently"
3. "Personalization is a ranking layer, not a separate service"
4. "Caching by geohash reduces redundant queries"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements & assumptions |
| 5-15 min | High-level architecture |
| 15-25 min | Search indexing & query flow |
| 25-35 min | Ranking + personalization |
| 35-45 min | Caching & scaling |
| 45-50 min | Tradeoffs |
