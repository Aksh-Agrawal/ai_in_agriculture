# Epic List

Based on the MVP scope and phased implementation strategy, AKM development is organized into **8 epics** that deliver sequential, end-to-end functionality:

## Phase 1: MVP Epics

### Epic 1: WhatsApp Pilot - Zero-Cost MVP Validation
**Goal:** Validate farmer demand for trusted agricultural information through manual WhatsApp-based pilot before committing to custom technology development. Launch 2-week pilot with 100+ farmers, collect usage data, and establish baseline metrics for Phase 1 design decisions.

**Value Delivered:** Proof of concept with real farmers, validated FAQ content coverage, usage pattern data, and pilot success metrics to justify Phase 1 investment.

**Timeline:** Weeks 1-4 (2 weeks prep, 2 weeks pilot execution)

**Status:** Phase 1

---

### Epic 2: Web Platform MVP - Core Agricultural Knowledge System
**Goal:** Build and launch mobile-first web platform with icon-based navigation, curated FAQ database (200-500 Q&As), optional voice interface, offline capability, and basic analytics. Enable farmers to find verified agricultural answers in <30 seconds without registration.

**Value Delivered:** Fully functional, scalable web platform that serves pilot village farmers and beyond. Establishes technical foundation (monorepo, CI/CD, hosting, database) for all future features.

**Timeline:** Weeks 5-12 (8 weeks development, testing, launch)

**Status:** Phase 1

---

### Epic 3: Image Recognition - AI-Powered Crop Diagnosis
**Goal:** Integrate image recognition capability allowing farmers to upload crop photos for AI-powered disease/pest identification with treatment recommendations. Transform diagnostic accuracy from verbal descriptions to visual analysis.

**Value Delivered:** High-impact differentiator that sets AKM apart from text-only platforms. Provides tangible value for complex diagnostic queries that text FAQs cannot address effectively.

**Timeline:** Weeks 11-16 (developed in parallel with Epic 2 weeks 7-12, launched in Month 4)

**Status:** Phase 1.5

---

## Phase 2: Post-MVP Enhancement Epics

### Epic 4: Proactive Alert System - Weather-Based Prevention
**Goal:** Implement proactive weather-based preventive alerts and seasonal reminders personalized to farmer's crops and planting dates, shifting AKM from reactive problem-solving to preventive value delivery.

**Value Delivered:** Transforms AKM from Q&A tool to daily trusted advisor; prevents crop losses before they occur; increases farmer retention through proactive engagement.

**Timeline:** 6-9 months post-MVP launch

**Status:** Phase 2

**Prerequisites:** Epic 6 (Farmer Profiles) for personalization

---

### Epic 5: Multi-Language Support - Regional Language Expansion
**Goal:** Expand AKM beyond Hindi to support 5 major regional Indian languages (Tamil, Telugu, Marathi, Bengali, Gujarati), ensuring farmers across India can access agricultural knowledge in their mother tongue.

**Value Delivered:** Expands addressable market from 50% to 80%+ of Indian farmers; increases trust and comprehension through native language support; enables state-level partnerships.

**Timeline:** 9-12 months post-MVP launch

**Status:** Phase 2

**Prerequisites:** None (can start independently)

---

### Epic 6: Farmer Profiles & Authentication - Personalized Experience
**Goal:** Implement optional user accounts with JWT authentication, enabling farmers to create profiles, track their crops and fields, save preferences, and receive personalized recommendations and history.

**Value Delivered:** Increases farmer retention through personalization; enables advanced features (alerts, crop tracking, activity history); builds farmer relationship data for improved recommendations.

**Timeline:** 6-9 months post-MVP launch

**Status:** Phase 2

**Prerequisites:** None (foundational for Epic 4 and Epic 7)

---

### Epic 7: Market Price Intelligence - Crowd-Sourced Price Reporting
**Goal:** Implement crowd-sourced market price reporting system enabling farmers to report and view real-time mandi (market) prices, helping them make informed selling decisions and get fair prices for their produce.

**Value Delivered:** Empowers farmers with price transparency; reduces information asymmetry with middlemen; creates bi-directional value (farmers contribute data, receive insights); strengthens daily engagement.

**Timeline:** 9-12 months post-MVP launch (requires critical mass of users)

**Status:** Phase 2

**Prerequisites:** Epic 6 (Farmer Profiles) for verified reporting

---

### Epic 8: Admin Dashboard & Enhanced Analytics
**Goal:** Build comprehensive admin dashboard with analytics, reporting, content management tools, and system health monitoring to enable data-driven decisions and efficient platform management.

**Value Delivered:** Enables team to monitor platform health, make data-driven product decisions, manage content efficiently, identify issues proactively, and demonstrate impact to funders/partners.

**Timeline:** 3-6 months post-MVP launch

**Status:** Phase 2

**Prerequisites:** None (can start early in Phase 2)

---

## Epic Dependencies

```
Phase 1 (MVP):
  Epic 1 → Epic 2 → Epic 3 (sequential)

Phase 2 (Enhancements):
  Epic 6 (Farmer Profiles) → Epic 4 (Alerts) [required]
  Epic 6 (Farmer Profiles) → Epic 7 (Market Prices) [required]
  Epic 5 (Multi-Language) → independent
  Epic 8 (Admin Dashboard) → independent
```

---

## Implementation Priority Recommendation

**Phase 1 (Weeks 1-16):**
1. Epic 1: WhatsApp Pilot ✓
2. Epic 2: Web Platform MVP ✓
3. Epic 3: Image Recognition ✓

**Phase 2A (Months 4-9):**
1. **Epic 6: Farmer Profiles** (foundational for others)
2. **Epic 8: Admin Dashboard** (helps monitor Phase 1 performance)

**Phase 2B (Months 9-15):**
3. **Epic 4: Proactive Alerts** (depends on Epic 6)
4. **Epic 5: Multi-Language** (can parallel with Epic 4)

**Phase 2C (Months 12-18):**
5. **Epic 7: Market Prices** (depends on Epic 6, requires critical mass)

---
