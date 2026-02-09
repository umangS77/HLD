# Design Menu & Catalog Service

## Interview Opening Statement
> "I'll design a menu and catalog service that manages restaurant menus, item availability, and pricing, while supporting high read throughput and frequent updates."

---

## Clarifying Questions to Ask

1. **Menu update frequency?** → High, restaurants update daily
2. **Versioning required?** → Yes, for audit and rollback
3. **Availability updates?** → Real-time (item out of stock)
4. **Localization?** → Multi-language support
5. **Search integration?** → Menu items indexed in search

---

## Scale Assumptions

| Metric | Value |
|--------|-------|
| Active restaurants | 500K |
| Menu items total | 50M |
| Read QPS | 200K |
| Write QPS | 5K |
| P95 latency | < 150ms |

---

## Functional Requirements

### Menu Management
- Create/update/delete menu items
- Support categories and sections
- Support modifiers (size, add-ons)
- Set item availability and prep times

### Pricing & Promotions
- Base price and overrides
- Time-based pricing (happy hours)
- Store-specific discounts

### Versioning
- Track menu revisions
- Rollback to previous version
- Audit menu change history

---

## Non-Functional Requirements

### Performance
- Menu fetch: **< 150ms P95**

### Availability
- **99.99%** for reads

### Scalability
- High read volume with caching

### Consistency
- Strong consistency for menu updates
- Eventual consistency for search index

---

## Core Entities / Data Model

### Menu
```
Menu {
  menuId: UUID
  restaurantId: UUID
  version: Int
  status: ACTIVE | DRAFT
  createdAt: Timestamp
}
```

### MenuSection
```
MenuSection {
  sectionId: UUID
  menuId: UUID
  name: String
  orderIndex: Int
}
```

### MenuItem
```
MenuItem {
  itemId: UUID
  menuId: UUID
  name: String
  description: String
  price: Decimal
  isAvailable: Boolean
  prepTime: Int
  modifiers: List<ModifierGroup>
}
```

---

## High Level Architecture

```
Restaurant Dashboard
   |
   v
Catalog API
   |
   v
Catalog Service
   |
   +--------------------+
   |                    |
   v                    v
PostgreSQL           Redis Cache
   |
   v
Kafka (menu updates)
   |
   v
Search Indexer
```

---

## Deep Dive 1: Menu Versioning

### Version Flow
```
Update menu → Create new version → Mark ACTIVE → Archive old
```

### Benefits
- Rollback support
- Audit trail
- Safe deploy for large changes

---

## Deep Dive 2: Availability Updates

### Real-time Update Path
```
Restaurant -> Catalog Service -> Redis (availability cache) -> Search Index
```

---

## Deep Dive 3: Caching Strategy

| Data | Store | TTL |
|------|-------|-----|
| Menu by restaurantId | Redis | 10 min |
| Item availability | Redis | 1 min |
| Menu sections | Redis | 30 min |

---

## Failure Handling

| Scenario | Handling |
|----------|----------|
| DB down | Serve stale cache + warning |
| Kafka lag | Retry indexing later |
| Version conflict | Reject update with merge suggestion |

---

## Interview Talking Points

1. "Menus are read-heavy, so caching is critical"
2. "Versioning enables rollback and audit"
3. "Availability is updated in Redis for low latency"

---

## Time-Boxed Interview Flow

| Time | Focus |
|------|------|
| 0-5 min | Requirements |
| 5-15 min | Architecture |
| 15-25 min | Versioning |
| 25-35 min | Availability updates |
| 35-45 min | Caching & scaling |
| 45-50 min | Tradeoffs |
