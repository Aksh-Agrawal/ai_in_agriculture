# Epic 2: Web Platform MVP - Core Agricultural Knowledge System

**Epic Goal (Expanded):** Build and launch production-ready mobile-first web platform enabling farmers to find verified agricultural answers in <30 seconds through icon-based navigation, curated FAQ database, optional voice interface, and offline capability. Establish complete technical foundation (monorepo, CI/CD, hosting, database, analytics) for all future features.

---

## Story 2.1: Project Infrastructure & Repository Setup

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

## Story 2.2: Database Schema & FAQ Data Model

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

## Story 2.3: FAQ Content Migration & Expansion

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

## Story 2.4: Home Screen & Icon Navigation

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

## Story 2.5: Category & Question Browsing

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

## Story 2.6: Answer Display with Source Attribution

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

## Story 2.7: Search Functionality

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

## Story 2.8: Voice Input & Text-to-Speech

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

## Story 2.9: Offline Capability with Service Workers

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

## Story 2.10: Feedback & Rating System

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

## Story 2.11: Analytics & Usage Tracking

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

## Story 2.12: PWA Configuration & Mobile Optimization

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

## Story 2.13: Admin Interface for Content Management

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

## Story 2.14: Performance Optimization & Budget Device Testing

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

## Story 2.15: Production Launch & Monitoring Setup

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
