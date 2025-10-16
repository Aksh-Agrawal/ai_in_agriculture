# 3. Tech Stack

This is the **DEFINITIVE** technology selection table - the single source of truth for all development. Every choice balances the PRD's constraints: <100KB bundle size, <3s load on 3G, ₹500-2,000/month budget, offline-first capability, and low-literacy user focus.

## Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|-----------|---------|---------|-----------|
| **Frontend Language** | TypeScript | 5.3+ | Type-safe client code | Catches errors at compile time, shares types with backend via `/shared`, minimal runtime overhead (transpiles to JS) |
| **Frontend Framework** | Preact | 10.19+ | Lightweight React alternative | Only 3KB core vs 45KB React, same JSX/hooks API enables fast development, meets <100KB bundle requirement |
| **UI Component Library** | Custom Components | N/A | Tailored UI components | No library meets bundle budget; custom components ensure accessibility (WCAG AA) and icon-based design for low literacy |
| **State Management** | Preact Signals | Built-in | Reactive state | Built into Preact (zero extra KB), simpler than Redux/Zustand, perfect for FAQ browsing state and offline sync |
| **Backend Language** | Node.js | 20 LTS | Server runtime | Async I/O perfect for API gateway pattern, JavaScript enables code sharing with frontend, Railway native support |
| **Backend Framework** | Express | 4.18+ | REST API server | Minimal, flexible, well-documented, middleware ecosystem for auth/CORS/compression |
| **API Style** | REST | N/A | HTTP JSON API | Simple CRUD for FAQs, smaller client code than GraphQL (~0KB vs ~30KB), versioned `/api/v1/` for future compatibility |
| **Database** | PostgreSQL | 14+ | Primary data store | Full-text search for Hindi (pg_trgm extension), JSONB for flexible FAQ metadata, free on Railway, proven reliability |
| **Cache** | IndexedDB (client) | Browser API | Offline FAQ storage | Browser-native (0KB), stores 60%+ FAQs for offline access, persistent across sessions |
| **File Storage** | Cloudflare R2 | S3-compatible | Crop image uploads | 10GB free tier, S3-compatible API, CDN delivery, no egress fees unlike AWS S3 |
| **Authentication** | None (MVP) | N/A | No user accounts Phase 1 | PRD specifies zero registration for MVP; defer to JWT in Phase 2 when profiles added |
| **Frontend Testing** | Vitest | 1.0+ | Unit/component tests | Fast (Vite-native), Jest-compatible API, ESM-first, <1s test runs for TDD workflow |
| **Backend Testing** | Jest | 29+ | API/service tests | Industry standard, excellent Express integration, snapshot testing for API responses |
| **E2E Testing** | Playwright | 1.40+ | Critical user journeys | Fast, reliable, multi-browser, mobile device emulation for Android testing |
| **Build Tool** | Vite | 5.0+ | Frontend bundler | Ultra-fast HMR, optimal tree-shaking for <100KB goal, native ESM, Preact plugin support |
| **Bundler** | Rollup (via Vite) | Built-in | Production builds | Vite uses Rollup for production, best-in-class code splitting and minification |
| **IaC Tool** | None (MVP) | N/A | Infrastructure as Code | Railway/Netlify use UI config initially; defer to Terraform if multi-cloud needed in Phase 2 |
| **CI/CD** | GitHub Actions | N/A | Automated testing/deploy | Free for public repos (2,000 min/month private), tight GitHub integration, deploy on merge to `main` |
| **Monitoring** | Railway Metrics | Built-in | Basic uptime/performance | Free tier includes CPU/memory/response time; upgrade to Sentry if needed |
| **Logging** | Winston | 3.11+ | Structured backend logs | JSON logging, multiple transports, log levels for production debugging |
| **CSS Framework** | Custom CSS + Variables | N/A | Styling | No framework meets <50KB CSS budget; custom ensures WCAG AA contrast, large touch targets (44px), readable fonts |
| **Icon Library** | Feather Icons (subset) | 4.29 | UI icons | Self-host only needed icons (~5-10), inline SVG for performance, 24px default aligns with accessibility |
| **Offline Cache** | Workbox | 7.0+ | Service worker toolkit | Google's best-practice library, precaching + runtime caching strategies, 10KB overhead acceptable |
| **Image Optimization** | Sharp (backend) | 0.33+ | Image processing | Resize/compress uploads before R2 storage, WebP generation with JPEG fallback, fast native bindings |
| **HTTP Client** | Native Fetch API | Browser API | API calls | Zero dependencies (0KB), browser-native, async/await syntax, polyfill not needed for Android 6+ Chrome |
| **Form Validation** | Custom + Validator.js | 13.11+ | Input sanitization | Lightweight validation library (5KB), prevents XSS/injection, backend validation mirrors frontend |
| **Date/Time** | date-fns | 3.0+ | Date manipulation | Small (5-10KB tree-shaken), immutable API, i18n support for Hindi date formats |
| **Environment Config** | dotenv | 16.3+ | Environment variables | Standard .env file management, Railway/Netlify native support |

---
