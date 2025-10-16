# 2. High Level Architecture

## 2.1 Technical Summary

AKM employs a **monolithic Progressive Web Application (PWA) architecture** with aggressive offline-first optimization, deployed on serverless infrastructure to minimize costs while serving rural Indian farmers on budget Android devices with unreliable 2G/3G connectivity.

**Core Architectural Decisions:**

The frontend is built as a **lightweight PWA** using Preact (3KB alternative to React) with aggressive service worker caching, delivering icon-based navigation optimized for low-literacy users. The backend runs as a **Node.js Express API** on Railway's free tier, backed by PostgreSQL with full-text search extensions for Hindi language queries. Image recognition integrates externally via Kindwise Plant ID API, keeping the core monolith lean.

**Key Integration Points:**
- RESTful JSON API between frontend and backend (versioned at `/api/v1/`)
- Service workers cache 60%+ of FAQ content for offline access
- Browser-native Web Speech API for voice input/output (no external services)
- Kindwise API called server-side to protect API keys

**Infrastructure Platform:**
Netlify (frontend static hosting) + Railway (backend + PostgreSQL) leverages free tiers to stay within ₹500-2,000/month budget, with Cloudflare CDN for asset delivery and DDoS protection.

**PRD Alignment:**
This architecture directly addresses the PRD's core constraints: <3s page load on 3G (via aggressive caching and <100KB bundles), 80%+ low-literacy navigation success (icon-based UI), 60%+ offline feature access (service workers), and 85%+ query resolution (200-500 curated FAQs with full-text search).

## 2.2 Platform and Infrastructure Choice

**Selected Platform: Netlify + Railway + Cloudflare**

**Key Services:**
- **Frontend Hosting:** Netlify (100GB bandwidth/month free, automatic HTTPS, deploy previews)
- **Backend API:** Railway (Node.js Express, $5/month starter credit, later $5/month paid)
- **Database:** Railway PostgreSQL (shared instance, 1GB storage free tier)
- **File Storage:** Cloudflare R2 (10GB free storage for uploaded crop images)
- **CDN:** Cloudflare (free tier for static assets, edge caching)
- **DNS:** Cloudflare (free with DDoS protection)

**Deployment Host and Regions:**
- Netlify: Global edge network with primary CDN nodes in Asia-Pacific (Singapore, Mumbai)
- Railway: Deploy to `ap-south-1` (Mumbai) for lowest latency to rural India
- Cloudflare: Automatic routing to nearest edge location (India has 10+ locations)

## 2.3 Repository Structure

**Structure: Monorepo**

**Monorepo Tool: npm workspaces (built-in, no extra dependencies)**

**Package Organization:**
```
ai_in_agriculture/
├── frontend/          # Preact PWA application
├── backend/           # Node.js Express API
├── shared/            # Shared TypeScript types, constants, utilities
├── docs/              # PRD, architecture, ADRs
└── package.json       # Root workspace configuration
```

## 2.4 High Level Architecture Diagram

```mermaid
graph TB
    subgraph "User Devices"
        A1[Android Browser Chrome]
        A2[Android Browser Firefox]
    end

    subgraph "Cloudflare Edge CDN"
        CDN[Static Assets Cache]
    end

    subgraph "Netlify Frontend"
        FE[Preact PWA<br/>Service Workers<br/>IndexedDB Cache]
    end

    subgraph "Railway Backend"
        API[Express REST API<br/>/api/v1/*]
        PG[(PostgreSQL<br/>FAQ Database<br/>Full-Text Search)]
    end

    subgraph "External Services"
        R2[Cloudflare R2<br/>Image Storage]
        KAPI[Kindwise Plant ID API<br/>Image Recognition]
        SPEECH[Web Speech API<br/>Browser Native]
    end

    A1 -->|HTTPS| CDN
    A2 -->|HTTPS| CDN
    CDN -->|Cache Miss| FE
    FE -->|API Calls| API
    FE -.->|Voice I/O| SPEECH
    FE -.->|Offline Cache| FE
    API --> PG
    API -->|Upload Images| R2
    API -->|Disease Recognition| KAPI

    style FE fill:#90EE90
    style API fill:#87CEEB
    style PG fill:#FFD700
    style CDN fill:#FFA500
```

## 2.5 Architectural Patterns

**Core patterns guiding development:**

- **Progressive Web App (PWA) Pattern** - Service workers, offline-first, installable web app - _Rationale:_ Delivers app-like experience without app store friction, critical for offline access in rural areas with poor connectivity

- **JAMstack Architecture (Modified)** - Static frontend with API backend, aggressive edge caching - _Rationale:_ Optimal performance for content-heavy FAQ delivery, reduces server costs, enables instant global distribution

- **Offline-First Pattern** - IndexedDB + Service Workers cache primary content, sync when online - _Rationale:_ PRD requires 60%+ features work offline; farmers can't rely on consistent connectivity in fields

- **Icon-Based Navigation Pattern** - Visual symbols over text menus for primary navigation - _Rationale:_ 45-50% of users have limited literacy; universal icons reduce cognitive load and enable zero-training usage

- **Repository Pattern (Backend)** - Abstract database access behind repository interfaces - _Rationale:_ Enables unit testing without database, provides migration path if switching from PostgreSQL to NoSQL later

- **API Gateway Pattern** - Single `/api/v1/` entry point with versioning - _Rationale:_ Future-proofs API changes, enables backward compatibility when adding features

- **Circuit Breaker Pattern (External APIs)** - Graceful degradation when Kindwise API fails - _Rationale:_ Image recognition is enhancement, not blocker; show cached fallback when external service unavailable

- **Lazy Loading & Code Splitting** - Load JavaScript modules on-demand - _Rationale:_ Critical for meeting <100KB bundle size; image recognition code only loads when feature accessed

- **Read-Through Cache Pattern** - Service worker checks IndexedDB, falls back to API, updates cache - _Rationale:_ Transparent offline experience, users don't need to think about connectivity status

---
