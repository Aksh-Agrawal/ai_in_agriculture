# Technical Assumptions

## Repository Structure: Monorepo

AKM will use a **monorepo approach** with a single repository containing `/frontend`, `/backend`, `/shared`, and `/docs` directories.

**Rationale:**
- Simpler coordination for small team (1-2 developers initially)
- Easier code sharing between frontend and backend (shared types, utilities, constants)
- Unified deployment and version control
- Single CI/CD pipeline reduces complexity
- Atomic commits across full-stack changes

**Trade-off:** As team grows beyond 5 developers, may need to split into separate repos for independent deployment cadence. Acceptable for MVP phase.

## Service Architecture

**Phase 0-1 (MVP): Monolithic Architecture**

Single backend service handling all API endpoints, database access, and business logic.

**Components:**
- Node.js/Express or Python/FastAPI API server
- PostgreSQL database
- Static file serving for frontend assets
- Service workers for offline caching (client-side)

**Rationale:**
- Fastest development velocity for MVP
- Adequate performance for <10,000 users
- Simpler debugging and deployment
- Lower operational complexity (one service to monitor)
- Aligns with budget constraints (single server instance)

**Phase 2 (Post-MVP): Selective Microservices**

Split specific high-load or isolated domains into separate services:
- **Image Recognition Service:** Isolated for resource-intensive AI operations, separate scaling
- **Notification Service:** SMS/push alerts, scheduled reminders, async job processing
- **Analytics Service:** Usage tracking, metrics aggregation without impacting main API performance

Communication via RESTful APIs, message queue (RabbitMQ or Redis Pub/Sub) for async tasks.

## Testing Requirements

**MVP Testing Strategy: Unit + Integration + Manual**

1. **Unit Testing:**
   - Frontend: Component tests for critical UI logic (search, navigation, voice interface)
   - Backend: API endpoint tests, business logic tests, database query tests
   - Target coverage: 70%+ for business-critical code
   - Tools: Jest (JavaScript) or pytest (Python)

2. **Integration Testing:**
   - API integration tests (frontend ↔ backend)
   - Database integration tests (backend ↔ PostgreSQL)
   - Third-party API mocks (Kindwise, weather APIs)
   - Service worker offline functionality tests

3. **Manual Testing:**
   - **Critical:** Real-device testing on 3-4 budget Android smartphones (different brands, Android versions 6-9)
   - Usability testing with 5-10 low-literacy farmers before Phase 1 launch
   - Network throttling tests (2G/3G simulation)
   - Offline mode validation
   - Voice interface accuracy testing with rural accents

4. **E2E Testing (Limited):**
   - Smoke tests for critical user journeys (homepage → category → answer → feedback)
   - Run before each deployment
   - Tools: Playwright or Cypress (lightweight setup)

**No automated accessibility testing** initially (manual WCAG AA validation during development), defer to Phase 2.

**Rationale:** Balances quality with MVP speed. Real-device and farmer usability testing more valuable than exhaustive automated test coverage at this stage.

## Additional Technical Assumptions and Requests

**Frontend Technology Stack:**
- **Language:** JavaScript (ES6+) or TypeScript (if team prefers type safety)
- **Framework:** Vanilla JS, Preact, or Alpine.js (NOT React/Vue/Angular - too heavy for budget devices)
- **Build Tool:** Vite or Rollup for fast builds and tree-shaking
- **CSS:** Custom CSS with CSS Variables, NO heavy frameworks (Bootstrap, Tailwind too large)
- **Icon Library:** Feather Icons or Material Icons (CDN-hosted to avoid bundle bloat)
- **Voice:** Web Speech API (browser-native, zero dependencies)
- **Offline:** Service Workers + IndexedDB for caching
- **PWA Manifest:** For "Add to Home Screen" capability

**Backend Technology Stack:**
- **Language/Framework:** Node.js with Express **OR** Python with FastAPI (team choice based on expertise)
- **Database:** PostgreSQL 14+ (free, robust, full-text search support)
- **Caching:** Redis 6+ (optional for Phase 1, required for Phase 2 scaling)
- **File Storage:** Cloudflare R2 (free tier) or MinIO (self-hosted) for image uploads
- **Image Recognition:** Kindwise Plant ID API (start with free tier: 100 requests/day)
- **Analytics:** Self-hosted Plausible Analytics or simple PostgreSQL logging (NO Google Analytics for privacy)

**Hosting & Deployment:**
- **Frontend:** Netlify (free tier: 100GB bandwidth, auto-deploy from Git)
- **Backend:** Railway (free tier: $5/month credit) **OR** Render (free tier with limitations)
- **Database:** Supabase (free tier: 500MB PostgreSQL) **OR** Railway PostgreSQL
- **CDN:** Cloudflare (free tier for static assets, DDoS protection)
- **SSL:** Let's Encrypt via hosting platform (automatic, free)
- **Domain:** Rs 800/year (.in or .com)

**CI/CD:**
- GitHub Actions (free for public repos, 2000 min/month for private)
- Automated testing on push to main branch
- Auto-deploy to production on merge (frontend immediate, backend after tests pass)

**Development Environment:**
- **Version Control:** Git + GitHub
- **Code Style:** ESLint + Prettier (JavaScript) or Black (Python)
- **Environment Variables:** `.env` files (never committed), managed via hosting platform
- **Local Development:** Docker Compose optional (simpler without for small team)

**API Design:**
- **Architecture:** RESTful APIs (Phase 1), consider GraphQL if query complexity grows (Phase 2+)
- **Authentication:** None for Phase 0-1 (no user accounts), JWT tokens for Phase 2 when profiles added
- **Rate Limiting:** Basic rate limiting on public endpoints to prevent abuse (100 requests/minute per IP)
- **Versioning:** `/api/v1/` prefix for future backward compatibility
- **Response Format:** JSON with consistent structure (`{ success: boolean, data: any, error: string }`)

**Security:**
- HTTPS mandatory (all production traffic)
- CORS policies (whitelist frontend domain)
- Input validation and sanitization (all user inputs)
- SQL injection prevention (parameterized queries, ORMs)
- XSS prevention (CSP headers, output encoding)
- No sensitive data in client-side code or logs
- DPDP Act 2023 compliance (minimal data collection, user consent, data deletion on request)

**Performance Targets:**
- Page load: <3 seconds on 3G, <2 seconds on 4G
- Time to interactive: <5 seconds on budget devices (2GB RAM)
- API response time: <200ms for cached queries, <1s for database queries
- Image optimization: WebP format with fallback, lazy loading, max 500KB per image
- Bundle size: Frontend JavaScript <100KB gzipped, CSS <50KB

**Browser Support:**
- Chrome 60+ (primary - 85% of users)
- Firefox 55+
- Edge 79+
- Safari 12+ (limited iOS users but provide basic support)
- NO IE11 support

**Monitoring & Logging:**
- Application logs: Winston (Node.js) or Python logging module
- Error tracking: Sentry (free tier: 5K errors/month) or self-hosted alternative
- Uptime monitoring: UptimeRobot (free tier: 50 monitors)
- Performance monitoring: Lighthouse CI for automated performance audits

**Content Management:**
- FAQ database: PostgreSQL table with full-text search (pg_trgm extension)
- Content updates: Admin API endpoints (Phase 1) → Simple admin UI (Phase 2)
- Version control for content: Track last_updated timestamp, editor_id, change_reason
- Review workflow: Draft → Review → Published states for FAQ entries

**Localization (Phase 2+):**
- i18n framework: i18next (JavaScript) or gettext (Python)
- Translation files: JSON format, one file per language
- Hindi (Phase 1), expand to Tamil, Telugu, Marathi, Bengali, Gujarati (Phase 2)
- RTL support: Not required (all target languages are LTR)

---
