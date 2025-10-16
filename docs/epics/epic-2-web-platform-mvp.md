# Epic 2: Web Platform MVP - Core Agricultural Knowledge System

## Epic Overview

**Epic ID:** EPIC-2
**Epic Name:** Web Platform MVP - Core Agricultural Knowledge System
**Epic Owner:** Product Manager John
**Status:** Ready for Planning (Pending Epic 1 Completion)
**Priority:** Critical (Phase 1)
**Timeline:** Weeks 5-12 (8 weeks development, testing, launch)

---

## Epic Goal

Build and launch production-ready mobile-first web platform enabling farmers to find verified agricultural answers in <30 seconds through icon-based navigation, curated FAQ database (200-500 Q&As), optional voice interface, and offline capability. Establish complete technical foundation (monorepo, CI/CD, hosting, database, analytics) for all future features.

**Success Criteria:**
- Platform loads in <3 seconds on 3G connection
- 80%+ of low-literacy farmers can navigate independently without assistance
- FAQ database contains 200+ verified Q&As covering Epic 1 identified needs
- 60%+ of FAQs accessible offline via service worker caching
- 500+ unique farmers use platform in first month post-launch
- 75%+ satisfaction rate (4+ star rating average)
- Infrastructure costs stay within ₹500-2,000/month budget

---

## Value Delivered

### Business Value
- **Scalable platform:** Serves unlimited farmers vs WhatsApp pilot's 100-user limitation
- **Data collection:** Analytics inform product decisions and demonstrate impact for funding
- **Market differentiation:** Icon navigation + voice + offline = unique value proposition vs competitors
- **Cost efficiency:** Free/open-source stack ensures sustainability on ₹500-2,000/month budget
- **Foundation for growth:** Monorepo + CI/CD enables rapid feature iteration (Epic 3, Phase 2+)

### User Value
- **Speed:** Answers in <30 seconds vs days/weeks from traditional extension services
- **Accessibility:** Icon navigation + voice interface serve 45-50% low-literacy farmers
- **Reliability:** Offline access works even in poor connectivity areas (60%+ rural coverage)
- **Trust:** Source attribution + expert verification build farmer confidence
- **Convenience:** PWA "Add to Home Screen" = app-like experience without Play Store download

### Technical/Strategic Value
- **Proven architecture:** Monolithic MVP validates scale before microservices complexity
- **Content infrastructure:** Admin interface enables non-technical FAQ updates (no developer dependency)
- **Performance baseline:** Lighthouse audits and real-device testing establish quality standards
- **Analytics foundation:** Self-hosted tracking demonstrates impact while respecting privacy (DPDP Act 2023)

---

## Existing System Context

**Current State:**
- Epic 1 WhatsApp Pilot completed (assumed)
- 50 verified FAQ voice messages with transcripts
- Usage data: query patterns, topic distribution, top 20 frequent questions
- 100+ farmers familiar with AKM brand and value proposition
- No custom technical infrastructure yet (greenfield development)

**Integration Points:**
- **Epic 1 Outputs:**
  - 50 FAQs → seed Epic 2 database (Story 2.2, Story 2.3)
  - FAQ expansion roadmap → guide content creation to 200-500 Q&As
  - Top 20 questions → prioritize homepage/navigation
  - Voice message effectiveness data → validate text-to-speech feature
  - Farmer feedback → inform UX design decisions

- **Future Epic 3 Integration:**
  - API architecture must accommodate image upload endpoints
  - Database schema must support treatment recommendations
  - Frontend must reserve space for "Photo Diagnosis" category icon

**Technology Stack (To Be Built):**

**Frontend:**
- JavaScript (ES6+) or TypeScript
- Vanilla JS, Preact, or Alpine.js (lightweight for budget devices)
- Vite or Rollup build tool
- Custom CSS with CSS Variables
- Service Workers + IndexedDB (offline caching)
- Web Speech API (voice input/output)
- PWA Manifest

**Backend:**
- Node.js/Express OR Python/FastAPI (architect decision)
- PostgreSQL 14+ with pg_trgm extension (Hindi full-text search)
- Redis 6+ (optional Phase 1, required Phase 2)
- Cloudflare R2 or MinIO (image storage for Epic 3)

**Hosting:**
- Frontend: Netlify (free tier: 100GB bandwidth)
- Backend: Railway or Render (free tier)
- Database: Supabase or Railway PostgreSQL (free tier)
- CDN: Cloudflare (free tier)
- SSL: Let's Encrypt (automatic via hosting)

**CI/CD:**
- GitHub Actions (free tier)
- Automated testing + deployment on merge to main

---

## Epic Description

### What's Being Built

A comprehensive mobile-first web platform that transforms Epic 1's manual WhatsApp pilot into a scalable, self-service agricultural knowledge system. The platform prioritizes **speed, simplicity, and accessibility** over feature richness.

**Key Components:**

**1. Technical Infrastructure (Stories 2.1-2.3)**
- Monorepo with `/frontend`, `/backend`, `/shared`, `/docs` structure
- CI/CD pipeline for automated testing and deployment
- PostgreSQL database with FAQ schema and Hindi full-text search
- Hosting on free-tier services (Netlify + Railway/Render)
- 200+ verified FAQs migrated from Epic 1 and expanded

**2. User-Facing Features (Stories 2.4-2.10)**
- **Icon-based navigation:** 6 large category icons for low-literacy users
- **Category browsing:** Drill-down from categories to subcategories to answers
- **Answer display:** Source attribution, "Listen" button, actionable next steps, ratings
- **Search:** Text + voice input, fuzzy matching, Hindi language support
- **Voice interface:** Web Speech API for hands-free queries and answer playback
- **Offline mode:** Service workers cache 60%+ of FAQs for connectivity-poor areas
- **Feedback system:** 5-star ratings + thumbs up/down for continuous improvement

**3. Platform Features (Stories 2.11-2.15)**
- **Analytics:** Privacy-friendly tracking (Plausible or PostgreSQL logging)
- **PWA:** "Add to Home Screen" for app-like experience
- **Admin interface:** Simple UI for FAQ CRUD operations (no developer dependency)
- **Performance optimization:** <100KB JS bundle, <50KB CSS, budget device testing
- **Production launch:** Monitoring, error tracking, incident response

### How It Integrates

**Inputs:**
- Epic 1 FAQ content (50 verified Q&As with voice transcripts)
- Epic 1 usage data (query patterns, topic distribution, farmer feedback)
- Epic 1 expansion roadmap (200-500 target FAQ count by category)
- Architect technical decisions (Node.js vs Python, final hosting provider, etc.)

**Outputs:**
- Production web platform URL (e.g., akm.agriknowledge.in)
- FAQ database with 200+ Q&As (expandable to 500+)
- Analytics dashboard showing usage, satisfaction, performance metrics
- Admin interface for non-technical content updates
- Technical foundation for Epic 3 image recognition

**Dependencies:**
- Epic 1 completion (FAQ content, usage insights, expansion roadmap)
- Architect selection of Node.js/Express vs Python/FastAPI
- Domain registration (₹800/year for .in or .com)
- Free-tier hosting account setup (Netlify, Railway/Render, Supabase)

---

## Stories

### Story 2.1: Project Infrastructure & Repository Setup

**As a** Developer,
**I want to** establish monorepo structure with CI/CD pipeline and hosting,
**so that** the team can develop, test, and deploy code with confidence.

**Acceptance Criteria:**

1. Create Git repository with monorepo structure:
   - `/frontend` - Web application code
   - `/backend` - API server code
   - `/shared` - Shared types, utilities, constants
   - `/docs` - Technical documentation
   - Root: `README.md`, `.gitignore`, `package.json` or `requirements.txt`
2. Configure GitHub Actions CI/CD pipeline:
   - Run tests on push to any branch
   - Auto-deploy frontend to Netlify on merge to `main`
   - Auto-deploy backend to Railway/Render on merge to `main` (after tests pass)
   - Separate staging and production environments
3. Set up hosting:
   - Netlify account + project for frontend (free tier)
   - Railway or Render account + project for backend (free tier)
   - Connect GitHub repo for auto-deploy
4. Configure environment variables:
   - Development: Local `.env` file (not committed)
   - Production: Hosting platform environment variable management
   - Variables: DATABASE_URL, API_BASE_URL, JWT_SECRET (Phase 2), etc.
5. Deploy "Hello World" canary page to production:
   - Frontend: Simple HTML page "AKM Platform Coming Soon"
   - Backend: `/health` endpoint returning `{ status: "ok" }`
   - Verify auto-deploy works on Git push
6. Document setup instructions in `README.md`:
   - Local development setup
   - Environment variable configuration
   - Deployment process
   - Troubleshooting common issues

**Story Points:** 8
**Priority:** Critical (Blocker for all technical stories)

---

### Story 2.2: Database Schema & FAQ Data Model

**As a** Developer,
**I want to** design and implement PostgreSQL database schema for FAQ content,
**so that** we can store, query, and manage agricultural knowledge efficiently.

**Acceptance Criteria:**

1. Design database schema with tables:
   - **categories:** id, name_en, name_hi, icon, sort_order, created_at
   - **faqs:** id, category_id, question_hi, answer_hi, source, source_url, tags[], last_verified_date, status (draft/published), created_at, updated_at
   - **ratings:** id, faq_id, rating (1-5), comment, helpful (boolean), created_at, user_fingerprint (anonymized)
   - **usage_logs:** id, event_type, faq_id, search_query, timestamp, user_fingerprint
2. Create database migration scripts:
   - Initial schema creation
   - Seed data: 6 categories (Crops, Pests, Weather, Schemes, Market, Equipment)
   - Version control migrations (e.g., using Alembic for Python or Knex for Node.js)
3. Configure PostgreSQL full-text search for Hindi:
   - Install `pg_trgm` extension (trigram matching for fuzzy search)
   - Create GIN index on `faqs.question_hi` and `faqs.answer_hi`
   - Test search with phonetic Hindi variations and spelling errors
4. Implement FAQ CRUD API endpoints:
   - `GET /api/v1/faqs` - List all FAQs (with pagination, category filter)
   - `GET /api/v1/faqs/:id` - Get single FAQ
   - `POST /api/v1/faqs` - Create FAQ (admin only, Phase 2 auth)
   - `PUT /api/v1/faqs/:id` - Update FAQ (admin only)
   - `DELETE /api/v1/faqs/:id` - Delete FAQ (admin only)
   - `GET /api/v1/faqs/search?q=query` - Full-text search
5. Seed database with 50 FAQs from Epic 1:
   - Migrate voice message transcripts to FAQ text
   - Categorize into appropriate categories
   - Add source attribution from Epic 1 documentation
   - Set all to "published" status
6. Test full-text search with Hindi query samples:
   - Exact matches
   - Partial matches
   - Phonetic variations (e.g., "टमाटर" vs "टमाटा")
   - Spelling errors
   - Verify <1 second response time for typical queries

**Story Points:** 13
**Priority:** Critical (Blocker for Stories 2.4-2.7, 2.13)

---

### Story 2.3: FAQ Content Migration & Expansion

**As a** Content Lead,
**I want to** migrate pilot FAQs and expand to 200+ verified Q&As,
**so that** web platform launches with comprehensive content coverage.

**Acceptance Criteria:**

1. Migrate 50 pilot FAQs from Epic 1 into database:
   - Proper categorization into 6 categories
   - Add tags for improved searchability (e.g., "wheat", "pest", "monsoon")
   - Document source attribution (ICAR, State Agriculture Dept, etc.)
   - Mark as "published" status
2. Research and write 150+ additional FAQs following Epic 1 expansion roadmap:
   - **Crop Care:** 60 total (40 new) - wheat, rice, sugarcane, vegetables, horticulture
   - **Pest/Disease:** 45 total (30 new) - common pests, diseases, organic/chemical treatments
   - **Government Schemes:** 30 total (20 new) - PM-KISAN, crop insurance, subsidies, loans
   - **Weather/Seasonal:** 25 total (20 new) - monsoon, sowing/harvesting timing, climate adaptation
   - **Market/Selling:** 25 total (25 new) - price trends, selling channels, post-harvest storage
   - **Equipment/Machinery:** 15 total (15 new) - tractor maintenance, irrigation, mechanization
3. Verify each new FAQ with authoritative sources:
   - Agricultural universities (ICAR, state agricultural universities)
   - Government documentation (agriculture.gov.in, state portals)
   - Agricultural extension officers or experts
   - Document source URL or reference in FAQ record
4. Content quality standards:
   - **Clarity:** Simple Hindi, avoid jargon, 6th-grade reading level
   - **Actionability:** Every answer includes specific next steps
   - **Brevity:** 100-300 words per answer (readable in 30-60 seconds)
   - **Structure:** Problem → Solution → Steps → Caution (if applicable)
5. Review and edit all 200+ FAQs:
   - Peer review by agricultural expert
   - Language review for appropriate Hindi dialect
   - Consistency check (format, tone, source citation)
6. Tag all FAQs with relevant keywords:
   - Crop names (wheat, rice, tomato, etc.)
   - Season/month (monsoon, October, kharif, rabi)
   - Problem type (pest, disease, scheme, price)
   - Enable better search and "related questions" recommendations
7. Achieve 200+ total FAQs before Story 2.15 launch (stretch goal: 250-300)

**Story Points:** 21 (highest effort - content creation is labor-intensive)
**Priority:** High (Blocker for Story 2.15 launch, can parallelize with tech stories)

---

### Story 2.4: Home Screen & Icon Navigation

**As a** Farmer,
**I want to** see large category icons on home screen that I can tap to find answers,
**so that** I can quickly navigate to relevant agricultural topics without reading long text.

**Acceptance Criteria:**

1. Design and implement home screen with 6 large category icon buttons:
   - **Crops** (icon: wheat/plant)
   - **Pests & Diseases** (icon: bug/leaf with spots)
   - **Weather & Seasons** (icon: cloud/sun)
   - **Government Schemes** (icon: document/government building)
   - **Market & Selling** (icon: rupee sign/market stall)
   - **Equipment** (icon: tractor/tools)
2. Icon design requirements:
   - **Culturally appropriate:** Resonant with rural Indian farmers (avoid Western metaphors)
   - **Comprehensible:** Test with 3-5 low-literacy farmers for recognition
   - **Simple:** Filled (not outlined) for clarity on small screens
   - **Consistent:** Same visual style across all icons
   - **Size:** Minimum 80x80 CSS pixels (tappable area 120x120 per WCAG)
3. Hindi text labels below each icon:
   - Font size: 18-20pt (WCAG AA large text)
   - Font: Noto Sans Devanagari or similar (high readability)
   - Color contrast: Minimum 4.5:1 ratio against background
4. Responsive grid layout:
   - Mobile (≤480px): 2 columns
   - Tablet (481-768px): 3 columns
   - Desktop (>768px): 3 columns (centered, max-width 1200px)
5. Additional homepage elements:
   - Search bar at top (Story 2.7)
   - Voice microphone icon in top-right corner (Story 2.8)
   - Minimal header: "AKM" logo/name (no hamburger menus)
   - Optional: "Trending Question" or "Question of the Day" card
6. Performance requirements:
   - Page loads in <2 seconds on 3G connection
   - Works on Android 6+ devices (Chrome 60+)
   - <50KB initial page weight (HTML + CSS + critical JS)
7. Icon comprehension validation:
   - Test with 3-5 low-literacy farmers
   - 80%+ correct category identification
   - If <80%, redesign icons and re-test

**Story Points:** 8
**Priority:** Critical (Core UX for low-literacy users)

---

### Story 2.5: Category & Question Browsing

**As a** Farmer,
**I want to** browse subcategories and common questions after tapping a category,
**so that** I can find the specific answer I need.

**Acceptance Criteria:**

1. Implement category view (e.g., `/category/crops`):
   - Show subcategories OR popular questions as large tappable buttons
   - Example: Crops → [Wheat, Rice, Vegetables, Fruits, Sugarcane]
   - Example: Pests & Diseases → [Common Pests, Diseases, Organic Solutions, Chemical Treatments]
2. Display breadcrumb navigation for context:
   - Format: "Home > Crops" or "Home > Crops > Wheat"
   - Tappable breadcrumbs for easy back-navigation
   - Visible on all category/subcategory/answer pages
3. Support 2-3 levels of navigation depth maximum:
   - Level 1: Main category (e.g., Crops)
   - Level 2: Subcategory (e.g., Wheat)
   - Level 3: Question list OR direct to answer
   - Avoid deeper nesting (cognitive overload for low-literacy users)
4. Question list view:
   - Display questions as large, tappable cards/buttons
   - Show question text only (no answer preview - reduce clutter)
   - Sort by: Popularity (most viewed) OR Manual ordering (admin defined)
   - Pagination if >20 questions (unlikely per subcategory)
5. "Can't find your question?" link at bottom:
   - Links to search page (Story 2.7)
   - Text: "अपना सवाल नहीं मिला? खोजें" (Can't find your question? Search)
6. Browser back button support:
   - Clicking back navigates to previous category level
   - Preserves scroll position when possible
   - Works with browser history (no breaking back button)
7. Mobile-first design:
   - Large tap targets (44x44 CSS pixels per WCAG)
   - Clear visual hierarchy (categories > subcategories > questions)
   - Fast rendering (<1 second after tap on 3G)

**Story Points:** 5
**Priority:** High (Core navigation UX)

---

### Story 2.6: Answer Display with Source Attribution

**As a** Farmer,
**I want to** read clear answer with source verification and actionable next steps,
**so that** I trust the information and know what to do next.

**Acceptance Criteria:**

1. Display question as page heading (H1):
   - Example: "गेहूं में पीला रतुआ रोग कैसे रोकें?" (How to prevent yellow rust in wheat?)
   - Font size: 24-28pt, bold
   - Color: Primary green (#2D5016)
2. Show source attribution badge prominently:
   - Example: "✓ Verified by: Indian Agricultural Research Institute (ICAR)"
   - Icon: Checkmark or shield icon for trust
   - Link to source URL if available (opens in new tab)
   - Font size: 14-16pt, visible but not dominant
3. Render answer content in clear Hindi:
   - Font size: 16-18pt (readable without zooming)
   - Line height: 1.6 (comfortable reading)
   - Short paragraphs (3-5 sentences max)
   - Avoid jargon or explain technical terms
   - Structure: Problem description → Solution → Steps → Caution/Tips
4. Highlight actionable next steps in colored box:
   - Visual treatment: Light orange background (#FFE5CC), icon (⚡ or ✓)
   - Example: "Next Steps: 1) Spray fungicide within 24 hours, 2) Remove infected leaves, 3) Monitor for 7 days"
   - Clear, numbered list format
5. Display "last verified date" for time-sensitive content:
   - Example: "Last verified: October 2025"
   - Show only if answer is time-sensitive (government schemes, seasonal advice)
   - Warning if >12 months old: "This information may be outdated. Verify with local extension officer."
6. Add "Listen" button for text-to-speech playback (Story 2.8):
   - Icon: Speaker icon 🔊
   - Position: Below question heading or floating button
   - Tappable, WCAG compliant (44x44 pixels)
7. Show 5-star rating + optional comment field at bottom (Story 2.10):
   - After answer content and related questions
   - Non-intrusive (doesn't block content)
8. Show "Related questions" links at bottom:
   - 3-5 related FAQs based on tags or category
   - Example: "You might also like: How to identify wheat rust? | Best wheat varieties for your region"
   - Links to other answer pages
9. Mobile-first responsive design:
   - Single column layout on mobile
   - Text reflows on narrow screens without horizontal scroll
   - Images (if any) scale responsively, lazy-loaded
10. Performance:
    - Page loads in <2 seconds on 3G
    - Time to interactive <3 seconds

**Story Points:** 8
**Priority:** High (Core content consumption experience)

---

### Story 2.7: Search Functionality

**As a** Farmer,
**I want to** search for answers by typing or speaking keywords,
**so that** I can quickly find specific information without navigating categories.

**Acceptance Criteria:**

1. Implement search bar on every page:
   - Position: Top of page (persistent header)
   - Placeholder text: "अपना सवाल पूछें..." (Ask your question...)
   - Text input field + Search button (magnifying glass icon)
   - Voice input button integrated (Story 2.8)
2. Support fuzzy matching for spelling errors and phonetic Hindi variations:
   - Use PostgreSQL pg_trgm extension (configured in Story 2.2)
   - Examples: "टमाटर" matches "टमाटा", "tomato" matches "टोमैटो"
   - Phonetic variations: "गेहूं" matches "गेहुं"
3. Display ranked search results (e.g., `/search?q=टमाटर में कीड़े`):
   - Show top 20 results (pagination if more)
   - Each result displays:
     - Question (bolded)
     - Answer snippet (first 100 characters)
     - Category badge (e.g., "Pests & Diseases")
     - Relevance score (optional, hidden from user but used for ranking)
   - Rank by: Relevance (PostgreSQL full-text search rank) + Popularity (view count)
4. Show number of results found:
   - Example: "15 results found for 'टमाटर में कीड़े'"
   - If 0 results: "No results found. Try different keywords or browse categories."
5. Support search from any page:
   - Search bar in persistent header (visible on all pages)
   - Keyboard shortcut: "/" focuses search bar (desktop)
6. Return results in <1 second for typical queries:
   - Optimize database queries with indexes (Story 2.2)
   - Test with 50-100 concurrent searches (load testing)
7. Search analytics:
   - Log all search queries (anonymized) for analytics (Story 2.11)
   - Track: query text, results count, clicked results, timestamp
   - Use data to identify content gaps and improve FAQ coverage

**Story Points:** 8
**Priority:** High (Critical for farmers who know specific question)

---

### Story 2.8: Voice Input & Text-to-Speech

**As a** Farmer,
**I want to** ask questions using voice and hear answers read aloud,
**so that** I can use AKM hands-free while working in the field.

**Acceptance Criteria:**

1. Integrate Web Speech API for voice input:
   - Supported browsers: Chrome/Edge (85% of users)
   - Graceful degradation: If unsupported browser, hide voice button
   - Language: Hindi (hi-IN) as primary, fallback to English (en-IN)
2. Voice input button in search bar:
   - Icon: Microphone 🎤
   - Position: Right side of search bar (tap to activate)
   - Visual feedback during recognition:
     - Waveform animation or pulsing microphone icon
     - Text: "सुन रहे हैं..." (Listening...)
     - Red recording indicator
3. Show text transcript for confirmation/editing before search:
   - Display recognized text in search bar
   - Allow farmer to edit text before submitting
   - "Search" button or "Cancel" option
   - Auto-submit after 3 seconds of silence (optional, test with farmers)
4. Provide graceful fallback if voice recognition fails:
   - Error message: "Voice not recognized. Please try again or type your question."
   - Automatically switch to text input mode
   - Test failure scenarios: No microphone permission, background noise, unclear speech
5. Implement text-to-speech for answer content using Web Speech Synthesis API:
   - "Listen" button on all answer pages (Story 2.6)
   - Reads full answer text aloud in Hindi
   - Voice: Female Hindi voice (default browser TTS)
   - Rate: 0.9x speed (slightly slower for clarity)
6. Text-to-speech controls:
   - Play/Pause button
   - Stop button
   - Visual indicator: Highlighted text being read (optional)
   - Auto-scroll to keep current text in view
7. Test voice accuracy with 5+ farmers with rural accents:
   - Test in realistic field conditions (background noise, wind)
   - Measure: Recognition accuracy >70% for common agricultural terms
   - If <70%, adjust language model or provide clearer voice input instructions
8. Accessibility:
   - Keyboard controls for play/pause (spacebar)
   - ARIA labels for screen readers
   - Clear visual feedback for all voice interactions

**Story Points:** 13
**Priority:** High (Differentiator for low-literacy users, Epic 1 validated effectiveness)

---

### Story 2.9: Offline Capability with Service Workers

**As a** Farmer,
**I want to** browse cached FAQs when I don't have internet connection,
**so that** I can still access agricultural information in areas with poor connectivity.

**Acceptance Criteria:**

1. Implement service workers to cache FAQ database and static assets:
   - Cache static assets: HTML, CSS, JS, icons, fonts
   - Cache API responses: FAQ content, categories
   - Cache strategy: Cache-first for static assets, Network-first with cache fallback for API
2. Cache 60%+ of FAQs (prioritize most popular categories):
   - Based on Epic 1 usage data: Crop Care (40%), Pest/Disease (30%), Weather (15%), Schemes (10%), Other (5%)
   - Pre-cache top 100-150 most viewed FAQs
   - Dynamic caching: Add to cache as farmer browses
3. Display clear offline indicator when disconnected:
   - Badge in header: "Offline Mode" with cloud-slash icon ☁️🚫
   - Color: Orange or yellow (caution)
   - Persistent across all pages while offline
4. Show "Requires internet" message for uncached content:
   - If farmer navigates to uncached FAQ: "This content is not available offline. Connect to internet to view."
   - If search attempted while offline: "Search requires internet connection. Browse categories for offline content."
   - If image recognition attempted (Epic 3): "Photo diagnosis requires internet connection."
5. Implement background sync to update cache when reconnected:
   - Auto-update cached FAQs when connection restored
   - Show "Updating content..." notification (non-blocking)
   - Update check: Once per day max (don't drain battery/data)
6. Offline cache size <10MB to respect device storage limits:
   - Monitor cache size in developer tools
   - Implement cache eviction policy: LRU (Least Recently Used) if >10MB
   - Warn user if storage quota exceeded
7. Test offline functionality on real devices:
   - Enable airplane mode, browse categories and cached FAQs
   - Verify expected pages load, uncached pages show clear error
   - Test reconnection: Background sync works, cached content updates
8. Service worker update mechanism:
   - Prompt user when new version available: "New version available. Refresh to update."
   - Auto-update on next visit (don't force immediate refresh)
   - Version content updates within 24 hours (NFR15 requirement)

**Story Points:** 13
**Priority:** High (Critical for rural connectivity, NFR6 requirement)

---

### Story 2.10: Feedback & Rating System

**As a** Farmer,
**I want to** quickly rate whether an answer was helpful,
**so that** AKM team knows what's working and can improve content.

**Acceptance Criteria:**

1. Display 5-star rating widget below every answer:
   - Position: After answer content, before "Related questions"
   - Heading: "क्या यह जवाब मददगार था?" (Was this answer helpful?)
   - 5 stars (⭐⭐⭐⭐⭐), tappable, WCAG compliant
2. Add optional "Did this help?" thumbs up/down for quicker feedback:
   - Alternative to 5-star: 👍 Helpful | 👎 Not helpful
   - Single tap records feedback
   - Larger touch targets (60x60 pixels) for ease
3. Provide optional comment field for detailed feedback:
   - Textarea: "अतिरिक्त टिप्पणी (वैकल्पिक)" (Additional comments - optional)
   - Max length: 500 characters
   - Placeholder: "Tell us how we can improve this answer..."
4. Single tap records rating with visual confirmation:
   - After rating: Show "धन्यवाद!" (Thank you!) message
   - Auto-dismiss after 2 seconds
   - Disable rating widget (prevent duplicate ratings from same session)
5. Store ratings in database linked to FAQ ID:
   - Table: `ratings` (id, faq_id, rating, comment, helpful, created_at, user_fingerprint)
   - User fingerprint: Anonymized browser fingerprint (IP hash + user agent) to prevent abuse
   - No PII collection (DPDP Act 2023 compliance)
6. No rating required - users can skip and close page:
   - Rating widget is non-blocking
   - "Skip" or "Close" button not needed (just navigate away)
   - No modal dialogs or forced feedback
7. Admin analytics dashboard (Story 2.11):
   - View average rating per FAQ
   - View recent comments for content improvement
   - Flag low-rated FAQs (<3 stars) for review/rewrite

**Story Points:** 5
**Priority:** Medium (Important for continuous improvement, not MVP blocker)

---

### Story 2.11: Analytics & Usage Tracking

**As a** Product Manager,
**I want to** track user behavior and platform performance metrics,
**so that** we can measure success and identify improvement opportunities.

**Acceptance Criteria:**

1. Implement privacy-friendly analytics:
   - Option A: Self-hosted Plausible Analytics (Docker container on backend server)
   - Option B: Simple PostgreSQL logging (custom implementation)
   - NO Google Analytics (privacy concerns, DPDP Act 2023)
2. Track user behavior metrics:
   - **Page views:** Total page views, unique visitors
   - **Popular FAQs:** Most viewed FAQ pages (top 20)
   - **Search queries:** All search queries (anonymized), zero-result searches
   - **Ratings:** Average rating per FAQ, total ratings submitted
   - **Categories:** Most viewed categories, bounce rate per category
   - **Return users:** % of users who visit multiple times
   - **Session duration:** Average time spent on platform per session
3. Track technical performance metrics:
   - **Page load times:** P50, P90, P95 load times by page type
   - **API response times:** Average response time for FAQ queries, search
   - **Offline cache hit rate:** % of page loads served from cache vs network
   - **Error rate:** 4xx and 5xx errors, JavaScript exceptions
   - **Browser/device:** Browser version, device type (mobile/tablet/desktop), OS
4. Create simple analytics dashboard for team review:
   - URL: `/admin/analytics` (admin-only, password protected)
   - Visualizations: Line charts (traffic over time), bar charts (top FAQs), tables (search queries)
   - Date range filter: Last 7 days, Last 30 days, All time
   - Export CSV option for deeper analysis
5. Ensure DPDP Act 2023 compliance:
   - No PII collection without consent (no names, emails, phone numbers)
   - Anonymized user fingerprints (IP hash, not raw IP)
   - Cookie consent not required (no tracking cookies, only essential session cookies)
   - Data retention policy: 90 days max, auto-purge old logs
6. Document what data is collected in privacy policy:
   - Create `/privacy` page (simple Hindi language)
   - List all collected data: Page views, search queries, ratings, performance metrics
   - Explain purpose: Improve platform, measure impact, fix bugs
   - No data sharing with third parties
7. Alerting for critical issues:
   - Email alert if error rate >5% for 5 minutes
   - Email alert if average page load >5 seconds for 10 minutes
   - Weekly summary email: Traffic, top FAQs, avg rating, errors

**Story Points:** 8
**Priority:** Medium (Important for product decisions, not MVP blocker)

---

### Story 2.12: PWA Configuration & Mobile Optimization

**As a** Farmer,
**I want to** add AKM to my home screen like an app,
**so that** I can access it quickly without opening browser every time.

**Acceptance Criteria:**

1. Create PWA manifest file (`manifest.json`):
   - App name: "AKM - Agri Knowledge Mentor" (short: "AKM")
   - Description: "Trusted farming answers in seconds"
   - Theme color: Deep Green (#2D5016)
   - Background color: Soft Cream (#F5F1E8)
   - Display mode: "standalone" (no browser UI)
   - Orientation: "portrait" (mobile-first)
   - Start URL: "/" (homepage)
2. Configure app icons (multiple sizes for different devices):
   - Sizes: 72x72, 96x96, 128x128, 144x144, 152x152, 192x192, 384x384, 512x512
   - Format: PNG with transparent background
   - Design: AKM logo (leaf icon + "AKM" text)
   - Maskable icon: Safe area for adaptive icons (Android)
3. Implement "Add to Home Screen" prompt for eligible devices:
   - Trigger: After 2nd visit or 2 minutes on site (user engagement signal)
   - Custom prompt: "Install AKM for quick access" (don't rely on browser default)
   - Buttons: "Add to Home Screen" | "Not now"
   - Don't show again if dismissed 3 times
4. Optimize for mobile performance:
   - **Lazy loading:** Defer offscreen images, load on scroll
   - **Image compression:** WebP format with JPEG fallback, max 500KB per image
   - **Code splitting:** Load critical JS first, defer non-essential scripts
   - **Minification:** Minify HTML, CSS, JS in production build
   - **Tree shaking:** Remove unused code (Vite/Rollup handles this)
5. Test PWA installation on Android devices:
   - Chrome: "Add to Home Screen" works, app launches in standalone mode
   - Firefox: Installation works (if supported)
   - Edge: Installation works
   - Verify app icon appears on home screen, splash screen shows theme color
6. Lighthouse PWA audit:
   - Run Lighthouse in Chrome DevTools
   - Score: 90+ (installable, works offline, fast load)
   - Fix critical issues: manifest errors, service worker issues, load time

**Story Points:** 5
**Priority:** Medium (Improves UX, not MVP blocker)

---

### Story 2.13: Admin Interface for Content Management

**As a** Content Manager,
**I want to** simple admin interface to add/edit/delete FAQs,
**so that** I can keep content current without developer assistance.

**Acceptance Criteria:**

1. Create basic admin login page (`/admin/login`):
   - Username + Password authentication (no user registration)
   - Hardcoded admin credentials in environment variables (MVP only, improve in Phase 2)
   - Session-based auth: JWT token stored in secure HTTP-only cookie
   - Password hashing: bcrypt (don't store plaintext passwords)
2. Build admin UI for FAQ CRUD operations (`/admin/faqs`):
   - **List view:** Table of all FAQs (question, category, status, last updated)
   - **Filter/search:** By category, status (draft/published), keyword
   - **Pagination:** 20 FAQs per page
   - **Actions:** Edit ✏️ | Delete 🗑️ buttons per row
3. Create FAQ form (`/admin/faqs/new` or `/admin/faqs/:id/edit`):
   - Fields:
     - Category: Dropdown (6 categories from database)
     - Question (Hindi): Text input, required
     - Answer (Hindi): Textarea or Markdown editor, required
     - Source: Text input (e.g., "ICAR"), required
     - Source URL: Text input (optional)
     - Tags: Comma-separated text input (e.g., "wheat, pest, monsoon")
     - Last Verified Date: Date picker (defaults to today)
     - Status: Dropdown (Draft | Published)
   - Validation: Required fields, max lengths, Hindi character support
4. Support Markdown or rich text editing for answer content:
   - Option A: Markdown editor (simpler, lightweight)
   - Option B: Rich text editor (WYSIWYG, easier for non-technical users)
   - Preview pane: Show how answer will render on frontend
5. Show last updated timestamp and editor for each FAQ:
   - Display in list view: "Last updated: Oct 16, 2025 by admin@akm"
   - Track in database: `faqs.updated_at`, `faqs.updated_by` (admin username)
6. Delete FAQ with confirmation:
   - "Are you sure? This cannot be undone."
   - Soft delete (mark as deleted, don't actually remove from DB) OR hard delete (team decision)
7. Deploy admin interface at `/admin` route with authentication:
   - URL: `https://akm.example.com/admin`
   - Protected: Redirect to `/admin/login` if not authenticated
   - Logout button: Clears session, redirects to login
8. Mobile-responsive (admin may use on mobile):
   - Table view works on mobile (horizontal scroll if needed)
   - Forms are mobile-friendly (large inputs, touch-friendly)

**Story Points:** 13
**Priority:** Medium (Enables non-technical content updates, can defer to post-MVP if time-constrained)

---

### Story 2.14: Performance Optimization & Budget Device Testing

**As a** Developer,
**I want to** optimize platform performance for budget smartphones,
**so that** farmers with older devices have smooth experience.

**Acceptance Criteria:**

1. Optimize JavaScript bundle size to <100KB gzipped:
   - Audit bundle: Use webpack-bundle-analyzer or Rollup visualizer
   - Remove unused dependencies
   - Code splitting: Split vendor code from app code
   - Tree shaking: Vite/Rollup removes unused code
   - Measure: Final bundle <100KB gzipped (check in production build)
2. Optimize CSS to <50KB:
   - Remove unused CSS: PurgeCSS or manual audit
   - Minify CSS in production build
   - No heavy CSS frameworks (Bootstrap, Tailwind) - custom CSS only
   - Measure: Final CSS <50KB minified
3. Implement image lazy loading and WebP format with fallbacks:
   - Lazy loading: `<img loading="lazy">` for offscreen images
   - WebP: Modern format, smaller size, serve to supported browsers
   - Fallback: JPEG for older browsers (Android 6 may not support WebP)
   - Max image size: 500KB per image, compress aggressively
4. Test on 3-4 real budget Android devices:
   - Devices: Different brands (Samsung, Xiaomi, Oppo, etc.), OS versions 6-9
   - Borrow/rent devices OR test at mobile shop OR remote device lab (BrowserStack, AWS Device Farm)
   - Test scenarios: Homepage load, category browse, search, answer view, offline mode
5. Validate page load <3 seconds on 3G:
   - Chrome DevTools: Network throttling → "Fast 3G"
   - Measure: Homepage <3s, category page <2s, answer page <2s
   - Fix bottlenecks: Large images, slow API responses, excessive JS
6. Validate time to interactive <5 seconds:
   - Lighthouse metric: Time to Interactive (TTI)
   - Target: <5 seconds on simulated budget device (4x CPU slowdown in DevTools)
   - Fix: Defer non-critical JS, reduce main thread work
7. Run Lighthouse audits achieving Performance score >80:
   - Lighthouse in Chrome DevTools (mobile mode)
   - Metrics: Performance >80, Accessibility >90, Best Practices >80, SEO >80
   - Fix critical issues flagged by Lighthouse
   - Test on multiple pages: Homepage, category, answer, search results
8. Fix critical performance bottlenecks before Story 2.15 launch:
   - No page >5s load time on 3G
   - No JavaScript errors on budget devices
   - Smooth scrolling and interaction (no jank)

**Story Points:** 8
**Priority:** High (NFR1-NFR5 requirements, critical for user experience)

---

### Story 2.15: Production Launch & Monitoring Setup

**As a** Product Manager,
**I want to** deploy platform to production with monitoring and error tracking,
**so that** we can serve pilot village farmers and detect issues quickly.

**Acceptance Criteria:**

1. Deploy to production domains:
   - Frontend: `https://akm.example.com` (Netlify)
   - Backend API: `https://api.akm.example.com` (Railway/Render)
   - Database: Supabase/Railway PostgreSQL (production tier)
2. Configure custom domain with SSL certificate:
   - Register domain: `akm.agriknowledge.in` (₹800/year for .in)
   - DNS: Point to Netlify and Railway/Render
   - SSL: Let's Encrypt certificate (auto-provisioned by hosting platforms)
   - Verify HTTPS works, no mixed content warnings
3. Set up error tracking:
   - Sentry (free tier: 5K errors/month) OR self-hosted alternative (e.g., GlitchTip)
   - Frontend: Capture JavaScript errors, unhandled promise rejections
   - Backend: Capture API errors, database errors, unhandled exceptions
   - Alerts: Email on new error types or error spike (>10 errors/minute)
4. Configure uptime monitoring:
   - UptimeRobot (free tier: 50 monitors, 5-minute intervals)
   - Monitor: Frontend homepage, backend `/health` endpoint
   - Alerts: Email + SMS if site down >5 minutes
   - Public status page (optional): `status.akm.example.com`
5. Create incident response plan:
   - Document: Who to contact, escalation path, common issues & fixes
   - On-call schedule: Assign primary and backup responders
   - Communication: How to notify users (e.g., status page, WhatsApp group message)
   - Runbook: Common issues (database connection errors, high load, deployment failures)
6. Conduct smoke tests of all critical user journeys in production:
   - Test: Homepage loads → Category browse → Answer view → Search → Rating
   - Test: Voice input → Text-to-speech → Offline mode
   - Test: Admin login → Create FAQ → Edit FAQ → Delete FAQ
   - Test: Multiple devices (desktop, mobile Android, mobile iOS if applicable)
   - Fix any critical bugs before promoting to farmers
7. Promote platform to pilot village farmers:
   - WhatsApp group message: "AKM is now live! Visit akm.agriknowledge.in or click link"
   - Update QR code posters in village with new URL
   - Village champion announces in meetings
   - Track first 100 users, monitor for issues closely

**Story Points:** 8
**Priority:** Critical (Enables production use, all stories must complete first)

---

## Compatibility Requirements

### Epic 1 Output Compatibility

- [x] FAQ content structure from Epic 1 compatible with PostgreSQL schema (Story 2.2)
- [x] Question categorization aligns with 6-category icon navigation (Stories 2.4-2.5)
- [x] Voice message effectiveness validated for text-to-speech feature (Story 2.8)
- [x] Usage data format from Epic 1 informs analytics implementation (Story 2.11)

### Epic 3 Forward Compatibility

- [x] Database schema supports future treatment recommendations table (Story 2.2)
- [x] API architecture can accommodate image upload endpoints (Story 2.1)
- [x] Frontend navigation reserves 7th icon slot for "Photo Diagnosis" (Story 2.4)
- [x] Image storage configured (Cloudflare R2 or MinIO) for Epic 3 (Story 2.1)

### Browser & Device Compatibility

- [x] Android 6.0+ devices supported (Chrome 60+) - NFR3 requirement
- [x] Budget smartphones (₹5,000-10,000, 2GB RAM) tested - NFR4 requirement
- [x] Responsive design: Mobile (primary), tablet, desktop - NFR9 requirement
- [x] Progressive enhancement: Core features work on slow 2G/3G - Network conditions requirement

---

## Risk Mitigation

### Primary Risk 1: Technology stack choice (Node.js vs Python) delays Story 2.1

**Impact:** High (blocks all technical stories)
**Probability:** Medium

**Mitigation:**
- Architect makes decision BEFORE Epic 2 kickoff (during Epic 1 execution)
- Evaluate based on: Team expertise, library ecosystem, hosting compatibility, long-term maintainability
- Default recommendation: Node.js/Express (larger ecosystem, better for monorepo, team likely has JS experience from frontend)

**Rollback Plan:** If decision delayed, proceed with Node.js/Express (team can always rewrite backend in Phase 2 if needed, but unlikely)

---

### Primary Risk 2: FAQ expansion to 200+ Q&As not completed by launch (Story 2.3)

**Impact:** High (platform launches with insufficient content)
**Probability:** Medium

**Mitigation:**
- Start Story 2.3 in parallel with Story 2.1 (content creation independent of tech work)
- Hire/contract additional content writers if Content Lead bandwidth insufficient
- Prioritize quality over quantity: Launch with 150 high-quality FAQs rather than 200 mediocre ones
- Use Epic 1 top 20 questions to prioritize FAQ creation

**Rollback Plan:** If only 100-150 FAQs ready, launch anyway (still 2-3x Epic 1 pilot) and continue expanding post-launch

---

### Primary Risk 3: Free-tier hosting insufficient (traffic spike, storage limit exceeded)

**Impact:** Medium (site slow or down)
**Probability:** Low (unlikely in Phase 1 with <10,000 users)

**Mitigation:**
- Monitor usage closely in first 2 weeks post-launch
- Documented upgrade path: Netlify Pro ($19/month), Railway Hobby ($5/month)
- Budget buffer: ₹2,000/month allows for paid tiers if needed
- Optimize early: Story 2.14 ensures platform is efficient

**Rollback Plan:** Upgrade to paid tiers immediately if free tier limits hit (e.g., Netlify bandwidth exceeded)

---

### Primary Risk 4: Hindi full-text search doesn't work well (phonetic variations, spelling errors)

**Impact:** Medium (farmers can't find answers via search)
**Probability:** Medium (Hindi search is complex)

**Mitigation:**
- Use PostgreSQL pg_trgm extension for fuzzy matching (Story 2.2)
- Test extensively with real farmer search queries from Epic 1
- Fallback: If search poor, prioritize category navigation (icon-based) as primary UX
- Phase 2: Consider dedicated search service (Elasticsearch) if pg_trgm insufficient

**Rollback Plan:** If search accuracy <60%, de-emphasize search in UI, promote category browsing as primary navigation

---

### Primary Risk 5: Service worker offline caching breaks or causes bugs

**Impact:** Medium (offline feature broken, but core platform still works online)
**Probability:** Medium (service workers are tricky, browser compatibility issues)

**Mitigation:**
- Thorough testing on multiple Android devices and browsers (Story 2.9)
- Service worker update mechanism tested (cache invalidation)
- Fallback: Graceful degradation - if service worker fails, platform works online normally
- Monitor: Track "offline cache hit rate" metric (Story 2.11)

**Rollback Plan:** If critical service worker bugs post-launch, disable service worker temporarily (platform works online-only until bug fixed)

---

### Primary Risk 6: Low farmer adoption post-launch (<100 users in first month)

**Impact:** High (business validation fails)
**Probability:** Low (Epic 1 pilot validated demand)

**Mitigation:**
- Leverage Epic 1 WhatsApp group for promotion (100+ farmers already engaged)
- Village champion actively promotes in meetings and word-of-mouth
- QR code posters in village high-traffic areas
- Story 2.11 analytics track adoption, identify bottlenecks (e.g., farmers don't understand how to use)

**Rollback Plan:** If <50 users after 2 weeks, conduct user research (why low adoption?), iterate UX based on findings

---

## Definition of Done

- [ ] All 15 stories completed with acceptance criteria met
- [ ] Platform deployed to production at custom domain with SSL
- [ ] Database seeded with 200+ verified FAQs (Epic 1 content + expansion)
- [ ] Icon-based navigation tested and validated with low-literacy farmers (80%+ comprehension)
- [ ] Search functionality works with Hindi fuzzy matching (tested with Epic 1 queries)
- [ ] Voice input and text-to-speech functional on Chrome/Edge (tested with 5+ farmers)
- [ ] Offline mode caches 60%+ of FAQs, tested on real devices with network disabled
- [ ] Performance targets met: <3s load on 3G, <5s interactive, Lighthouse score >80
- [ ] Admin interface deployed and functional (Content Manager can add/edit FAQs)
- [ ] Monitoring and error tracking operational (Sentry + UptimeRobot)
- [ ] Infrastructure costs within ₹500-2,000/month budget
- [ ] 500+ unique farmers using platform in first month post-launch
- [ ] 75%+ satisfaction rate (4+ star average rating)
- [ ] Zero critical bugs in production (P0 bugs fixed within 24 hours)

---

## Success Metrics

### Quantitative Metrics (First Month Post-Launch)

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Unique Visitors | ≥500 | ___ | ___ |
| Page Views | ≥5,000 | ___ | ___ |
| Return User Rate | ≥40% | ___% | ___ |
| Average Session Duration | ≥3 minutes | ___ min | ___ |
| FAQ Views (Top 20) | Cover 60%+ of traffic | ___% | ___ |
| Search Usage | ≥30% of sessions | ___% | ___ |
| Voice Usage | ≥20% of searches | ___% | ___ |
| Offline Cache Hit Rate | ≥50% | ___% | ___ |
| Average Rating | ≥4.0 stars | ___ | ___ |
| Satisfaction Rate | ≥75% (4-5 stars) | ___% | ___ |
| Infrastructure Costs | ≤₹2,000/month | ₹___ | ___ |

### Technical Performance Metrics

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Homepage Load Time (3G) | <3 seconds | ___ s | ___ |
| Time to Interactive | <5 seconds | ___ s | ___ |
| Lighthouse Performance | >80 | ___ | ___ |
| Lighthouse Accessibility | >90 | ___ | ___ |
| API Response Time (P95) | <1 second | ___ ms | ___ |
| Uptime | ≥99.5% | ___% | ___ |
| Error Rate | <1% | ___% | ___ |

### Qualitative Success Indicators

- [ ] Farmer testimonials demonstrate ease of use ("I found my answer in 1 minute")
- [ ] Village champion reports positive feedback from community
- [ ] Low-literacy farmers (Epic 1 pilot participants) successfully use platform independently
- [ ] Content Manager successfully updates FAQs without developer assistance (admin interface)
- [ ] No major UX complaints (navigation confusion, can't find answers, etc.)
- [ ] Technical foundation (monorepo, CI/CD, database) supports Epic 3 image recognition

---

## Dependencies

### Prerequisites (Epic 1 Outputs)

- [ ] Epic 1 completed with 50 verified FAQ transcripts
- [ ] Epic 1 usage data analyzed (query patterns, topic distribution)
- [ ] Epic 1 expansion roadmap documented (200-500 FAQ target by category)
- [ ] Top 20 most frequent questions identified
- [ ] Village champion relationship established (for promotion)

### External Dependencies

- **Architect Decisions:**
  - [x] Node.js/Express vs Python/FastAPI choice made
  - [x] Final hosting provider selection (Netlify + Railway vs alternatives)
  - [x] Database hosting (Supabase vs Railway PostgreSQL)

- **Domain & Hosting:**
  - [ ] Domain registered (₹800 budget approved)
  - [ ] Hosting accounts created (Netlify, Railway/Render, Supabase)
  - [ ] GitHub repository created

- **Content Resources:**
  - [ ] Content Lead available for Story 2.3 (150+ new FAQs)
  - [ ] Agricultural experts available for FAQ verification
  - [ ] Low-literacy farmers available for icon comprehension testing (Story 2.4)
  - [ ] Farmers available for voice accuracy testing (Story 2.8)

- **Budget Approval:**
  - [ ] ₹10,000 one-time (domain, icon design, testing incentives)
  - [ ] ₹500-2,000/month recurring (hosting, potential paid tier upgrades)

### Outputs Required by Epic 3

- [x] Production platform URL and hosting infrastructure
- [x] PostgreSQL database with treatment recommendations table schema
- [x] API architecture supporting image upload endpoints
- [x] Image storage configured (Cloudflare R2 or MinIO)
- [x] Frontend navigation with 7th icon slot reserved for "Photo Diagnosis"
- [x] Analytics system tracking image recognition usage

---

## Timeline & Sequencing

### Week 5 (Epic Start): Infrastructure & Setup
- **Days 1-3:** Story 2.1 - Project Infrastructure & Repository Setup
- **Days 1-5:** Story 2.2 - Database Schema & FAQ Data Model (parallel)
- **Days 1-40:** Story 2.3 - FAQ Content Migration & Expansion (parallel, ongoing throughout epic)

### Week 6: Core Navigation & Content Display
- **Days 6-8:** Story 2.4 - Home Screen & Icon Navigation
- **Days 9-10:** Story 2.5 - Category & Question Browsing
- **Days 11-13:** Story 2.6 - Answer Display with Source Attribution

### Week 7: Search & Voice Features
- **Days 14-16:** Story 2.7 - Search Functionality
- **Days 17-20:** Story 2.8 - Voice Input & Text-to-Speech

### Week 8: Offline, Feedback, Analytics
- **Days 21-24:** Story 2.9 - Offline Capability with Service Workers
- **Days 25-26:** Story 2.10 - Feedback & Rating System
- **Days 27-29:** Story 2.11 - Analytics & Usage Tracking

### Week 9: Platform Features & Admin
- **Days 30-31:** Story 2.12 - PWA Configuration & Mobile Optimization
- **Days 32-35:** Story 2.13 - Admin Interface for Content Management

### Week 10: Optimization & Testing
- **Days 36-38:** Story 2.14 - Performance Optimization & Budget Device Testing
- **Days 39-40:** Story 2.15 - Production Launch Prep (deployment, monitoring)

### Week 11-12: Launch & Stabilization
- **Day 41:** Story 2.15 - Production Launch
- **Days 42-56:** Post-launch monitoring, bug fixes, farmer support, collect metrics

**Total Duration:** 8 weeks development + 2 weeks stabilization = 10 weeks

**Critical Path:** Story 2.1 → Story 2.2 → Story 2.4 → Story 2.6 → Story 2.14 → Story 2.15

**Parallelizable:**
- Story 2.3 (content) can run parallel to ALL technical stories
- Stories 2.7-2.12 can have some parallelization (different developers/areas)

---

## Team & Roles

| Role | Responsibilities | Time Commitment |
|------|------------------|-----------------|
| **Tech Lead / Architect** | Technology decisions, Story 2.1-2.2 lead, code review, architecture guidance | Full-time (Weeks 5-10), Part-time (Weeks 11-12) |
| **Frontend Developer** | Stories 2.4-2.9, 2.12 (UI/UX implementation, PWA, offline) | Full-time (Weeks 6-9) |
| **Backend Developer** | Stories 2.2, 2.7, 2.11, 2.13 (Database, API, admin, analytics) | Full-time (Weeks 5-9) |
| **Content Lead** | Story 2.3 (FAQ expansion 50→200+), FAQ verification, source documentation | Full-time (Weeks 5-10) |
| **Product Manager (John)** | Epic ownership, Story 2.15 launch coordination, stakeholder communication | Part-time (10-15 hours/week) |
| **QA / Tester** | Story 2.14 budget device testing, smoke tests, regression testing | Part-time (Weeks 9-12) |
| **Village Champion** | Icon comprehension testing (Story 2.4), voice testing (Story 2.8), promotion (Story 2.15) | Part-time (5-10 hours) |
| **Agricultural Experts** | FAQ verification for Story 2.3 | Consultation basis (15-20 hours total) |

**Note:** Small team (1-2 developers) can handle this, with Frontend/Backend roles combined if needed. Content work is separate track.

---

## Budget & Resources

### One-Time Costs

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Domain Registration | ₹800 | .in or .com domain (1 year) |
| Icon Design (if outsourced) | ₹2,000 | 6 category icons, culturally appropriate |
| Device Testing (rentals) | ₹3,000 | Rent 3-4 budget Android devices for 2 weeks |
| Farmer Testing Incentives | ₹1,500 | Icon comprehension (5 farmers x ₹100), voice testing (5 x ₹100), usability (5 x ₹200) |
| SSL Certificate | ₹0 | Let's Encrypt (free via hosting) |
| Development Tools | ₹0 | VS Code, Git, Chrome DevTools (all free) |
| **Total One-Time** | **₹7,300** | ~$88 USD |

### Recurring Monthly Costs (Phase 1)

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Hosting - Frontend (Netlify) | ₹0 | Free tier: 100GB bandwidth (upgrade to Pro ₹1,600/month if exceeded) |
| Hosting - Backend (Railway/Render) | ₹0-420 | Free tier initially (Railway $5 credit/month ≈ ₹420) |
| Database (Supabase/Railway) | ₹0 | Free tier: 500MB (upgrade to ₹670/month if exceeded) |
| CDN (Cloudflare) | ₹0 | Free tier |
| Error Tracking (Sentry) | ₹0 | Free tier: 5K errors/month |
| Uptime Monitoring (UptimeRobot) | ₹0 | Free tier: 50 monitors |
| Analytics (Plausible self-hosted) | ₹0 | Runs on backend server (no extra cost) |
| GitHub Actions | ₹0 | Free tier: 2000 minutes/month |
| **Total Recurring (Free Tier)** | **₹0-500/month** | Within ₹500-2,000 budget ✓ |

### Budget Contingency (if free tiers exceeded)

| Scenario | Upgrade Cost | Trigger |
|----------|-------------|---------|
| Netlify bandwidth exceeded | +₹1,600/month | >100GB/month (unlikely Phase 1) |
| Railway paid tier | +₹420/month | Free credit exhausted |
| Supabase Pro | +₹2,100/month | >500MB database (unlikely Phase 1) |
| **Buffer Available** | ₹2,000/month | Budget allows for 1-2 paid upgrades |

---

## Handoff to Epic 3

### Story Manager Handoff (Image Recognition)

Upon Epic 2 completion, provide the following to **Epic 3 Story Manager**:

**Technical Deliverables:**
1. Production platform URL and hosting access
2. Database credentials and schema documentation (treatment recommendations table ready)
3. API documentation (REST endpoints, authentication, rate limiting)
4. Image storage configuration (Cloudflare R2 or MinIO setup)
5. Frontend codebase with navigation slot reserved for "Photo Diagnosis" icon

**Data Deliverables:**
1. Analytics data: Pest/disease question frequency (informs treatment database priorities)
2. Farmer feedback on diagnostic challenges (validates image recognition value)
3. Usage patterns: When farmers ask pest/disease questions (seasonal trends)

**Critical Requirements for Epic 3:**
- Database schema must include `treatments` table linked to disease/pest IDs
- API must support image upload endpoint (`POST /api/v1/diagnose` with multipart/form-data)
- Frontend must reserve 7th category icon "फोटो जांच" (Photo Diagnosis)
- Image storage must handle 5MB images, auto-compression, CDN delivery
- Analytics must track image recognition usage (upload count, success rate, confidence scores)

---

## Notes & Learnings

### Key Assumptions
- Epic 1 pilot validated demand for web platform (≥70% farmers want mobile/app version)
- Architect chooses Node.js/Express over Python/FastAPI (JavaScript monorepo simpler for small team)
- Free-tier hosting sufficient for Phase 1 (<10,000 users, <5GB database, <100GB bandwidth/month)
- Content Lead can expand 50→200 FAQs in 8 weeks (18-20 FAQs/week pace)
- Low-literacy farmers can use icon navigation with 80%+ comprehension (Epic 1 voice effectiveness suggests visual works)

### Open Questions
- **Final tech stack decision:** Node.js vs Python? (Blocker for Story 2.1)
- **Admin interface priority:** Launch in Epic 2 or defer to post-MVP? (Story 2.13 is Medium priority)
- **Search accuracy target:** What % of searches should return relevant results? (Assumption: ≥70% based on pg_trgm testing)
- **PWA adoption rate:** What % of farmers will "Add to Home Screen"? (Track in Story 2.11 analytics)

### Continuous Improvement
- Weekly retrospectives during development (identify blockers, adjust timeline)
- Daily standup during Weeks 9-10 (final sprint, high coordination needed)
- Post-launch retrospective (Week 12) to capture learnings for Epic 3
- User feedback loops: Monitor Story 2.10 ratings and comments, iterate FAQ content and UX

### Risk Register (Monitor Throughout Epic)
- Content delivery risk: Track Story 2.3 FAQ count weekly, flag if <150 by Week 8
- Performance risk: Run Lighthouse weekly, flag if Performance score <80
- Adoption risk: Track Story 2.11 analytics daily post-launch, flag if <50 users in Week 1
- Budget risk: Monitor hosting usage monthly, flag if approaching free tier limits

---

**Epic Status:** Ready for Planning (Pending Epic 1 Completion)
**Next Action:** Architect to finalize tech stack decision (Node.js vs Python)
**Epic Owner Approval:** _________________ Date: _________
**Architect Approval:** _________________ Date: _________

