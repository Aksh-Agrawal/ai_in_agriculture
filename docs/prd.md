# Agri Knowledge Mentor (AKM) Product Requirements Document (PRD)

## Goals and Background Context

### Goals

- Validate farmer demand for trusted agricultural information through zero-cost WhatsApp pilot before committing to custom development
- Deliver fast (<30 seconds), verified agricultural answers to farmers via visual-first web platform with optional voice interface
- Enable 80%+ of low-literacy farmers to independently navigate and find answers without assistance
- Achieve 85%+ query resolution rate without human escalation through curated FAQ database (200-500 verified Q&As)
- Establish trust through source attribution, agricultural expert verification, and outcome tracking mechanisms
- Support offline access for 60%+ of core features via service worker caching for unreliable rural connectivity
- Build sustainable, scalable platform using free/open-source technology stack (₹500-2,000/month Phase 1 budget)
- Collect pilot usage data to inform Phase 1 technical and UX decisions

### Background Context

Agri Knowledge Mentor (AKM) addresses a paradoxical problem: Indian farmers face information overload rather than scarcity. Multiple sources (government portals, YouTube, WhatsApp groups) provide conflicting agricultural advice, but farmers lack a trusted filter to identify reliable information. This leads to financial losses from bad decisions, missed government scheme opportunities, and decision paralysis.

The Project Brief (completed October 15, 2025) validated through brainstorming that the solution requires **curation over comprehensiveness** and **efficiency over conversation**. Farmers need answers in 30 seconds, not lengthy explanations. Voice interface serves as an accessibility bridge for 45-50% of farmers with limited literacy, not as conversational AI.

The phased approach (WhatsApp Pilot → Web MVP → Image Recognition) de-risks investment by validating demand with zero cost before building custom technology. Technical architecture prioritizes budget smartphone compatibility (₹5,000-10,000 devices, Android 6.0+, 2G/3G connectivity) and offline-first design using free/open-source tools for long-term sustainability.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-10-15 | 1.0 | Initial PRD creation from Project Brief | PM John |

---

## Requirements

### Functional Requirements

**FR1:** System shall provide WhatsApp-based pilot with manual response mechanism where team member sends pre-recorded voice messages matching farmer queries

**FR2:** System shall maintain curated FAQ database of 200-500 verified agricultural Q&As covering crop care, pest/disease management, government schemes, and weather/seasonal topics

**FR3:** System shall display icon-based navigation with universal visual symbols for main categories (crops, pests, weather, government schemes, market prices) optimized for low-literacy users

**FR4:** System shall provide voice input capability using Web Speech API for Chrome/Edge browsers to enable hands-free queries

**FR5:** System shall provide text-to-speech output using Web Speech Synthesis API to read answers aloud in Hindi

**FR6:** System shall implement service worker caching to enable offline access to FAQ database for at least 60% of common queries

**FR7:** System shall require zero registration for initial access, with optional profile creation for saving preferences in Phase 2

**FR8:** System shall display source attribution for every answer (agricultural university, government documentation, expert verification)

**FR9:** System shall provide 5-star rating mechanism with optional comment field for feedback after each answer

**FR10:** System shall track usage analytics including query topics, session duration, return users, satisfaction scores, and offline cache hit rate

**FR11:** System shall support photo upload functionality for crop disease/pest identification via web interface

**FR12:** System shall integrate with Kindwise Plant ID API or AgriGuard for AI-powered image recognition of crop diseases, pests, and nutrient deficiencies

**FR13:** System shall display confidence scores for image recognition results and request additional photos if confidence <70%

**FR14:** System shall provide specific treatment recommendations with actionable next steps based on identified crop issues

**FR15:** System shall implement full-text search capability across FAQ database with Hindi language support

**FR16:** System shall display "last verified date" for time-sensitive content (government schemes, seasonal advice)

**FR17:** System shall support both tap-based navigation and voice query pathways to accommodate different user preferences

**FR18:** System shall implement graceful degradation when connectivity fails, clearly indicating offline vs online features

**FR19:** System shall collect pilot data including farmer questions, response times, satisfaction feedback, and usage patterns

**FR20:** System shall provide admin interface for FAQ content management (create, update, verify, deprecate)

### Non-Functional Requirements

**NFR1:** Page load time must be <3 seconds on 3G connection, target <2 seconds on 4G

**NFR2:** Time to interactive must be <5 seconds on budget Android devices with 2GB RAM

**NFR3:** Platform must work on Android 6.0+ devices (covering 90%+ of rural farmer smartphones)

**NFR4:** Platform must function on budget smartphones (₹5,000-10,000 price range, 3-4 years old)

**NFR5:** Session data usage must average <500KB, with <5MB per day for active users

**NFR6:** Offline cache storage footprint must be <10MB to accommodate limited smartphone storage

**NFR7:** System uptime must be ≥99.5% during operational hours

**NFR8:** Query response time must be <2 seconds for cached answers, <5 seconds for dynamic queries

**NFR9:** Platform must support responsive design across mobile (primary), tablet, and desktop form factors

**NFR10:** Voice API must provide graceful fallback to text input when speech recognition fails or is unavailable

**NFR11:** Image recognition accuracy must be >75% validated against agricultural expert review

**NFR12:** False positive rate for image recognition must be <5% to prevent harmful treatment recommendations

**NFR13:** Infrastructure costs must stay within ₹500-2,000/month budget for Phase 1 using free tier services

**NFR14:** Platform must use only free/open-source technologies with no proprietary licensing fees

**NFR15:** Content updates must propagate to users within 24 hours via service worker update mechanism

**NFR16:** Analytics data collection must comply with minimal data collection principles and DPDP Act 2023

**NFR17:** All production traffic must use HTTPS with Let's Encrypt SSL certificates

**NFR18:** FAQ database must support concurrent read access for 100+ simultaneous users without performance degradation

**NFR19:** Voice message files for WhatsApp pilot must be <500KB each for fast delivery on slow connections

**NFR20:** Platform must support browser back button and deep linking for direct access to specific FAQ topics

---

## User Interface Design Goals

### Overall UX Vision

AKM's user experience prioritizes **speed, simplicity, and accessibility** over feature richness or visual sophistication. The interface design philosophy is "efficiency over elegance" - farmers need answers in under 30 seconds, not beautiful animations or complex interactions.

**Core UX Principles:**

1. **Visual-First with Voice Enhancement** - Icon-based navigation serves as the primary interaction model, with voice input as an optional accelerator for experienced users or hands-free field use
2. **Zero Learning Curve** - Universal symbols and familiar mobile patterns (tap, swipe, back button) require no training or onboarding
3. **Progressive Disclosure** - Start simple (main categories), reveal complexity only when needed (subcategories, filters, advanced search)
4. **Respectful of Time** - Every interaction optimized to minimize taps/time to answer; no forced registration, splash screens, or marketing interruptions
5. **Trustworthy & Authoritative** - Clean, credible design language that signals reliability without looking governmental/bureaucratic (avoid intimidation)
6. **Offline-Aware** - Clear visual indicators of online/offline status, graceful degradation, proactive caching messages

**Emotional Goals:**
- Farmers should feel **confident** (this is the right answer, I can trust it)
- Farmers should feel **efficient** (I got my answer quickly, didn't waste time)
- Farmers should feel **capable** (I can use this without help, despite low digital literacy)

### Key Interaction Paradigms

**1. Icon-Based Category Navigation**
- Home screen displays 5-6 large, tappable category icons (Crops, Pests, Weather, Government Schemes, Market Prices)
- Icons must be culturally appropriate and universally understood by low-literacy users
- Text labels below icons in large, readable Hindi font (18-20pt minimum)
- Tapping category reveals subcategories or common questions as large buttons

**2. Voice Query Shortcut**
- Persistent microphone icon in top-right corner (always visible, always accessible)
- Single tap activates voice input with visual feedback (waveform animation, "Listening..." text)
- Voice query bypasses navigation hierarchy, directly searches FAQ database
- Text transcript displayed for confirmation/editing before search
- Graceful fallback to text input if voice recognition fails

**3. Search-First Alternative Path**
- Prominent search bar at top of home screen (alternative to icon navigation)
- Supports both text typing and voice input within search field
- Auto-suggest/auto-complete based on FAQ database questions
- Fuzzy matching for spelling errors or phonetic Hindi input

**4. Rapid Feedback Loop**
- Every answer displays 5-star rating immediately below content
- Optional "Did this help?" thumbs up/down for quick feedback
- Single tap records feedback, no modal dialogs or forced comments
- Visual confirmation ("Thank you!") then auto-dismisses

**5. Offline Mode Transparency**
- Persistent offline indicator badge (cloud icon with slash) when disconnected
- FAQ content loads normally from cache, image recognition shows "Requires internet connection" placeholder
- Background sync icon appears when reconnected, indicating content updates downloading

### Core Screens and Views

**1. Home Screen (Landing Page)**
- Large category icon grid (2-3 columns depending on screen width)
- Search bar at top
- Voice input shortcut (microphone icon, top-right)
- Optional: Featured/trending question of the day
- Minimal header with AKM logo/name, no hamburger menus or complex navigation

**2. Category View**
- Breadcrumb navigation (Home > Crops) for context
- List or grid of subcategories or common questions
- Each item as large, tappable button with icon + text
- "Can't find your question?" link to search at bottom

**3. Answer Display Page**
- Question at top as heading (confirms farmer found right answer)
- Source attribution badge (e.g., "Verified by: Indian Agricultural Research Institute")
- Answer content in clear, readable Hindi (16pt+ font, short paragraphs)
- "Listen" button to trigger text-to-speech
- Actionable next steps highlighted in colored box
- Last verified date for time-sensitive content
- 5-star rating + optional comment field at bottom
- "Related questions" links at bottom

**4. Image Upload/Diagnosis Screen**
- Simple "Take Photo" or "Upload Photo" large buttons
- Camera preview with guidance overlay ("Center leaf in frame")
- After upload: Loading indicator with encouraging message ("Analyzing your photo...")
- Results: Identified disease/pest name, confidence %, photo thumbnail
- Treatment recommendations with actionable steps
- "Not correct? Upload better photo" option

**5. Search Results Page**
- Query displayed at top ("You searched for: tomato blight")
- Ranked list of matching FAQ entries (question preview + snippet)
- Number of results shown
- Option to refine search or switch to voice

**6. Offline Mode Screen**
- Accessed when user tries online-only feature while offline
- Friendly message: "This feature needs internet connection"
- List of what IS available offline (FAQ browsing, cached answers)
- "Try again when connected" button

### Accessibility: WCAG AA

**AKM commits to WCAG 2.1 Level AA compliance** to ensure accessibility for farmers with varying abilities:

- **Color contrast:** Minimum 4.5:1 ratio for normal text, 3:1 for large text/icons
- **Touch targets:** Minimum 44x44 CSS pixels for all tappable elements (accommodates imprecise taps, older hands)
- **Text sizing:** Support browser zoom up to 200% without horizontal scrolling
- **Alternative text:** All icons have text labels, all images have alt text
- **Keyboard navigation:** Full functionality without mouse/touch (for future desktop use)
- **Voice interface:** Provides alternative input modality for low-literacy users
- **Error messages:** Clear, specific guidance on how to fix issues (not just "Error occurred")

**Beyond WCAG:**
- Field usability: High contrast for bright sunlight readability
- Simple language: Avoid jargon, use farmer-familiar terms
- No time limits: No auto-logout or time-pressured interactions

### Branding

**Design Philosophy: "Trustworthy Simplicity"**

AKM's visual identity should convey **credibility, accessibility, and farmer-centricity** without appearing governmental (which can intimidate) or corporate-commercial (which erodes trust).

**Visual Language:**
- **Color Palette:**
  - Primary: Deep Green (#2D5016) - agriculture, growth, nature
  - Secondary: Warm Orange (#FF8C42) - sun, energy, approachability
  - Neutral: Soft Cream (#F5F1E8) - earth, simplicity
  - Accent: Sky Blue (#87CEEB) - water, weather, clarity
- **Typography:**
  - Sans-serif font optimized for Hindi (Noto Sans Devanagari or similar)
  - High x-height for readability on small screens
  - Bold weights for headings, regular for body
- **Iconography:**
  - Simple, filled (not outlined) icons for clarity
  - Culturally resonant symbols (avoid Western metaphors)
  - Test with farmers for comprehension before finalizing
- **Imagery:**
  - Real farmer photos (not stock), showing diversity of Indian agriculture
  - Minimal use - prioritize text and icons over decorative images
- **Tone:**
  - Respectful, knowledgeable, helpful (like a trusted extension officer)
  - No condescension or overly formal language

**Logo/Name Display:**
- Simple text logo "AKM - Agri Knowledge Mentor" with small leaf icon
- Prominent on home screen, minimal header on other pages
- No animated splash screens or loading brand experiences

### Target Device and Platforms: Web Responsive (Mobile-First)

**Primary Target: Mobile Web (90% of usage)**
- Android smartphones, Chrome browser (85% market share)
- Budget devices: Rs 5,000-10,000, 2-4 years old
- Screen sizes: 4.5" - 6.5" (480x800 to 1080x1920 resolution)
- Android 6.0+ operating system

**Secondary Support: Tablet and Desktop Web**
- Responsive layout adapts to larger screens
- Same functionality, optimized for occasional use by extension officers or family members

**No Native Apps:**
- Progressive Web App (PWA) provides "Add to Home Screen" for app-like experience
- Avoids Google Play Store submission, update delays, download friction
- Web-first enables rapid iteration based on user feedback

**Browser Compatibility:**
- Chrome (primary): Full feature support including Web Speech API
- Firefox, Edge, Safari: Core functionality, voice input may degrade gracefully to text
- Opera Mini: Basic functionality, no voice features

**Network Conditions:**
- Optimized for 2G/3G (4G not guaranteed in rural areas)
- Progressive enhancement: Core features work on slow connections, enhanced features load when bandwidth available
- Offline-first architecture: Service workers cache critical content

---

## User Interface Design Goals

### Overall UX Vision

AKM's user experience prioritizes **speed, simplicity, and accessibility** over feature richness or visual sophistication. The interface design philosophy is "efficiency over elegance" - farmers need answers in under 30 seconds, not beautiful animations or complex interactions.

**Core UX Principles:**

1. **Visual-First with Voice Enhancement** - Icon-based navigation serves as the primary interaction model, with voice input as an optional accelerator for experienced users or hands-free field use
2. **Zero Learning Curve** - Universal symbols and familiar mobile patterns (tap, swipe, back button) require no training or onboarding
3. **Progressive Disclosure** - Start simple (main categories), reveal complexity only when needed (subcategories, filters, advanced search)
4. **Respectful of Time** - Every interaction optimized to minimize taps/time to answer; no forced registration, splash screens, or marketing interruptions
5. **Trustworthy & Authoritative** - Clean, credible design language that signals reliability without looking governmental/bureaucratic (avoid intimidation)
6. **Offline-Aware** - Clear visual indicators of online/offline status, graceful degradation, proactive caching messages

**Emotional Goals:**
- Farmers should feel **confident** (this is the right answer, I can trust it)
- Farmers should feel **efficient** (I got my answer quickly, didn't waste time)
- Farmers should feel **capable** (I can use this without help, despite low digital literacy)

### Key Interaction Paradigms

**1. Icon-Based Category Navigation**
- Home screen displays 5-6 large, tappable category icons (Crops, Pests, Weather, Government Schemes, Market Prices)
- Icons must be culturally appropriate and universally understood by low-literacy users
- Text labels below icons in large, readable Hindi font (18-20pt minimum)
- Tapping category reveals subcategories or common questions as large buttons

**2. Voice Query Shortcut**
- Persistent microphone icon in top-right corner (always visible, always accessible)
- Single tap activates voice input with visual feedback (waveform animation, "Listening..." text)
- Voice query bypasses navigation hierarchy, directly searches FAQ database
- Text transcript displayed for confirmation/editing before search
- Graceful fallback to text input if voice recognition fails

**3. Search-First Alternative Path**
- Prominent search bar at top of home screen (alternative to icon navigation)
- Supports both text typing and voice input within search field
- Auto-suggest/auto-complete based on FAQ database questions
- Fuzzy matching for spelling errors or phonetic Hindi input

**4. Rapid Feedback Loop**
- Every answer displays 5-star rating immediately below content
- Optional "Did this help?" thumbs up/down for quick feedback
- Single tap records feedback, no modal dialogs or forced comments
- Visual confirmation ("Thank you!") then auto-dismisses

**5. Offline Mode Transparency**
- Persistent offline indicator badge (cloud icon with slash) when disconnected
- FAQ content loads normally from cache, image recognition shows "Requires internet connection" placeholder
- Background sync icon appears when reconnected, indicating content updates downloading

### Core Screens and Views

**1. Home Screen (Landing Page)**
- Large category icon grid (2-3 columns depending on screen width)
- Search bar at top
- Voice input shortcut (microphone icon, top-right)
- Optional: Featured/trending question of the day
- Minimal header with AKM logo/name, no hamburger menus or complex navigation

**2. Category View**
- Breadcrumb navigation (Home > Crops) for context
- List or grid of subcategories or common questions
- Each item as large, tappable button with icon + text
- "Can't find your question?" link to search at bottom

**3. Answer Display Page**
- Question at top as heading (confirms farmer found right answer)
- Source attribution badge (e.g., "Verified by: Indian Agricultural Research Institute")
- Answer content in clear, readable Hindi (16pt+ font, short paragraphs)
- "Listen" button to trigger text-to-speech
- Actionable next steps highlighted in colored box
- Last verified date for time-sensitive content
- 5-star rating + optional comment field at bottom
- "Related questions" links at bottom

**4. Image Upload/Diagnosis Screen**
- Simple "Take Photo" or "Upload Photo" large buttons
- Camera preview with guidance overlay ("Center leaf in frame")
- After upload: Loading indicator with encouraging message ("Analyzing your photo...")
- Results: Identified disease/pest name, confidence %, photo thumbnail
- Treatment recommendations with actionable steps
- "Not correct? Upload better photo" option

**5. Search Results Page**
- Query displayed at top ("You searched for: tomato blight")
- Ranked list of matching FAQ entries (question preview + snippet)
- Number of results shown
- Option to refine search or switch to voice

**6. Offline Mode Screen**
- Accessed when user tries online-only feature while offline
- Friendly message: "This feature needs internet connection"
- List of what IS available offline (FAQ browsing, cached answers)
- "Try again when connected" button

### Accessibility: WCAG AA

**AKM commits to WCAG 2.1 Level AA compliance** to ensure accessibility for farmers with varying abilities:

- **Color contrast:** Minimum 4.5:1 ratio for normal text, 3:1 for large text/icons
- **Touch targets:** Minimum 44x44 CSS pixels for all tappable elements (accommodates imprecise taps, older hands)
- **Text sizing:** Support browser zoom up to 200% without horizontal scrolling
- **Alternative text:** All icons have text labels, all images have alt text
- **Keyboard navigation:** Full functionality without mouse/touch (for future desktop use)
- **Voice interface:** Provides alternative input modality for low-literacy users
- **Error messages:** Clear, specific guidance on how to fix issues (not just "Error occurred")

**Beyond WCAG:**
- Field usability: High contrast for bright sunlight readability
- Simple language: Avoid jargon, use farmer-familiar terms
- No time limits: No auto-logout or time-pressured interactions

### Branding

**Design Philosophy: "Trustworthy Simplicity"**

AKM's visual identity should convey **credibility, accessibility, and farmer-centricity** without appearing governmental (which can intimidate) or corporate-commercial (which erodes trust).

**Visual Language:**
- **Color Palette:**
  - Primary: Deep Green (#2D5016) - agriculture, growth, nature
  - Secondary: Warm Orange (#FF8C42) - sun, energy, approachability
  - Neutral: Soft Cream (#F5F1E8) - earth, simplicity
  - Accent: Sky Blue (#87CEEB) - water, weather, clarity
- **Typography:**
  - Sans-serif font optimized for Hindi (Noto Sans Devanagari or similar)
  - High x-height for readability on small screens
  - Bold weights for headings, regular for body
- **Iconography:**
  - Simple, filled (not outlined) icons for clarity
  - Culturally resonant symbols (avoid Western metaphors)
  - Test with farmers for comprehension before finalizing
- **Imagery:**
  - Real farmer photos (not stock), showing diversity of Indian agriculture
  - Minimal use - prioritize text and icons over decorative images
- **Tone:**
  - Respectful, knowledgeable, helpful (like a trusted extension officer)
  - No condescension or overly formal language

**Logo/Name Display:**
- Simple text logo "AKM - Agri Knowledge Mentor" with small leaf icon
- Prominent on home screen, minimal header on other pages
- No animated splash screens or loading brand experiences

### Target Device and Platforms: Web Responsive (Mobile-First)

**Primary Target: Mobile Web (90% of usage)**
- Android smartphones, Chrome browser (85% market share)
- Budget devices: Rs 5,000-10,000, 2-4 years old
- Screen sizes: 4.5" - 6.5" (480x800 to 1080x1920 resolution)
- Android 6.0+ operating system

**Secondary Support: Tablet and Desktop Web**
- Responsive layout adapts to larger screens
- Same functionality, optimized for occasional use by extension officers or family members

**No Native Apps:**
- Progressive Web App (PWA) provides "Add to Home Screen" for app-like experience
- Avoids Google Play Store submission, update delays, download friction
- Web-first enables rapid iteration based on user feedback

**Browser Compatibility:**
- Chrome (primary): Full feature support including Web Speech API
- Firefox, Edge, Safari: Core functionality, voice input may degrade gracefully to text
- Opera Mini: Basic functionality, no voice features

**Network Conditions:**
- Optimized for 2G/3G (4G not guaranteed in rural areas)
- Progressive enhancement: Core features work on slow connections, enhanced features load when bandwidth available
- Offline-first architecture: Service workers cache critical content

---

## Technical Assumptions

### Repository Structure: Monorepo

AKM will use a **monorepo approach** with a single repository containing `/frontend`, `/backend`, `/shared`, and `/docs` directories.

**Rationale:**
- Simpler coordination for small team (1-2 developers initially)
- Easier code sharing between frontend and backend (shared types, utilities, constants)
- Unified deployment and version control
- Single CI/CD pipeline reduces complexity
- Atomic commits across full-stack changes

**Trade-off:** As team grows beyond 5 developers, may need to split into separate repos for independent deployment cadence. Acceptable for MVP phase.

### Service Architecture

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

### Testing Requirements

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

### Additional Technical Assumptions and Requests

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

## Epic List

Based on the MVP scope and phased implementation strategy, AKM development is organized into **3 core epics** that deliver sequential, end-to-end functionality:

### Epic 1: WhatsApp Pilot - Zero-Cost MVP Validation
**Goal:** Validate farmer demand for trusted agricultural information through manual WhatsApp-based pilot before committing to custom technology development. Launch 2-week pilot with 100+ farmers, collect usage data, and establish baseline metrics for Phase 1 design decisions.

**Value Delivered:** Proof of concept with real farmers, validated FAQ content coverage, usage pattern data, and pilot success metrics to justify Phase 1 investment.

**Timeline:** Weeks 1-4 (2 weeks prep, 2 weeks pilot execution)

---

### Epic 2: Web Platform MVP - Core Agricultural Knowledge System  
**Goal:** Build and launch mobile-first web platform with icon-based navigation, curated FAQ database (200-500 Q&As), optional voice interface, offline capability, and basic analytics. Enable farmers to find verified agricultural answers in <30 seconds without registration.

**Value Delivered:** Fully functional, scalable web platform that serves pilot village farmers and beyond. Establishes technical foundation (monorepo, CI/CD, hosting, database) for all future features.

**Timeline:** Weeks 5-12 (8 weeks development, testing, launch)

---

### Epic 3: Image Recognition - AI-Powered Crop Diagnosis
**Goal:** Integrate image recognition capability allowing farmers to upload crop photos for AI-powered disease/pest identification with treatment recommendations. Transform diagnostic accuracy from verbal descriptions to visual analysis.

**Value Delivered:** High-impact differentiator that sets AKM apart from text-only platforms. Provides tangible value for complex diagnostic queries that text FAQs cannot address effectively.

**Timeline:** Weeks 11-16 (developed in parallel with Epic 2 weeks 7-12, launched in Month 4)

---

## Epic 1: WhatsApp Pilot - Zero-Cost MVP Validation

**Epic Goal (Expanded):** Execute a 2-week WhatsApp-based pilot with 100+ farmers in one village to validate demand for trusted agricultural information before investing in custom technology. Collect comprehensive usage data to inform Phase 1 technical and UX decisions.

---

### Story 1.1: Village Partnership & Champion Recruitment

As a **Project Lead**,  
I want to secure commitment from an ideal pilot village with a village champion,  
so that we have a receptive farmer community and local facilitator for the 2-week WhatsApp pilot.

**Acceptance Criteria:**

1. Identify 1 village meeting criteria: 100-150 farming households, existing cooperative, 2G/3G connectivity, crop diversity, WhatsApp adoption >70%
2. Secure commitment from village sarpanch/cooperative leader for pilot participation
3. Recruit 1 village champion who commits to promoting group and facilitating onboarding
4. Document village profile and schedule pilot kickoff date

---

### Story 1.2: FAQ Content Compilation & Voice Recording

As a **Content Lead**,  
I want to compile and record 50 verified agricultural Q&As as voice messages in local dialect,  
so that farmers receive fast, trusted answers during the WhatsApp pilot.

**Acceptance Criteria:**

1. Compile 50 Q&As covering: Crop Care (20), Pest/Disease (15), Government Schemes (10), Weather/Seasonal (5)
2. Verify each answer with authoritative source and document attribution
3. Record 50 clear voice messages in Hindi/regional language (60-90 seconds each)
4. Create index mapping common question phrasings to voice message files

---

### Story 1.3: WhatsApp Group Setup & Farmer Onboarding

As a **Project Lead**,  
I want to create AKM WhatsApp group and onboard 100+ farmers,  
so that farmers can start asking agricultural questions during the pilot.

**Acceptance Criteria:**

1. Create WhatsApp group with Project Lead and village champion as admins
2. Design QR code poster in local language and post at 3-5 village locations
3. Village champion conducts village meetings explaining pilot
4. Onboard minimum 100 farmers to WhatsApp group
5. Send welcome message with pilot details and pin to top

---

### Story 1.4: Pilot Execution & Daily Response Management

As a **Project Lead**,  
I want to manually respond to farmer questions with pre-recorded voice messages for 2 weeks,  
so that farmers receive verified answers and we collect usage data.

**Acceptance Criteria:**

1. Monitor WhatsApp group 8 AM - 8 PM daily for 14 days
2. Respond to each question within 2 hours with relevant voice message
3. Track all questions: timestamp, category, response file, response time
4. Request feedback after each answer (thumbs up/down)
5. Maintain <2 hour average response time for 85%+ of questions

---

### Story 1.5: Pilot Data Analysis & Success Metrics Report

As a **Project Lead**,  
I want to analyze pilot usage data and compile success metrics report,  
so that we can make data-driven decision about proceeding to Phase 1.

**Acceptance Criteria:**

1. Calculate pilot metrics: total farmers, engagement rate, total questions, satisfaction rate
2. Categorize all questions by topic and identify top 20 most frequent
3. Conduct 10-15 exit interviews with farmers
4. Compile "Pilot Success Report" with metrics, analysis, and Go/No-Go recommendation

---

### Story 1.6: FAQ Database Expansion Planning

As a **Content Lead**,  
I want to identify FAQ gaps and plan expansion to 200-500 Q&As,  
so that Phase 1 web platform has comprehensive content coverage.

**Acceptance Criteria:**

1. Review pilot questions and identify topics not covered by initial 50 FAQs
2. Prioritize new FAQ topics by frequency and importance
3. Create expansion plan targeting 200-500 total Q&As across all categories
4. Document "FAQ Database Expansion Roadmap" for Phase 1 content development

---

## Epic 2: Web Platform MVP - Core Agricultural Knowledge System

**Epic Goal (Expanded):** Build and launch production-ready mobile-first web platform enabling farmers to find verified agricultural answers in <30 seconds through icon-based navigation, curated FAQ database, optional voice interface, and offline capability. Establish complete technical foundation (monorepo, CI/CD, hosting, database, analytics) for all future features.

---

### Story 2.1: Project Infrastructure & Repository Setup

As a **Developer**,
I want to establish monorepo structure with CI/CD pipeline and hosting,
so that the team can develop, test, and deploy code with confidence.

**Acceptance Criteria:**

1. Create Git repository with `/frontend`, `/backend`, `/shared`, `/docs` structure
2. Configure GitHub Actions for automated testing and deployment
3. Set up Netlify (frontend) and Railway/Render (backend) with auto-deploy from main branch
4. Configure environment variables for dev/prod environments
5. Deploy "Hello World" canary page to production to validate deployment pipeline
6. Document setup instructions in README.md

---

### Story 2.2: Database Schema & FAQ Data Model

As a **Developer**,
I want to design and implement PostgreSQL database schema for FAQ content,
so that we can store, query, and manage agricultural knowledge efficiently.

**Acceptance Criteria:**

1. Design database schema for FAQs: categories, questions, answers, tags, metadata, search optimization
2. Create migration scripts for schema setup
3. Configure PostgreSQL full-text search (pg_trgm extension) for Hindi text
4. Implement FAQ CRUD API endpoints (create, read, update, delete)
5. Seed database with 50 FAQs from Epic 1 pilot
6. Test full-text search with Hindi query samples

---

### Story 2.3: FAQ Content Migration & Expansion

As a **Content Lead**,
I want to migrate pilot FAQs and expand to 200+ verified Q&As,
so that web platform launches with comprehensive content coverage.

**Acceptance Criteria:**

1. Migrate 50 pilot FAQs into database with proper categorization and tagging
2. Research, write, and verify 150+ additional FAQs following expansion roadmap from Epic 1
3. Organize FAQs into 6 categories: Crops, Pests, Weather, Schemes, Market, Equipment
4. Document source attribution for every FAQ
5. Review and edit all content for clarity, actionability, and appropriate language level
6. Achieve 200+ total FAQs before Phase 1 launch

---

### Story 2.4: Home Screen & Icon Navigation

As a **Farmer**,
I want to see large category icons on home screen that I can tap to find answers,
so that I can quickly navigate to relevant agricultural topics without reading long text.

**Acceptance Criteria:**

1. Design and implement home screen with 6 large category icon buttons
2. Icons must be culturally appropriate and comprehensible to low-literacy users
3. Each icon has Hindi text label below (18-20pt font)
4. Implement responsive grid layout (2-3 columns depending on screen width)
5. Add search bar at top and voice microphone icon in top-right
6. Page loads in <2 seconds on 3G, works on Android 6+ devices
7. Validate with 3-5 low-literacy farmers for comprehension

---

### Story 2.5: Category & Question Browsing

As a **Farmer**,
I want to browse subcategories and common questions after tapping a category,
so that I can find the specific answer I need.

**Acceptance Criteria:**

1. Implement category view showing subcategories or popular questions as large tappable buttons
2. Display breadcrumb navigation (Home > Category) for context
3. Support 2-3 levels of navigation depth maximum
4. Show "Can't find your question? Try search" option at bottom
5. Implement browser back button support for navigation

---

### Story 2.6: Answer Display with Source Attribution

As a **Farmer**,
I want to read clear answer with source verification and actionable next steps,
so that I trust the information and know what to do next.

**Acceptance Criteria:**

1. Display question as page heading
2. Show source attribution badge (e.g., "Verified by: ICAR")
3. Render answer content in clear Hindi (16pt+ font, short paragraphs)
4. Highlight actionable next steps in colored box
5. Display last verified date for time-sensitive content
6. Add "Listen" button for text-to-speech playback
7. Show related questions links at bottom

---

### Story 2.7: Search Functionality

As a **Farmer**,
I want to search for answers by typing or speaking keywords,
so that I can quickly find specific information without navigating categories.

**Acceptance Criteria:**

1. Implement search bar with text input and voice input button
2. Support fuzzy matching for spelling errors and phonetic Hindi variations
3. Display ranked results with question preview and snippet
4. Show number of results found
5. Support search from any page (persistent search in header)
6. Return results in <1 second for typical queries

---

### Story 2.8: Voice Input & Text-to-Speech

As a **Farmer**,
I want to ask questions using voice and hear answers read aloud,
so that I can use AKM hands-free while working in the field.

**Acceptance Criteria:**

1. Integrate Web Speech API for voice input (Chrome/Edge support)
2. Display visual feedback during voice recognition (waveform, "Listening...")
3. Show text transcript for confirmation/editing before search
4. Provide graceful fallback to text input if voice fails
5. Implement text-to-speech for answer content using Web Speech Synthesis API
6. Add "Listen" button on all answer pages
7. Test voice accuracy with 5+ farmers with rural accents

---

### Story 2.9: Offline Capability with Service Workers

As a **Farmer**,
I want to browse cached FAQs when I don't have internet connection,
so that I can still access agricultural information in areas with poor connectivity.

**Acceptance Criteria:**

1. Implement service workers to cache FAQ database and static assets
2. Cache 60%+ of FAQs (prioritize most popular categories)
3. Display clear offline indicator when disconnected
4. Show "Requires internet" message for uncached content or image recognition
5. Implement background sync to update cache when reconnected
6. Offline cache size <10MB to respect device storage limits
7. Test offline functionality on real devices with network disabled

---

### Story 2.10: Feedback & Rating System

As a **Farmer**,
I want to quickly rate whether an answer was helpful,
so that AKM team knows what's working and can improve content.

**Acceptance Criteria:**

1. Display 5-star rating widget below every answer
2. Add optional "Did this help?" thumbs up/down for quicker feedback
3. Provide optional comment field for detailed feedback
4. Single tap records rating with visual confirmation ("Thank you!")
5. Store ratings in database linked to FAQ ID
6. No rating required - users can skip and close page

---

### Story 2.11: Analytics & Usage Tracking

As a **Product Manager**,
I want to track user behavior and platform performance metrics,
so that we can measure success and identify improvement opportunities.

**Acceptance Criteria:**

1. Implement privacy-friendly analytics (self-hosted Plausible or PostgreSQL logging)
2. Track: page views, unique visitors, popular FAQs, search queries, ratings
3. Track technical metrics: page load times, API response times, offline cache hit rate
4. Create simple analytics dashboard for team review
5. Ensure DPDP Act 2023 compliance (no PII collection without consent)
6. Document what data is collected in privacy policy

---

### Story 2.12: PWA Configuration & Mobile Optimization

As a **Farmer**,
I want to add AKM to my home screen like an app,
so that I can access it quickly without opening browser every time.

**Acceptance Criteria:**

1. Create PWA manifest file with app name, icons, theme colors
2. Implement "Add to Home Screen" prompt for eligible devices
3. Configure app icon (multiple sizes for different devices)
4. Set display mode to "standalone" for app-like experience
5. Optimize for mobile performance: lazy loading, image compression, code splitting
6. Test PWA installation on Android devices (Chrome, Firefox)

---

### Story 2.13: Admin Interface for Content Management

As a **Content Manager**,
I want simple admin interface to add/edit/delete FAQs,
so that I can keep content current without developer assistance.

**Acceptance Criteria:**

1. Create basic admin login with password authentication
2. Build admin UI for FAQ CRUD operations: list, create, edit, delete
3. Include fields: category, question, answer, source, tags, status (draft/published)
4. Support markdown or rich text editing for answer content
5. Show last updated timestamp and editor for each FAQ
6. Deploy admin interface at `/admin` route with authentication

---

### Story 2.14: Performance Optimization & Budget Device Testing

As a **Developer**,
I want to optimize platform performance for budget smartphones,
so that farmers with older devices have smooth experience.

**Acceptance Criteria:**

1. Optimize JavaScript bundle size to <100KB gzipped
2. Optimize CSS to <50KB
3. Implement image lazy loading and WebP format with fallbacks
4. Test on 3-4 real budget Android devices (different brands, OS versions 6-9)
5. Validate page load <3 seconds on 3G, time to interactive <5 seconds
6. Run Lighthouse audits achieving Performance score >80
7. Fix critical performance bottlenecks before launch

---

### Story 2.15: Production Launch & Monitoring Setup

As a **Product Manager**,
I want to deploy platform to production with monitoring and error tracking,
so that we can serve pilot village farmers and detect issues quickly.

**Acceptance Criteria:**

1. Deploy to production domains (frontend + backend)
2. Configure custom domain with SSL certificate
3. Set up error tracking (Sentry or alternative)
4. Configure uptime monitoring (UptimeRobot)
5. Create incident response plan and on-call schedule
6. Conduct smoke tests of all critical user journeys in production
7. Promote platform to pilot village farmers (WhatsApp message, poster update)

---

## Epic 3: Image Recognition - AI-Powered Crop Diagnosis

**Epic Goal (Expanded):** Integrate AI-powered image recognition enabling farmers to upload crop photos for disease/pest identification with treatment recommendations. Transform diagnostic accuracy from verbal descriptions (often inaccurate) to visual analysis (precise). Differentiate AKM from text-only agricultural platforms.

---

### Story 3.1: Image Upload Interface & Camera Integration

As a **Farmer**,
I want to easily take or upload photos of my crops from my phone,
so that I can get AI-powered diagnosis of diseases or pests.

**Acceptance Criteria:**

1. Create image upload screen with "Take Photo" and "Upload Photo" buttons
2. Integrate device camera API with preview and capture functionality
3. Add guidance overlay for optimal photo quality ("Center leaf in frame", "Use good lighting")
4. Support image file selection from gallery
5. Validate image format (JPEG, PNG) and size (<5MB)
6. Show upload progress indicator
7. Test on multiple Android devices and browsers

---

### Story 3.2: Kindwise API Integration & Disease Identification

As a **Developer**,
I want to integrate Kindwise Plant ID API for crop disease/pest identification,
so that farmers receive accurate AI-powered diagnosis from their photos.

**Acceptance Criteria:**

1. Set up Kindwise API account and configure authentication
2. Implement backend endpoint to receive image, call Kindwise API, return results
3. Parse API response to extract: disease/pest name, confidence score, description
4. Handle API errors gracefully (rate limits, invalid images, service unavailable)
5. Implement fallback message for unsupported crops or low-quality images
6. Track API usage to stay within free tier limits initially
7. Test with diverse crop images (different diseases, pests, lighting conditions)

---

### Story 3.3: Diagnosis Results Display & Treatment Recommendations

As a **Farmer**,
I want to see identified disease/pest with confidence score and treatment recommendations,
so that I know what's wrong and what action to take.

**Acceptance Criteria:**

1. Display identified disease/pest name in Hindi (translated from API English name)
2. Show confidence percentage with visual indicator (color-coded: >80% green, 70-80% yellow, <70% red)
3. Display uploaded photo thumbnail for reference
4. Show detailed description of disease/pest and symptoms
5. Provide specific treatment recommendations with actionable steps
6. Include organic and chemical treatment options where applicable
7. Add "Not correct? Upload better photo" option for low confidence results

---

### Story 3.4: Treatment Recommendation Database

As a **Content Lead**,
I want to create database of treatment recommendations for common crop diseases/pests,
so that farmers receive verified, actionable advice beyond API identification.

**Acceptance Criteria:**

1. Research and compile treatment recommendations for top 30-50 crop diseases/pests in region
2. Document organic and chemical treatment options with specific product names/application rates
3. Include prevention tips and early detection signs
4. Verify all recommendations with agricultural experts or university sources
5. Store treatments in database linked to disease/pest identifiers
6. Support multiple treatment options per disease (farmer choice based on availability/preference)

---

### Story 3.5: Confidence Threshold & Human Escalation

As a **Product Manager**,
I want to implement confidence threshold logic with human expert escalation,
so that farmers don't receive incorrect diagnosis that could harm crops.

**Acceptance Criteria:**

1. Define confidence threshold: >70% show results, <70% request better photo or suggest expert consultation
2. Display clear disclaimers about AI limitations ("AI suggestion - verify with expert for critical decisions")
3. Implement "Consult Expert" button linking to agricultural extension officer contact (Phase 2 feature placeholder)
4. Track low-confidence cases to identify systematic API failures or missing training data
5. Log all diagnoses for quality review and continuous improvement
6. Add option for farmers to confirm/correct diagnosis to improve future accuracy

---

### Story 3.6: Image Recognition Analytics & Quality Monitoring

As a **Product Manager**,
I want to track image recognition usage and accuracy metrics,
so that we can monitor quality and identify improvement opportunities.

**Acceptance Criteria:**

1. Track metrics: total diagnoses, success rate, confidence score distribution, farmer feedback on accuracy
2. Monitor API usage and costs to optimize free tier or plan for paid tier
3. Identify most common diseases/pests diagnosed (informs treatment database priorities)
4. Track "Not correct" feedback to find systematic misidentifications
5. Create image recognition quality dashboard for team review
6. Generate monthly report on feature adoption and accuracy

---

## Checklist Results Report

### Executive Summary

**Overall PRD Completeness:** 95%
**MVP Scope Appropriateness:** Just Right
**Readiness for Architecture Phase:** Ready
**Critical Concerns:** None - Minor clarifications needed on deployment strategy

The AKM PRD is comprehensive, well-structured, and ready for architectural design. The phased approach (WhatsApp Pilot → Web MVP → Image Recognition) properly de-risks investment. Epic breakdown is logical with appropriately sized stories. Technical constraints are clear and realistic.

---

### Category Analysis

| Category | Status | Critical Issues |
|----------|--------|-----------------|
| 1. Problem Definition & Context | PASS | None - Problem well-articulated with farmer research backing |
| 2. MVP Scope Definition | PASS | None - Clear boundaries, deferral rationale documented |
| 3. User Experience Requirements | PASS | None - WCAG AA commitment, low-literacy focus well-defined |
| 4. Functional Requirements | PASS | None - 20 FR + 20 NFR cover all MVP needs |
| 5. Non-Functional Requirements | PASS | None - Performance targets realistic for budget devices |
| 6. Epic & Story Structure | PASS | None - 3 epics with 27 stories, appropriate granularity |
| 7. Technical Guidance | PASS | Minor - Node.js vs Python choice deferred to architect |
| 8. Cross-Functional Requirements | PASS | None - Data, integration, operations well-covered |
| 9. Clarity & Communication | PASS | None - Clear, consistent language throughout |

---

### Top Issues by Priority

**BLOCKERS:** None

**HIGH Priority:**
- None

**MEDIUM Priority:**
- Final technology choice (Node.js vs Python) should be made by architect before Epic 2 Story 2.1
- Icon design needs validation with low-literacy farmers (noted in Story 2.4 AC but critical for success)

**LOW Priority:**
- Admin interface (Story 2.13) could potentially be deferred to post-MVP if content updates are infrequent
- Consider adding specific metric targets for "success" beyond the qualitative goals

---

### MVP Scope Assessment

**Appropriately Included:**
- WhatsApp pilot as Epic 1 - Zero-cost validation before building
- Icon navigation as primary UX - Addresses literacy barrier directly
- Offline capability - Critical for rural connectivity constraints
- Image recognition as separate Epic 3 - High value, appropriately deferred to launch after core platform

**No Features Need Cutting:** Current scope is truly minimal viable product. All features directly address core problem or enable MVP delivery.

**No Missing Essential Features:** All must-haves for Phase 0-1 delivery are present.

**Complexity Concerns:**
- Service worker offline implementation (Story 2.9) - Moderate complexity but manageable
- Hindi full-text search optimization (Story 2.2) - May require specific PostgreSQL extension configuration

**Timeline Realism:** 
- 14-18 weeks total timeline is achievable for 1-2 developer team
- Epic 2 (8 weeks) is dense but realistic with focused execution
- Risk: FAQ content expansion (Story 2.3) depends on Content Lead availability in parallel to development

---

### Technical Readiness

**Clarity of Technical Constraints:**
- Excellent - Free/open-source requirement clear
- Budget constraints documented (Rs 500-2,000/month Phase 1)
- Performance targets specific (<3s load, <5s interactive)
- Device compatibility explicit (Android 6+, 2GB RAM)

**Identified Technical Risks:**
- Web Speech API accuracy with rural accents (mitigation: fallback to text, real farmer testing)
- Free tier hosting limits (mitigation: documented upgrade path, monitoring)
- Kindwise API rate limits (mitigation: free tier monitoring, fallback plan)

**Areas Needing Architect Investigation:**
- Database schema design for FAQ full-text search optimization
- Service worker caching strategy and invalidation policy
- Image storage strategy and CDN configuration
- Final hosting provider selection (Railway vs Render pros/cons)

---

### Recommendations

1. **Before Epic 2 Story 2.1:** Architect should choose Node.js/Express or Python/FastAPI based on team expertise
2. **During Epic 2:** Conduct icon comprehension testing with 5-10 low-literacy farmers before finalizing designs (Story 2.4)
3. **Phase 1 Launch:** Plan for 2-week monitoring period after Story 2.15 before declaring "complete"
4. **Documentation:** Architect should create technical architecture document referencing this PRD

---

### Final Decision

**READY FOR ARCHITECT** 

The PRD and epics are comprehensive, properly structured, and ready for architectural design. The architect has sufficient detail to:
- Design database schema
- Plan API architecture
- Define deployment strategy
- Create technical architecture document
- Begin Epic 1 (WhatsApp Pilot) execution immediately while planning Epic 2 technical details

No refinement required before proceeding to architecture phase.

---

## Next Steps

### UX Expert Prompt

Hello UX Expert!

The Agri Knowledge Mentor (AKM) Product Requirements Document is complete. Please review the **User Interface Design Goals** section and create detailed UX/UI specifications including:

- Wireframes for 6 core screens (Home, Category, Answer Display, Image Upload, Search Results, Offline Mode)
- Icon design proposals for low-literacy farmer testing
- Detailed interaction specifications for voice interface
- Accessibility compliance checklist for WCAG AA
- Mobile-first responsive design specifications

Focus on the unique constraint: 45-50% of users have limited literacy. Visual design must prioritize comprehension over aesthetics.

Reference: `docs/prd.md` - User Interface Design Goals section

---

### Architect Prompt

Hello Architect!

The Agri Knowledge Mentor (AKM) Product Requirements Document is complete and validated (95% completeness, READY FOR ARCHITECT status). Please create comprehensive technical architecture documentation based on this PRD.

**Your primary tasks:**

1. **Choose core technology stack:** Make final decision on Node.js/Express vs Python/FastAPI based on team expertise and project constraints
2. **Design database schema:** FAQ entities, categories, tagging, full-text search optimization for Hindi text
3. **Define API architecture:** RESTful endpoints, authentication strategy (none for MVP, JWT for Phase 2), rate limiting
4. **Plan deployment strategy:** Finalize hosting provider selection (Netlify + Railway vs alternatives), CI/CD pipeline details
5. **Service worker caching strategy:** Which FAQs to cache, invalidation policy, storage limits
6. **Image storage architecture:** Where uploaded images are stored, CDN configuration

**Critical constraints from PRD:**
- Budget: Rs 500-2,000/month for Phase 1 (free tier hosting required)
- Performance: <3s page load on 3G, <5s time to interactive on budget devices (2GB RAM)
- Offline: 60%+ of FAQs must be accessible without connectivity
- Bundle size: JavaScript <100KB gzipped, CSS <50KB

**Please review:**
- Requirements (FR1-FR20, NFR1-NFR20)
- Technical Assumptions section
- Epic 2 stories (15 stories detailing web platform implementation)

**Deliverable:** Technical Architecture Document covering system architecture, database design, API specs, deployment plan, and development guidelines.

Reference: `docs/prd.md` - Complete PRD  
Next Phase: Architecture Design → Epic 1 Execution (WhatsApp Pilot can begin immediately, no code required)

---

**Document Version:** 1.0  
**Last Updated:** October 16, 2025  
**Document Owner:** Product Manager John  
**Status:** Complete - Ready for UX & Architecture Phase

