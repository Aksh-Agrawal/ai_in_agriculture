# 8. Core Workflows

## 8.1 Workflow: FAQ Search and View (Online)

```mermaid
sequenceDiagram
    actor Farmer
    participant UI as Frontend UI
    participant SW as Service Worker
    participant API as Backend API
    participant DB as PostgreSQL

    Farmer->>UI: Types search query
    UI->>SW: Check cache
    SW-->>UI: Cache miss
    UI->>API: GET /api/v1/search?q=query
    API->>DB: Full-text search
    DB-->>API: Matching FAQs
    API-->>UI: Search results
    UI->>Farmer: Display results

    Farmer->>UI: Tap result
    UI->>API: GET /api/v1/faqs/{id}
    API->>DB: SELECT FAQ + related
    DB-->>API: FAQ data
    API->>DB: UPDATE popularity +1
    API-->>UI: FAQ with related
    UI->>Farmer: Display answer
```

## 8.2 Workflow: FAQ View from Offline Cache

```mermaid
sequenceDiagram
    actor Farmer
    participant UI as Frontend UI
    participant SW as Service Worker
    participant IDB as IndexedDB

    Note over Farmer,IDB: Farmer is offline

    Farmer->>UI: Browse categories
    UI->>SW: Request FAQs
    SW->>IDB: Query cached FAQs
    IDB-->>SW: Cached data
    SW-->>UI: Return cached FAQs
    UI->>Farmer: Display list

    Farmer->>UI: Tap FAQ
    UI->>SW: Request FAQ details
    SW->>IDB: Query by ID
    IDB-->>SW: FAQ data
    SW-->>UI: Return cached FAQ
    UI->>Farmer: Display answer

    UI->>UI: Queue analytics event
```

## 8.3 Workflow: Image Recognition with Confidence Threshold

```mermaid
sequenceDiagram
    actor Farmer
    participant UI as Frontend UI
    participant API as Backend API
    participant Sharp as Image Processor
    participant R2 as Cloudflare R2
    participant Kindwise as Kindwise API
    participant DB as PostgreSQL

    Farmer->>UI: Take photo
    UI->>API: POST /diagnose/upload
    API->>Sharp: Resize & compress
    Sharp-->>API: Optimized image
    API->>R2: Upload image
    R2-->>API: Image URL
    API->>Kindwise: POST /identification
    Kindwise-->>API: Diagnosis results

    alt Confidence >= 70%
        API->>DB: Store diagnosis
        API->>DB: Query treatment
        DB-->>API: Treatment data
        API-->>UI: Success response
        UI->>Farmer: Show diagnosis
    else Confidence < 70%
        API->>DB: Store diagnosis
        API-->>UI: Low confidence
        UI->>Farmer: Request better photo
    end
```

---
