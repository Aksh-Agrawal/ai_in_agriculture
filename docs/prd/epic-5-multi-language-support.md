# Epic 5: Multi-Language Support - Regional Language Expansion

**Epic Goal:** Expand AKM beyond Hindi to support 5 major regional Indian languages (Tamil, Telugu, Marathi, Bengali, Gujarati), ensuring farmers across India can access agricultural knowledge in their mother tongue.

**Status:** Phase 2 (Post-MVP)

**Timeline:** 9-12 months post-MVP launch

**Business Value:** Expands addressable market from 50% to 80%+ of Indian farmers; increases trust and comprehension through native language support; enables state-level partnerships.

---

## Existing System Context

**Current relevant functionality:**
- Web platform with Hindi-only interface and content
- FAQ database in Hindi with 200+ entries
- Voice input/output using Web Speech API (Hindi)
- Text-to-speech in Hindi

**Technology stack:**
- Frontend: Preact + TypeScript
- Backend: Node.js/Express + PostgreSQL
- No i18n framework currently implemented

**Integration points:**
- Need to add i18n framework (i18next)
- Need to extend database schema for multi-language content
- Need regional voice recording/TTS support
- Need language-specific FAQ content for regional crops

---

## Enhancement Details

**What's being added/changed:**
1. i18n framework integration (i18next) for UI strings
2. Database schema extension to support multi-language FAQ content
3. Language selector UI component
4. Regional FAQ content covering region-specific crops, pests, schemes
5. Regional voice/TTS support for 5 languages
6. Translation management workflow

**How it integrates:**
- Frontend language switching without page reload
- Database stores FAQ content in multiple languages with language_code field
- Browser language detection for default language selection
- Service worker caches FAQs by language

**Success criteria:**
- Support 5 languages: Tamil, Telugu, Marathi, Bengali, Gujarati
- 80%+ FAQ coverage in each language (160+ FAQs per language)
- Language switching <500ms response time
- Regional farmers rate comprehension >4.5/5.0
- Voice input accuracy >70% for each language

---

## Stories

### Story 5.1: i18n Framework Integration & Architecture
**Description:** Integrate i18next framework and establish multi-language architecture for frontend and backend.

**Key Tasks:**
- Install and configure i18next in frontend
- Extract all hardcoded UI strings into translation files
- Create language JSON files for Hindi + 5 regional languages
- Implement language detection and persistence (localStorage)
- Build language selector component in header

---

### Story 5.2: Database Schema Extension for Multi-Language Content
**Description:** Extend PostgreSQL schema to support FAQ content in multiple languages while maintaining full-text search capability.

**Key Tasks:**
- Design multi-language FAQ table structure (separate rows vs JSONB)
- Update full-text search indexes for each language
- Create API endpoints accepting language parameter
- Build migration script for existing Hindi FAQs
- Test query performance with multi-language data

---

### Story 5.3: Regional FAQ Content Research & Translation
**Description:** Research region-specific agricultural topics, translate existing FAQs, and create new region-specific content for each language.

**Key Tasks:**
- Partner with regional agricultural universities for content validation
- Translate existing 200+ Hindi FAQs to 5 languages (1000+ translations)
- Research region-specific crops, pests, and government schemes
- Create 50+ new FAQs per language for regional topics
- Verify accuracy with native speaker agricultural experts

---

### Story 5.4: Regional Voice & Text-to-Speech Support
**Description:** Implement voice input and TTS for 5 regional languages with natural dialect support.

**Key Tasks:**
- Test Web Speech API support for each language
- Identify gaps and implement fallback solutions (Whisper STT for unsupported languages)
- Configure regional TTS voices (Google Cloud TTS or Coqui TTS)
- Record regional voice samples for testing
- Validate voice accuracy with native speakers from rural areas

---

### Story 5.5: Language-Specific Category & Icon Localization
**Description:** Localize category names, icon labels, and navigation elements for cultural appropriateness in each language.

**Key Tasks:**
- Translate category names and descriptions
- Review icons for cultural appropriateness (some symbols may differ)
- Localize error messages and system notifications
- Adapt date/number formats for each region
- Test UI comprehension with low-literacy users in each language

---

### Story 5.6: Translation Management Workflow
**Description:** Build workflow for ongoing translation updates, quality control, and regional content expansion.

**Key Tasks:**
- Create translator accounts in admin system
- Build translation queue for new FAQs
- Implement translation status tracking (draft, translated, reviewed, published)
- Establish regional content moderators/reviewers
- Document translation guidelines and quality standards

---

## Compatibility Requirements

- [ ] Hindi content and functionality remain unchanged
- [ ] Language preference persists across sessions
- [ ] Offline caching works for all languages (prioritize farmer's selected language)
- [ ] URL structure supports language parameter for deep linking
- [ ] Performance remains <3s load time regardless of language
- [ ] Bundle size increase <20KB per additional language

---

## Risk Mitigation

**Primary Risk:** Translation quality varies, leading to incorrect agricultural advice in regional languages

**Mitigation:**
- All translations reviewed by native speaker agricultural experts
- Phased rollout (1 language at a time with 2-month validation period)
- Farmer feedback mechanism for reporting translation issues
- Parallel Hindi display option for verification

**Rollback Plan:**
- Language-specific feature flags allow disabling problematic languages
- Farmers always have option to switch to Hindi
- Database stores all language versions independently (no data loss)

---

## Definition of Done

- [ ] i18n framework fully integrated in frontend and backend
- [ ] Database supports 6 languages (Hindi + 5 regional)
- [ ] 160+ FAQs translated and verified for each language
- [ ] Voice input works for all 5 languages (>70% accuracy)
- [ ] TTS available for all languages with natural pronunciation
- [ ] Language selector works on all pages with <500ms switch time
- [ ] Offline caching prioritizes farmer's selected language
- [ ] Regional farmers rate language quality >4.5/5.0
- [ ] Translation workflow documented and tested
- [ ] No regression in Hindi functionality
- [ ] Bundle size increase <100KB total for all languages

---
