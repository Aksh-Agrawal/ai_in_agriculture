# Project Execution Guide: Agri Knowledge Mentor (AKM)

**Version:** 1.0
**Date:** October 16, 2025
**Status:** Ready for Execution

---

## 📋 Table of Contents

1. [Current Project Status](#current-project-status)
2. [Documentation Overview](#documentation-overview)
3. [Immediate Next Steps](#immediate-next-steps)
4. [Phase 1 Execution Plan](#phase-1-execution-plan)
5. [Phase 2 Execution Plan](#phase-2-execution-plan)
6. [Team Roles & Responsibilities](#team-roles--responsibilities)
7. [Development Workflow](#development-workflow)
8. [Quality Gates & Checkpoints](#quality-gates--checkpoints)
9. [Tools & Resources](#tools--resources)

---

## Current Project Status

**Planning Phase:** ✅ COMPLETE
**Phase 0 (WhatsApp Pilot):** 🟡 READY TO START
**Phase 1 (Web Platform MVP):** 🔵 PLANNED
**Phase 2 (Enhancements):** 🔵 PLANNED

### What's Been Completed:
- ✅ Project Brief (business case, problem validation)
- ✅ Product Requirements Document (complete PRD with 20 FRs, 20 NFRs)
- ✅ Technical Architecture (complete system design)
- ✅ Epic definitions (8 epics with detailed stories)
- ✅ Technology stack selection
- ✅ Database schema design
- ✅ API specification
- ✅ Deployment architecture

### What's Next:
- 🎯 **START HERE:** Execute Epic 1 (WhatsApp Pilot)

---

## Documentation Overview

### 📁 `/docs/prd/` - Product Requirements

| Document | Purpose | When to Use |
|----------|---------|-------------|
| **goals-and-background-context.md** | Project goals and background | Reference when making product decisions |
| **requirements.md** | 20 FRs + 20 NFRs | Development must meet all requirements |
| **user-interface-design-goals.md** | UX/UI principles | Design reference for all UI work |
| **technical-assumptions.md** | Technical constraints | Architecture decisions reference |
| **epic-list.md** | All 8 epics overview | Sprint planning, prioritization |
| **epic-1-whatsapp-pilot.md** | Phase 0 details | START HERE - First 2 weeks |
| **epic-2-web-platform-mvp.md** | Phase 1 core platform | Weeks 5-12 implementation |
| **epic-3-image-recognition.md** | Phase 1.5 AI features | Weeks 11-16 implementation |
| **epic-4-proactive-alert-system.md** | Phase 2 weather alerts | Month 6-9 implementation |
| **epic-5-multi-language-support.md** | Phase 2 localization | Month 9-12 implementation |
| **epic-6-farmer-profiles-and-authentication.md** | Phase 2 user accounts | Month 6-9 implementation |
| **epic-7-market-price-intelligence.md** | Phase 2 crowd-sourced prices | Month 12-18 implementation |
| **epic-8-admin-dashboard-and-analytics.md** | Phase 2 admin tools | Month 3-6 implementation |

### 📁 `/docs/architecture/` - Technical Architecture

| Document | Purpose | When to Use |
|----------|---------|-------------|
| **1-introduction.md** | Architecture overview | Onboarding new developers |
| **2-high-level-architecture.md** | System components diagram | Understanding system design |
| **3-tech-stack.md** | Technology decisions | **CRITICAL: Reference before coding** |
| **4-data-models.md** | Database entities | Backend development |
| **5-api-specification.md** | REST API endpoints | Frontend-backend integration |
| **6-components-architecture.md** | Frontend components | Frontend development |
| **7-external-apis.md** | Third-party integrations | API integration work |
| **8-core-workflows.md** | Sequence diagrams | Understanding user flows |
| **9-database-schema.md** | PostgreSQL schema | Database setup, migrations |
| **10-frontend-architecture.md** | Preact structure | Frontend development |
| **11-backend-architecture.md** | Node.js/Express structure | Backend development |
| **12-unified-project-structure.md** | Monorepo layout | Project setup |
| **13-development-workflow.md** | Git, CI/CD processes | Daily development workflow |
| **14-deployment-architecture.md** | Hosting, environments | DevOps, deployment |
| **15-security-and-performance.md** | Security, optimization | Security review, optimization |
| **16-testing-strategy.md** | Test approach | Writing tests |
| **17-coding-standards.md** | Code style, conventions | Daily coding reference |
| **18-error-handling-strategy.md** | Error patterns | Error handling implementation |
| **19-monitoring-and-observability.md** | Logging, monitoring | Production monitoring |

### 📁 `/docs/` - Supporting Documents

| Document | Purpose |
|----------|---------|
| **brief.md** | Original project brief (comprehensive context) |
| **brainstorming-session-results.md** | Problem exploration and ideation |

---

## Immediate Next Steps

### 🎯 Week 1-2: Epic 1 - WhatsApp Pilot

**Goal:** Validate farmer demand with ZERO cost before building anything.

#### **Day 1-3: Village Partnership**
```bash
# Action Items:
1. Review: docs/prd/epic-1-whatsapp-pilot.md (Story 1.1)
2. Identify 3-5 candidate villages
3. Contact sarpanch/cooperative leaders
4. Secure commitment from 1 village
5. Recruit village champion
```

#### **Day 4-7: Content Preparation**
```bash
# Action Items:
1. Review: docs/prd/requirements.md (FR1, FR2)
2. Compile 50 agricultural Q&As (Story 1.2)
3. Verify answers with authoritative sources
4. Record 50 voice messages in Hindi/regional language
5. Create question-to-answer index
```

#### **Day 8-10: WhatsApp Setup**
```bash
# Action Items:
1. Create WhatsApp group (Story 1.3)
2. Design QR code poster
3. Onboard 100+ farmers with village champion
4. Send welcome message
```

#### **Day 11-24: Pilot Execution**
```bash
# Action Items:
1. Monitor group 8 AM - 8 PM daily (Story 1.4)
2. Respond to questions within 2 hours
3. Track all questions and responses
4. Collect feedback (thumbs up/down)
5. Maintain response time <2 hours for 85%+ questions
```

#### **Day 25-28: Analysis & Decision**
```bash
# Action Items:
1. Analyze pilot data (Story 1.5)
2. Calculate metrics: engagement rate, satisfaction, top questions
3. Conduct 10-15 farmer exit interviews
4. Compile "Pilot Success Report"
5. DECISION: Go/No-Go to Phase 1 (Web Platform)
```

**📊 Success Criteria to Proceed:**
- ✅ 100+ farmers joined
- ✅ 70%+ engagement rate
- ✅ Average satisfaction >3.5/5.0
- ✅ Clear top 20 questions identified

---

## Phase 1 Execution Plan

### 🚀 Week 5-12: Build Web Platform MVP

**Prerequisites:**
- ✅ WhatsApp pilot successful
- ✅ Team assembled (1-2 developers, 1 content lead)
- ✅ Architecture documentation reviewed

### Week 5: Setup & Planning Sprint

**References:**
- `docs/architecture/12-unified-project-structure.md`
- `docs/architecture/13-development-workflow.md`
- `docs/architecture/14-deployment-architecture.md`

**Tasks:**
```bash
# Story 2.1: Infrastructure Setup
1. Create Git monorepo structure
   - /frontend (Preact + TypeScript)
   - /backend (Node.js + Express)
   - /shared (shared types)
   - /docs

2. Set up GitHub Actions CI/CD
   - Automated testing
   - Auto-deploy to Netlify (frontend)
   - Auto-deploy to Railway (backend)

3. Configure environments
   - Development (.env.development)
   - Production (.env.production)

4. Deploy "Hello World" to production
   - Validate deployment pipeline

5. Document setup in README.md

# Reference Documents:
- docs/architecture/12-unified-project-structure.md
- docs/architecture/13-development-workflow.md
```

### Week 6: Database & Backend Foundation

**References:**
- `docs/architecture/9-database-schema.md`
- `docs/architecture/11-backend-architecture.md`
- `docs/architecture/5-api-specification.md`

**Tasks:**
```bash
# Story 2.2: Database Schema & FAQ Data Model
1. Set up PostgreSQL on Railway
2. Create database migrations
   - faqs table
   - categories table
   - tags table
   - feedback table
3. Configure full-text search (pg_trgm extension)
4. Implement FAQ CRUD API endpoints
5. Seed database with 50 pilot FAQs
6. Test search with Hindi queries

# Reference Documents:
- docs/architecture/9-database-schema.md
- docs/architecture/11-backend-architecture.md
- docs/prd/requirements.md (FR2, FR15)
```

### Week 7-8: Frontend Core UI

**References:**
- `docs/architecture/10-frontend-architecture.md`
- `docs/architecture/6-components-architecture.md`
- `docs/prd/user-interface-design-goals.md`

**Tasks:**
```bash
# Story 2.4: Home Screen & Icon Navigation
# Story 2.5: Category & Question Browsing
# Story 2.6: Answer Display

1. Set up Preact + Vite + TypeScript
2. Create Home screen with 6 category icons
3. Build Category listing page
4. Build Answer display page with source attribution
5. Implement responsive design (mobile-first)
6. Test on 3-4 budget Android devices

# Critical Performance Targets:
- Page load <3s on 3G
- Bundle size <100KB gzipped
- Works on Android 6+

# Reference Documents:
- docs/architecture/10-frontend-architecture.md
- docs/architecture/6-components-architecture.md
- docs/prd/user-interface-design-goals.md
- docs/architecture/15-security-and-performance.md
```

### Week 8-9: Search & Voice Features

**References:**
- `docs/architecture/7-external-apis.md`
- `docs/prd/requirements.md` (FR4, FR5)

**Tasks:**
```bash
# Story 2.7: Search Functionality
# Story 2.8: Voice Input & TTS

1. Implement search bar with fuzzy matching
2. Integrate Web Speech API for voice input
3. Add text-to-speech for answers
4. Test voice accuracy with rural accents
5. Provide fallback to text input

# Reference Documents:
- docs/architecture/7-external-apis.md
- docs/prd/requirements.md (FR4, FR5, FR15)
```

### Week 9-10: Offline & PWA

**References:**
- `docs/architecture/10-frontend-architecture.md`
- `docs/prd/requirements.md` (FR6, NFR6)

**Tasks:**
```bash
# Story 2.9: Offline Capability
# Story 2.12: PWA Configuration

1. Implement service workers with Workbox
2. Cache 60%+ of FAQs (most popular)
3. Create PWA manifest
4. Test offline functionality
5. Optimize for mobile performance

# Reference Documents:
- docs/architecture/10-frontend-architecture.md
- docs/prd/requirements.md (FR6, NFR6)
- docs/architecture/15-security-and-performance.md
```

### Week 10-11: Analytics & Admin

**References:**
- `docs/architecture/11-backend-architecture.md`
- `docs/prd/requirements.md` (FR10, FR20)

**Tasks:**
```bash
# Story 2.10: Feedback & Rating
# Story 2.11: Analytics
# Story 2.13: Admin Interface

1. Add 5-star rating widget
2. Implement analytics tracking
3. Build basic admin interface for FAQ management
4. Create analytics dashboard

# Reference Documents:
- docs/architecture/11-backend-architecture.md
- docs/prd/requirements.md (FR9, FR10, FR20)
```

### Week 11-12: Testing & Launch

**References:**
- `docs/architecture/16-testing-strategy.md`
- `docs/architecture/15-security-and-performance.md`

**Tasks:**
```bash
# Story 2.14: Performance Optimization
# Story 2.15: Production Launch

1. Test on budget devices (Android 6-9)
2. Optimize bundle size (<100KB)
3. Run Lighthouse audits (Performance >80)
4. Set up error tracking (Sentry)
5. Configure uptime monitoring
6. Deploy to production
7. Promote to pilot village farmers

# Validation Checklist:
- ✅ All 20 FRs implemented
- ✅ All 20 NFRs met
- ✅ Page load <3s on 3G
- ✅ Works on Android 6+ devices
- ✅ 200+ FAQs in database
- ✅ Offline works for 60%+ FAQs

# Reference Documents:
- docs/architecture/16-testing-strategy.md
- docs/architecture/15-security-and-performance.md
- docs/prd/requirements.md (ALL)
```

### Week 11-16: Parallel - Image Recognition

**References:**
- `docs/prd/epic-3-image-recognition.md`
- `docs/architecture/7-external-apis.md`

**Tasks:**
```bash
# Can be developed in parallel during weeks 11-16
# See docs/prd/epic-3-image-recognition.md for 6 stories

1. Story 3.1: Image Upload Interface
2. Story 3.2: Kindwise API Integration
3. Story 3.3: Diagnosis Results Display
4. Story 3.4: Treatment Database
5. Story 3.5: Confidence Threshold Logic
6. Story 3.6: Analytics

# Reference Documents:
- docs/prd/epic-3-image-recognition.md
- docs/architecture/7-external-apis.md
```

---

## Phase 2 Execution Plan

### Month 4-18: Enhancement Rollout

**Phase 2A (Months 4-9): Foundation**
```bash
# Epic 6: Farmer Profiles & Authentication (6-9 months)
- JWT authentication
- User registration/login
- Farmer profiles with crop tracking
- Saved FAQs and bookmarks

Reference: docs/prd/epic-6-farmer-profiles-and-authentication.md

# Epic 8: Admin Dashboard & Analytics (3-6 months)
- Analytics dashboard
- FAQ performance reports
- System health monitoring
- Impact reports

Reference: docs/prd/epic-8-admin-dashboard-and-analytics.md
```

**Phase 2B (Months 9-15): Engagement**
```bash
# Epic 4: Proactive Alert System (6-9 months)
- Requires Epic 6 (Farmer Profiles) first
- Weather API integration
- Alert logic engine
- SMS gateway integration

Reference: docs/prd/epic-4-proactive-alert-system.md

# Epic 5: Multi-Language Support (9-12 months)
- Can run in parallel with Epic 4
- i18n framework
- 5 regional languages
- Regional FAQ content

Reference: docs/prd/epic-5-multi-language-support.md
```

**Phase 2C (Months 12-18): Community**
```bash
# Epic 7: Market Price Intelligence (9-12 months)
- Requires Epic 6 (Farmer Profiles) and critical mass
- Price reporting interface
- Price verification system
- Real-time price display

Reference: docs/prd/epic-7-market-price-intelligence.md
```

---

## Team Roles & Responsibilities

### Core Team Structure

#### **Product Owner (Sarah - PO persona)**
**Responsibilities:**
- Backlog prioritization
- Story refinement
- Acceptance criteria validation
- Stakeholder communication

**Key Documents:**
- All PRD files (`docs/prd/*.md`)
- `docs/brief.md` for business context

---

#### **Product Manager (John - PM persona)**
**Responsibilities:**
- Strategic planning
- Epic creation and management
- Roadmap planning
- Stakeholder alignment

**Key Documents:**
- `docs/brief.md`
- `docs/prd/epic-list.md`
- All epic documents

---

#### **Lead Developer / Architect**
**Responsibilities:**
- Technical architecture decisions
- Code review
- DevOps and deployment
- Performance optimization

**Key Documents:**
- ALL files in `docs/architecture/`
- Especially: `3-tech-stack.md`, `12-unified-project-structure.md`

---

#### **Frontend Developer**
**Responsibilities:**
- Preact component development
- UI implementation
- Performance optimization
- Accessibility compliance

**Key Documents:**
- `docs/architecture/10-frontend-architecture.md`
- `docs/architecture/6-components-architecture.md`
- `docs/architecture/3-tech-stack.md`
- `docs/prd/user-interface-design-goals.md`
- `docs/architecture/17-coding-standards.md`

---

#### **Backend Developer**
**Responsibilities:**
- API development
- Database management
- Third-party integrations
- Security implementation

**Key Documents:**
- `docs/architecture/11-backend-architecture.md`
- `docs/architecture/5-api-specification.md`
- `docs/architecture/9-database-schema.md`
- `docs/architecture/7-external-apis.md`
- `docs/architecture/17-coding-standards.md`

---

#### **Content Lead**
**Responsibilities:**
- FAQ content creation
- Agricultural expert coordination
- Translation management
- Content quality assurance

**Key Documents:**
- `docs/prd/requirements.md` (FR2)
- `docs/brief.md` (target users, problem statement)
- All epic documents (for content requirements)

---

## Development Workflow

### Daily Development Process

#### **1. Pick a Story**
```bash
# Example: Starting Story 2.4 (Home Screen & Icon Navigation)
1. Read the story in docs/prd/epic-2-web-platform-mvp.md
2. Review acceptance criteria
3. Check related architecture docs:
   - docs/architecture/10-frontend-architecture.md
   - docs/architecture/6-components-architecture.md
   - docs/prd/user-interface-design-goals.md
```

#### **2. Reference Architecture**
```bash
# Before writing code, always check:
1. docs/architecture/3-tech-stack.md (technology to use)
2. docs/architecture/17-coding-standards.md (code style)
3. Relevant component/API specification

# Example for frontend work:
- Check docs/architecture/10-frontend-architecture.md
- Follow component patterns in docs/architecture/6-components-architecture.md
```

#### **3. Write Code**
```bash
# Follow structure from:
docs/architecture/12-unified-project-structure.md

# Frontend component example:
/frontend/src/components/CategoryIcon.tsx

# Backend API example:
/backend/src/routes/faqs.ts
```

#### **4. Write Tests**
```bash
# Reference:
docs/architecture/16-testing-strategy.md

# Frontend: Vitest
# Backend: Jest
# E2E: Playwright
```

#### **5. Create Pull Request**
```bash
# Follow git workflow from:
docs/architecture/13-development-workflow.md

# PR should reference:
- Epic number (e.g., Epic 2)
- Story number (e.g., Story 2.4)
- Acceptance criteria met
```

#### **6. Deploy**
```bash
# Auto-deploy on merge to main
# Process documented in:
docs/architecture/14-deployment-architecture.md
```

---

## Quality Gates & Checkpoints

### After Epic 1 (WhatsApp Pilot)
**GO/NO-GO Decision Point**

✅ **GO Criteria:**
- 100+ farmers joined
- 70%+ engagement rate
- Satisfaction >3.5/5.0
- Top 20 questions identified

❌ **NO-GO Actions:**
- Iterate on content
- Re-run pilot with improvements
- Reconsider problem/solution fit

---

### After Epic 2 (Web Platform MVP)
**Launch Readiness Checklist**

✅ **Must Meet ALL:**
- [ ] All 20 FRs implemented (docs/prd/requirements.md)
- [ ] All 20 NFRs met (docs/prd/requirements.md)
- [ ] Page load <3s on 3G (NFR1)
- [ ] Works on Android 6+ (NFR3)
- [ ] 200+ FAQs in database (FR2)
- [ ] Offline works for 60%+ FAQs (FR6)
- [ ] Security audit passed (docs/architecture/15-security-and-performance.md)
- [ ] Performance score >80 (Lighthouse)
- [ ] Usability tested with 5+ low-literacy farmers

---

### After Epic 3 (Image Recognition)
**Feature Validation**

✅ **Success Criteria:**
- [ ] Image recognition accuracy >75% (NFR11)
- [ ] False positive rate <5% (NFR12)
- [ ] Confidence threshold working (<70% = request better photo)
- [ ] Treatment recommendations verified by experts
- [ ] Farmers rate feature >4.0/5.0

---

### Phase 2 Epic Start Gates

**Before starting ANY Phase 2 Epic:**
1. ✅ Phase 1 fully deployed and stable
2. ✅ 500+ active monthly farmers
3. ✅ Platform uptime >99.5% for 30 days
4. ✅ Budget sustainable (under ₹2,000/month)
5. ✅ Team capacity available

**Epic 4 & Epic 7 Prerequisite:**
- ✅ Epic 6 (Farmer Profiles) MUST be completed first

---

## Tools & Resources

### Essential Tools Setup

#### **Development Environment**
```bash
# Install:
- Node.js 20 LTS
- PostgreSQL 14+
- Git
- VS Code (recommended IDE)

# VS Code Extensions:
- ESLint
- Prettier
- TypeScript
- Vite
```

#### **Hosting Accounts**
```bash
# Create accounts:
- GitHub (code repository)
- Netlify (frontend hosting)
- Railway (backend + database hosting)
- Cloudflare (R2 for image storage)

# Optional (Phase 2):
- OpenWeatherMap (weather API)
- TextLocal/MSG91 (SMS gateway)
- Kindwise Plant ID (image recognition)
```

#### **Monitoring Tools**
```bash
# Set up:
- UptimeRobot (uptime monitoring)
- Sentry (error tracking - optional)
- Google Analytics / Plausible (analytics)
```

---

### Development Commands Reference

#### **Initial Setup**
```bash
# Clone and setup
git clone <repo-url>
cd ai_in_agriculture

# Install dependencies
cd frontend && npm install
cd ../backend && npm install

# Set up environment variables
cp .env.example .env.development
# Edit .env.development with your values

# Run database migrations
cd backend && npm run migrate

# Start development servers
npm run dev  # (both frontend and backend)
```

#### **Common Commands**
```bash
# Frontend (from /frontend):
npm run dev          # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run test         # Run Vitest tests
npm run lint         # Lint code

# Backend (from /backend):
npm run dev          # Start dev server with hot reload
npm run build        # Compile TypeScript
npm run start        # Start production server
npm run test         # Run Jest tests
npm run migrate      # Run database migrations
npm run seed         # Seed database with initial data

# Root commands:
npm run test:all     # Run all tests
npm run lint:all     # Lint all code
```

---

## Key Success Factors

### ✅ Documentation Usage

**Before ANY development work:**
1. Read the relevant epic document
2. Review the specific story acceptance criteria
3. Check architecture documentation for technical approach
4. Verify tech stack choices in `docs/architecture/3-tech-stack.md`
5. Follow coding standards in `docs/architecture/17-coding-standards.md`

### ✅ Communication Protocol

**For Product Owner (PO):**
- Use `/po` command to enter Sarah (PO) persona
- Validate stories against acceptance criteria
- Check backlog with `docs/prd/epic-*.md`

**For Product Manager (PM):**
- Use `/pm` command to enter John (PM) persona
- Create new epics using `docs/.bmad-core/tasks/brownfield-create-epic.md`
- Manage roadmap with `docs/prd/epic-list.md`

### ✅ Continuous Validation

**Weekly Checklist:**
- [ ] Are we meeting NFRs? (docs/prd/requirements.md)
- [ ] Is performance acceptable? (<3s load on 3G)
- [ ] Does it work on budget devices? (Android 6+)
- [ ] Is budget sustainable? (₹500-2,000/month)
- [ ] Are farmers satisfied? (>4.0/5.0 ratings)

---

## Emergency Contacts & Escalation

### Technical Issues
**Reference:** `docs/architecture/19-monitoring-and-observability.md`

**Production Down:**
1. Check Railway/Netlify status dashboards
2. Review error logs (Winston backend logs)
3. Check external API status (Kindwise, Weather API)
4. Rollback to last stable deployment if needed

### Product Issues
**Reference:** `docs/prd/requirements.md`

**Feature Not Meeting Requirements:**
1. Review acceptance criteria in epic document
2. Check if NFRs are being violated
3. Escalate to Product Owner for priority decision

---

## 🎯 Action Items Summary

### IMMEDIATE (Week 1):
1. ✅ Read `docs/prd/epic-1-whatsapp-pilot.md`
2. ✅ Identify pilot village
3. ✅ Start FAQ content compilation

### Week 2-4:
1. ✅ Execute WhatsApp pilot
2. ✅ Collect data and feedback
3. ✅ Make Go/No-Go decision

### Week 5:
1. ✅ Set up development environment
2. ✅ Create monorepo structure (reference: `docs/architecture/12-unified-project-structure.md`)
3. ✅ Configure CI/CD (reference: `docs/architecture/13-development-workflow.md`)

### Week 6-12:
1. ✅ Follow Phase 1 Execution Plan (above)
2. ✅ Build Web Platform MVP
3. ✅ Validate against all requirements

---

## 📚 Learning Resources

**For Developers New to Project:**
1. Start with `docs/brief.md` (understand the problem)
2. Read `docs/architecture/1-introduction.md` (architecture overview)
3. Review `docs/architecture/3-tech-stack.md` (technologies being used)
4. Study `docs/architecture/12-unified-project-structure.md` (codebase structure)

**For Product Team:**
1. Read `docs/brief.md` (complete context)
2. Review `docs/prd/goals-and-background-context.md`
3. Understand `docs/prd/epic-list.md` (roadmap)

---

## 🎉 Success Milestones

**Month 1:** WhatsApp pilot complete, decision to proceed ✅
**Month 3:** Web platform MVP launched to pilot village 🎯
**Month 4:** Image recognition live 🎯
**Month 6:** 500+ active farmers using platform 🎯
**Month 9:** Farmer profiles + alerts launched 🎯
**Month 12:** Multi-language support live 🎯
**Month 18:** Full Phase 2 complete, 5,000+ farmers 🎯

---

**Questions? Issues?**
- Refer to this guide first
- Check relevant documentation in `/docs/prd/` or `/docs/architecture/`
- Use Claude Code `/po` or `/pm` personas for guided assistance

**Good luck with the AKM project! You have everything you need to succeed.** 🚀
