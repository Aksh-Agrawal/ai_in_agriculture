# 6. Components Architecture

Major logical components across frontend and backend.

## 6.1 Frontend Components

**PWA Shell** - Root application container managing service workers, routing, global state, and offline/online synchronization.

**Navigation Component** - Icon-based category navigation optimized for low-literacy users.

**Search & Voice Component** - Handles text search input, voice input via Web Speech API, and displays search results.

**FAQ Display Component** - Renders FAQ content with markdown, displays source attribution, implements text-to-speech.

**Feedback Component** - Collects user ratings (1-5 stars), thumbs up/down, and optional comments.

**Image Recognition Component** - Handles camera access, image capture/upload, displays diagnosis results.

**Offline Cache Manager** - Manages IndexedDB caching strategy, determines which FAQs to cache (top 60%).

**Analytics Tracker** - Privacy-friendly event tracking for page views, search queries, FAQ views.

## 6.2 Backend Components

**API Gateway / Express Server** - Central HTTP server handling all `/api/v1/*` routes, implements CORS, rate limiting, compression.

**FAQ Service** - Business logic for FAQ operations - retrieval, filtering, search, popularity tracking.

**Search Service** - Optimized full-text search using PostgreSQL capabilities, handles Hindi text normalization.

**Feedback Service** - Handles feedback submission, rating aggregation, spam detection.

**Image Recognition Service** - Integrates with Kindwise Plant ID API, manages image uploads to Cloudflare R2.

**Treatment Recommendation Service** - Maintains curated treatment database, maps diagnosed diseases to verified treatments.

**Analytics Service** - Processes analytics events asynchronously, aggregates metrics.

**Repository Layer** - Abstracts database access for all entities (FAQ, Feedback, ImageDiagnosis, Analytics).

## Component Diagram

```mermaid
graph TB
    subgraph "Frontend Components"
        PWA[PWA Shell]
        NAV[Navigation]
        SEARCH[Search & Voice]
        FAQ[FAQ Display]
        FEEDBACK[Feedback]
        IMAGE[Image Recognition]
        CACHE[Offline Cache Manager]
        ANALYTICS_FE[Analytics Tracker]
    end

    subgraph "Service Worker"
        SW[Workbox Service Worker]
        IDB[(IndexedDB Cache)]
    end

    subgraph "Backend API Components"
        GATEWAY[API Gateway Express]
        FAQ_SVC[FAQ Service]
        SEARCH_SVC[Search Service]
        FEEDBACK_SVC[Feedback Service]
        IMAGE_SVC[Image Recognition Service]
        TREATMENT_SVC[Treatment Service]
        ANALYTICS_SVC[Analytics Service]
    end

    subgraph "Data Layer"
        REPO[Repository Layer]
        DB[(PostgreSQL)]
    end

    subgraph "External Services"
        R2[Cloudflare R2 Storage]
        KINDWISE[Kindwise API]
    end

    PWA --> NAV
    PWA --> SEARCH
    PWA --> FAQ
    PWA --> FEEDBACK
    PWA --> IMAGE
    PWA --> CACHE
    PWA --> ANALYTICS_FE

    CACHE --> SW
    SW --> IDB

    NAV --> GATEWAY
    SEARCH --> GATEWAY
    FAQ --> GATEWAY
    FEEDBACK --> GATEWAY
    IMAGE --> GATEWAY
    ANALYTICS_FE --> GATEWAY

    GATEWAY --> FAQ_SVC
    GATEWAY --> SEARCH_SVC
    GATEWAY --> FEEDBACK_SVC
    GATEWAY --> IMAGE_SVC
    GATEWAY --> ANALYTICS_SVC

    FAQ_SVC --> REPO
    SEARCH_SVC --> REPO
    FEEDBACK_SVC --> REPO
    IMAGE_SVC --> REPO
    IMAGE_SVC --> TREATMENT_SVC
    ANALYTICS_SVC --> REPO
    TREATMENT_SVC --> REPO

    REPO --> DB

    IMAGE_SVC --> R2
    IMAGE_SVC --> KINDWISE
```

---
