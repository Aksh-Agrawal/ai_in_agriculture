# Epic 1: WhatsApp Pilot - Zero-Cost MVP Validation

## Epic Overview

**Epic ID:** EPIC-1
**Epic Name:** WhatsApp Pilot - Zero-Cost MVP Validation
**Epic Owner:** Product Manager John
**Status:** Ready for Execution
**Priority:** Critical (Phase 0)
**Timeline:** Weeks 1-4 (2 weeks prep, 2 weeks pilot execution)

---

## Epic Goal

Execute a 2-week WhatsApp-based pilot with 100+ farmers in one village to validate demand for trusted agricultural information before investing in custom technology. Collect comprehensive usage data to inform Phase 1 technical and UX decisions.

**Success Criteria:**
- 100+ farmers onboarded to WhatsApp group
- 85%+ engagement rate (farmers asking at least 1 question)
- <2 hour average response time for 85%+ of questions
- 70%+ satisfaction rate (thumbs up feedback)
- Data-driven Go/No-Go decision for Phase 1 web platform

---

## Value Delivered

### Business Value
- **Zero-cost validation:** Proves farmer demand without custom technology investment
- **Risk mitigation:** Validates problem-solution fit before committing ₹500-2,000/month infrastructure costs
- **Content validation:** Tests FAQ coverage and identifies gaps for Phase 1 expansion
- **Market insights:** Real usage patterns inform web platform UX/technical decisions

### User Value
- **Immediate access:** Farmers get trusted agricultural answers via familiar WhatsApp interface
- **Voice-first:** Pre-recorded voice messages in local dialect address literacy barriers
- **Fast responses:** <2 hour response time vs days/weeks from traditional extension services
- **Trusted sources:** Every answer verified by agricultural experts with source attribution

### Technical/Strategic Value
- **Baseline metrics:** Establishes query volume, topic distribution, and satisfaction benchmarks
- **FAQ prioritization:** Identifies top 20 most frequent questions for web platform launch
- **Voice validation:** Tests effectiveness of voice-based answers for low-literacy users
- **Community building:** Creates early adopter base for Phase 1 web platform launch

---

## Existing System Context

**Current State:**
- No existing technical system (greenfield for this epic)
- Farmers rely on fragmented sources: government portals, YouTube, WhatsApp groups with conflicting advice
- No centralized, trusted source for verified agricultural information
- Extension services are slow (days/weeks response time) and limited reach

**Integration Points:**
- None (this is Phase 0 - manual process only)
- Outputs feed into Epic 2 (FAQ database, usage patterns, content gaps)

**Technology Stack:**
- WhatsApp Business (free)
- Manual response management by Project Lead
- Spreadsheet/simple database for question tracking and analytics
- Voice recording tools for FAQ compilation

---

## Epic Description

### What's Being Built

A manual, WhatsApp-based pilot program that simulates the future web platform's core value proposition: fast, trusted agricultural answers. The pilot validates demand and collects data before building custom technology.

**Key Components:**

1. **Village Partnership**
   - Identify and recruit 1 ideal pilot village (100-150 farming households)
   - Secure village champion to facilitate farmer onboarding and promotion
   - Document village profile and agricultural context

2. **FAQ Content Library**
   - Compile 50 verified agricultural Q&As covering pilot village's primary needs
   - Record voice messages in Hindi/local dialect (60-90 seconds each)
   - Document source attribution for trust building
   - Create index mapping question phrasings to voice message files

3. **WhatsApp Group Setup**
   - Create AKM WhatsApp group with Project Lead and village champion as admins
   - Design QR code poster in local language for easy joining
   - Onboard minimum 100 farmers through village meetings and word-of-mouth

4. **Pilot Execution (14 days)**
   - Monitor WhatsApp group 8 AM - 8 PM daily
   - Respond to farmer questions with relevant pre-recorded voice messages
   - Track all questions: timestamp, category, response file, response time
   - Collect feedback (thumbs up/down) after each answer

5. **Data Analysis & Reporting**
   - Calculate pilot metrics: farmers, engagement, questions, satisfaction, response times
   - Categorize questions by topic and identify top 20 most frequent
   - Conduct 10-15 exit interviews with farmers
   - Compile "Pilot Success Report" with Go/No-Go recommendation

6. **FAQ Expansion Planning**
   - Identify content gaps from pilot questions
   - Prioritize new FAQ topics by frequency and farmer importance
   - Create expansion roadmap targeting 200-500 total Q&As for web platform

### How It Integrates

**Inputs:**
- Agricultural expert knowledge and verified sources (universities, government docs)
- Village champion local knowledge and farmer connections
- Team expertise in agricultural extension and content creation

**Outputs:**
- 50 verified FAQ voice messages → migrate to Epic 2 web platform FAQ database
- Usage data (query topics, volumes, patterns) → inform Epic 2 UX and technical design
- Content gaps analysis → drive Epic 2 FAQ expansion to 200-500 Q&As
- Farmer feedback → validate voice interface effectiveness for Epic 2
- Success metrics → justify Phase 1 investment or pivot strategy

**Dependencies:**
- Village partnership and champion recruitment (prerequisite)
- Agricultural expert availability for FAQ verification
- Project Lead availability for daily monitoring (8 AM - 8 PM, 14 days)

---

## Stories

### Story 1.1: Village Partnership & Champion Recruitment

**As a** Project Lead,
**I want to** secure commitment from an ideal pilot village with a village champion,
**so that** we have a receptive farmer community and local facilitator for the 2-week WhatsApp pilot.

**Acceptance Criteria:**

1. Identify 1 village meeting criteria:
   - 100-150 farming households
   - Existing cooperative or farmer group structure
   - 2G/3G connectivity available
   - Crop diversity (wheat, rice, vegetables, etc.)
   - WhatsApp adoption >70% among farmers
2. Secure commitment from village sarpanch/cooperative leader for pilot participation
3. Recruit 1 village champion who commits to:
   - Promoting WhatsApp group in village
   - Facilitating farmer onboarding
   - Acting as liaison between farmers and project team
4. Document village profile: location, crops, demographics, agricultural challenges
5. Schedule pilot kickoff date and village meeting

**Story Points:** 5
**Priority:** Critical (Blocker for all other stories)

---

### Story 1.2: FAQ Content Compilation & Voice Recording

**As a** Content Lead,
**I want to** compile and record 50 verified agricultural Q&As as voice messages in local dialect,
**so that** farmers receive fast, trusted answers during the WhatsApp pilot.

**Acceptance Criteria:**

1. Compile 50 Q&As covering pilot village's primary needs:
   - Crop Care: 20 Q&As (wheat, rice, vegetables specific to region)
   - Pest/Disease Management: 15 Q&As (common pests/diseases)
   - Government Schemes: 10 Q&As (PM-KISAN, crop insurance, subsidies)
   - Weather/Seasonal: 5 Q&As (monsoon, sowing/harvesting timing)
2. Verify each answer with authoritative source (agricultural university, government documentation, expert review)
3. Document source attribution for every FAQ (e.g., "Verified by: ICAR", "Source: State Agriculture Dept")
4. Record 50 clear voice messages in Hindi/local dialect:
   - Duration: 60-90 seconds each
   - Clear audio quality (no background noise)
   - Natural, conversational tone (like trusted extension officer)
   - Actionable next steps included
5. Create index spreadsheet mapping common question phrasings to voice message files
6. Test voice messages with 2-3 farmers for comprehension and clarity

**Story Points:** 8
**Priority:** Critical (Blocker for Story 1.4)

---

### Story 1.3: WhatsApp Group Setup & Farmer Onboarding

**As a** Project Lead,
**I want to** create AKM WhatsApp group and onboard 100+ farmers,
**so that** farmers can start asking agricultural questions during the pilot.

**Acceptance Criteria:**

1. Create WhatsApp group:
   - Name: "AKM Agri Knowledge Mentor - [Village Name]"
   - Admins: Project Lead + village champion
   - Group description: Purpose, how to ask questions, response timing expectations
2. Design QR code poster in local language:
   - Clear instructions: "Scan to join AKM for farming answers"
   - Visual icons for low-literacy users
   - Village champion contact for help joining
3. Post QR code posters at 3-5 high-traffic village locations:
   - Cooperative office
   - Village square/market
   - Temple/community center
4. Village champion conducts 2-3 village meetings explaining pilot:
   - What AKM offers (fast, trusted farming answers)
   - How to ask questions (text or voice in WhatsApp)
   - Pilot duration (2 weeks)
   - Privacy assurance (no personal data shared)
5. Onboard minimum 100 farmers to WhatsApp group
6. Send welcome message with pilot details:
   - How to ask questions (just send your question!)
   - Response time expectation (<2 hours, 8 AM - 8 PM)
   - Example questions to get started
   - Pin welcome message to top of group

**Story Points:** 5
**Priority:** Critical (Blocker for Story 1.4)

---

### Story 1.4: Pilot Execution & Daily Response Management

**As a** Project Lead,
**I want to** manually respond to farmer questions with pre-recorded voice messages for 2 weeks,
**so that** farmers receive verified answers and we collect usage data.

**Acceptance Criteria:**

1. Monitor WhatsApp group 8 AM - 8 PM daily for 14 consecutive days
2. Respond to each farmer question:
   - Match question to relevant FAQ voice message (use index from Story 1.2)
   - Send voice message response within 2 hours
   - Include text summary if voice message is long
   - Add source attribution (e.g., "Verified by ICAR")
3. Track all questions in spreadsheet:
   - Timestamp (date/time received)
   - Farmer ID (anonymized)
   - Question text
   - Category (Crop Care, Pest/Disease, Schemes, Weather)
   - Response file used
   - Response time (minutes from question to answer)
4. Request feedback after each answer:
   - Simple thumbs up/down
   - Optional: "Did this help? Please reply 👍 or 👎"
5. Handle edge cases:
   - Questions not covered by 50 FAQs: Respond "Great question! We'll research and get back to you by [time]"
   - Off-topic questions: Politely redirect to agricultural topics
   - Urgent questions: Prioritize and respond within 30 minutes
6. Maintain <2 hour average response time for 85%+ of questions
7. Daily end-of-day summary: questions received, responses sent, average response time

**Story Points:** 13 (highest effort - 14 days of daily monitoring)
**Priority:** Critical (Core pilot activity)

---

### Story 1.5: Pilot Data Analysis & Success Metrics Report

**As a** Project Lead,
**I want to** analyze pilot usage data and compile success metrics report,
**so that** we can make data-driven decision about proceeding to Phase 1.

**Acceptance Criteria:**

1. Calculate pilot metrics:
   - Total farmers onboarded
   - Engagement rate (% farmers who asked ≥1 question)
   - Total questions asked
   - Questions per farmer (average, median, max)
   - Average response time
   - Satisfaction rate (% thumbs up vs thumbs down)
   - Return user rate (% farmers who asked multiple questions)
2. Categorize all questions by topic:
   - Crop Care: X questions (Y%)
   - Pest/Disease: X questions (Y%)
   - Government Schemes: X questions (Y%)
   - Weather/Seasonal: X questions (Y%)
   - Other/Uncategorized: X questions (Y%)
3. Identify top 20 most frequent questions (informs Phase 1 FAQ prioritization)
4. Analyze questions NOT covered by initial 50 FAQs:
   - Count and categorize uncovered topics
   - Identify systematic gaps (e.g., missing crop types, missing government schemes)
5. Conduct 10-15 exit interviews with farmers (mix of active and inactive users):
   - What did you like most?
   - What could be improved?
   - Would you use a mobile app/website version?
   - Would you recommend to other farmers?
   - What other features would help you?
6. Compile "Pilot Success Report" including:
   - Executive summary (one page)
   - Metrics dashboard (visual charts)
   - Key findings and insights
   - Farmer testimonials/quotes
   - Content gaps analysis
   - Go/No-Go recommendation for Phase 1
   - Risk assessment and mitigation for Phase 1
7. Present report to stakeholders for Phase 1 decision

**Story Points:** 8
**Priority:** Critical (Gates Phase 1 investment decision)

---

### Story 1.6: FAQ Database Expansion Planning

**As a** Content Lead,
**I want to** identify FAQ gaps and plan expansion to 200-500 Q&As,
**so that** Phase 1 web platform has comprehensive content coverage.

**Acceptance Criteria:**

1. Review pilot questions and identify topics not covered by initial 50 FAQs:
   - New crop types requested (e.g., sugarcane, pulses, horticulture)
   - New pest/disease issues
   - Government scheme questions not covered
   - Seasonal/weather questions beyond initial scope
   - Equipment/machinery questions
   - Market price/selling questions
2. Prioritize new FAQ topics by:
   - Frequency (how many farmers asked)
   - Importance (impact on farmer income/crop success)
   - Urgency (time-sensitive topics)
   - Feasibility (availability of verified sources)
3. Create expansion plan targeting 200-500 total Q&As:
   - Category breakdown (X Q&As per category)
   - Timeline for content creation (phased approach)
   - Source identification (which universities/experts to consult)
   - Translation needs (if expanding to regional languages)
4. Document "FAQ Database Expansion Roadmap" including:
   - Target FAQ count by category
   - Content creation timeline
   - Verification process and sources
   - Quality standards (accuracy, actionability, language level)
   - Content maintenance plan (updates, deprecation)
5. Identify 5-10 agricultural experts/partners for ongoing content verification
6. Estimate effort and resources needed for Epic 2 FAQ expansion (Story 2.3)

**Story Points:** 5
**Priority:** High (Enables Epic 2 Story 2.3)

---

## Compatibility Requirements

**Not Applicable** - This is Phase 0 with no existing technical system. However, outputs must be compatible with Epic 2 requirements:

- [ ] FAQ content structure compatible with PostgreSQL database schema (Epic 2 Story 2.2)
- [ ] Question categorization aligns with icon-based navigation categories (Epic 2 Story 2.4)
- [ ] Voice messages demonstrate effectiveness for future text-to-speech feature (Epic 2 Story 2.8)
- [ ] Usage data format allows migration to analytics system (Epic 2 Story 2.11)

---

## Risk Mitigation

### Primary Risks

**Risk 1: Low farmer engagement (<50% farmers ask questions)**

**Mitigation:**
- Village champion actively promotes group and encourages questions
- Send daily "Question of the Day" to stimulate engagement
- Conduct mid-pilot village meeting to address concerns and re-promote
- Offer small incentive (e.g., free agricultural pamphlet) for active participants

**Rollback Plan:** If engagement <30% by day 7, extend pilot 1 week and intensify promotion

---

**Risk 2: Response time >2 hours due to volume or complexity**

**Mitigation:**
- Project Lead dedicates full-time availability 8 AM - 8 PM during pilot
- Backup team member trained on FAQ index for coverage
- Pre-record 50 FAQs covers 80%+ expected questions (based on similar programs)
- Template response for uncovered questions: "Researching - will respond by [time]"

**Rollback Plan:** If sustained >3 hour response time, limit group size or add 2nd responder

---

**Risk 3: FAQ content gaps - 50 Q&As insufficient (<70% coverage)**

**Mitigation:**
- Story 1.2 FAQ selection based on regional agricultural patterns and common issues
- Village champion pre-pilot consultation to identify top farmer concerns
- Rapid content creation during pilot for high-frequency uncovered questions
- Story 1.6 captures all gaps for Phase 1 expansion

**Rollback Plan:** If coverage <50%, pause pilot at day 7, create 25 additional FAQs, resume

---

**Risk 4: Village champion disengagement or unavailability**

**Mitigation:**
- Recruit champion with strong incentive alignment (farmer leader, cooperative member)
- Provide small stipend or recognition (certificate, public acknowledgment)
- Weekly check-ins with champion to maintain engagement
- Identify backup champion during Story 1.1

**Rollback Plan:** If champion unavailable, Project Lead assumes onboarding role directly

---

**Risk 5: WhatsApp group becomes unmanageable (spam, off-topic, conflicts)**

**Mitigation:**
- Clear group rules in welcome message (agricultural questions only)
- Admin controls to remove disruptive members
- Village champion co-admin to moderate culturally sensitive issues
- Quick response policy to discourage spam (answer real questions fast)

**Rollback Plan:** If unmanageable, close group, create new group with vetted members only

---

## Definition of Done

- [ ] All 6 stories completed with acceptance criteria met
- [ ] 100+ farmers successfully onboarded to WhatsApp group
- [ ] 14-day pilot executed with <2 hour average response time for 85%+ questions
- [ ] Minimum 85% engagement rate (farmers asking at least 1 question)
- [ ] 70%+ satisfaction rate (thumbs up feedback)
- [ ] Pilot Success Report completed with data-driven Go/No-Go recommendation
- [ ] FAQ Database Expansion Roadmap documented for Epic 2
- [ ] Exit interviews conducted (10-15 farmers)
- [ ] Top 20 most frequent questions identified and prioritized
- [ ] Stakeholder presentation delivered and Phase 1 decision made

---

## Success Metrics

### Quantitative Metrics

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Farmers Onboarded | ≥100 | ___ | ___ |
| Engagement Rate | ≥85% | ___% | ___ |
| Total Questions Asked | ≥200 | ___ | ___ |
| Average Response Time | <2 hours | ___ hours | ___ |
| Response Time SLA (85%+) | <2 hours | ___% | ___ |
| Satisfaction Rate | ≥70% | ___% | ___ |
| Return User Rate | ≥60% | ___% | ___ |
| FAQ Coverage Rate | ≥70% | ___% | ___ |

### Qualitative Metrics

- [ ] Farmer testimonials demonstrate trust in verified answers
- [ ] Exit interviews show strong demand for mobile/web version
- [ ] Voice messages validated as effective for low-literacy users
- [ ] Village champion reports positive community reception
- [ ] Content gaps identified and addressable in Phase 1
- [ ] No major technical/operational blockers identified for web platform

### Go/No-Go Decision Criteria

**GO to Phase 1 if:**
- Engagement rate ≥70% (farmers actively asking questions)
- Satisfaction rate ≥60% (majority find answers helpful)
- FAQ coverage ≥60% (content model validates)
- Exit interviews show ≥80% would use web/app version
- No fundamental problem-solution misfit identified

**PIVOT if:**
- Engagement <40% (low demand signal)
- Satisfaction <40% (answers not meeting needs)
- FAQ coverage <40% (content model doesn't scale)
- Farmers prefer different solution (e.g., SMS, phone calls over digital)

---

## Dependencies

### Prerequisites (must complete before starting)

- [ ] Village identified and partnership secured (Story 1.1)
- [ ] 50 FAQ voice messages recorded and verified (Story 1.2)
- [ ] 100+ farmers onboarded to WhatsApp group (Story 1.3)

### External Dependencies

- Agricultural experts available for FAQ verification (Story 1.2)
- Village champion availability and commitment (Stories 1.1, 1.3, 1.4)
- Farmers' WhatsApp adoption and smartphone access (Story 1.3)
- Project Lead full-time availability for 14-day pilot (Story 1.4)

### Outputs Required by Other Epics

**For Epic 2: Web Platform MVP**
- 50 verified FAQs → migrate to FAQ database (Story 2.2)
- Usage patterns → inform UX design (Stories 2.4-2.8)
- Top 20 frequent questions → prioritize FAQ expansion (Story 2.3)
- FAQ expansion roadmap → guide content creation (Story 2.3)
- Voice effectiveness data → validate text-to-speech feature (Story 2.8)

**For Epic 3: Image Recognition**
- Disease/pest question frequency → prioritize treatment database (Story 3.4)
- Farmer feedback on diagnostic challenges → validate image recognition value

---

## Timeline & Sequencing

### Week 1-2: Preparation Phase
- **Days 1-3:** Story 1.1 - Village Partnership & Champion Recruitment
- **Days 4-10:** Story 1.2 - FAQ Content Compilation & Voice Recording (parallel work)
- **Days 8-14:** Story 1.3 - WhatsApp Group Setup & Farmer Onboarding (after champion recruited)

### Week 3-4: Pilot Execution Phase
- **Days 15-28:** Story 1.4 - Pilot Execution & Daily Response Management (14 consecutive days)

### Week 5: Analysis & Planning Phase
- **Days 29-32:** Story 1.5 - Pilot Data Analysis & Success Metrics Report
- **Days 31-35:** Story 1.6 - FAQ Database Expansion Planning (can start during analysis)

**Total Duration:** 5 weeks (35 days)

**Critical Path:** Story 1.1 → Story 1.2 → Story 1.3 → Story 1.4 → Story 1.5 → Story 1.6

---

## Team & Roles

| Role | Responsibilities | Time Commitment |
|------|------------------|-----------------|
| **Project Lead** | Overall epic ownership, daily WhatsApp monitoring, response management, data tracking | Full-time (Weeks 3-4), Part-time (Weeks 1-2, 5) |
| **Content Lead** | FAQ compilation, voice recording, source verification, expansion planning | Full-time (Weeks 1-2), Part-time (Week 5) |
| **Village Champion** | Farmer recruitment, onboarding facilitation, community liaison, group moderation | Part-time (10-15 hours/week, Weeks 2-4) |
| **Agricultural Experts** | FAQ verification, content review, exit interview support | Consultation basis (5-10 hours total) |

---

## Budget & Resources

### Costs

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Village Champion Stipend | ₹5,000 | 4 weeks @ ₹1,250/week |
| QR Code Posters (5 posters) | ₹500 | Printing and lamination |
| Voice Recording Equipment | ₹2,000 | Microphone and audio editing software (one-time) |
| WhatsApp Business Account | ₹0 | Free tier |
| Data/Internet (Project Lead) | ₹500 | Mobile data for 4 weeks |
| Farmer Exit Interview Incentives | ₹1,500 | Small tokens for 15 farmers (₹100 each) |
| **Total Epic 1 Budget** | **₹9,500** | ~$115 USD |

### Resources

- Smartphones with WhatsApp (Project Lead, Village Champion, Farmers) - assumed existing
- Spreadsheet software for tracking (Google Sheets) - free
- Voice recording and editing software (Audacity or mobile apps) - free

---

## Handoff to Next Phase

### Story Manager Handoff

Upon Epic 1 completion, provide the following to **Epic 2 Story Manager**:

**Content Deliverables:**
1. 50 verified FAQ voice messages + transcripts
2. FAQ Database Expansion Roadmap (200-500 target Q&As)
3. Top 20 most frequent questions (prioritization for Epic 2 Story 2.3)
4. Question categorization mapping (aligns with Epic 2 icon navigation)

**Data Deliverables:**
1. Pilot Success Report with usage metrics
2. Farmer exit interview insights (inform UX design)
3. Voice message effectiveness data (validate text-to-speech)
4. Response time analysis (inform performance targets)

**Critical Requirements for Epic 2:**
- FAQ database schema must accommodate categories validated in pilot
- Icon-based navigation must match question topic distribution
- Text-to-speech feature must replicate voice message clarity
- Performance targets based on <2 hour response time expectation set in pilot

---

## Notes & Learnings

### Key Assumptions
- 70%+ farmers in target village have WhatsApp-capable smartphones
- Village champion can dedicate 10-15 hours/week to pilot
- Agricultural experts available for FAQ verification within 2-week timeline
- Hindi/regional language voice messages comprehensible to target farmers

### Open Questions
- Should we test multiple villages for geographic/crop diversity? (Decision: No - focus on depth over breadth for MVP validation)
- What if farmers prefer text over voice answers? (Mitigation: Track preference in pilot, offer both in Epic 2)
- How to handle urgent/emergency questions (pest outbreak, disease)? (Mitigation: Prioritize urgent questions, <30 min response time)

### Continuous Improvement
- Daily retrospectives during Story 1.4 to identify quick improvements
- Mid-pilot survey (day 7) to course-correct if needed
- Document all learnings for Epic 2 and future village expansions

---

**Epic Status:** Ready for Execution
**Next Action:** Begin Story 1.1 - Village Partnership & Champion Recruitment
**Epic Owner Approval:** _________________ Date: _________

