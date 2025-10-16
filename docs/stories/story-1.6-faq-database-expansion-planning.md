# Story 1.6: FAQ Database Expansion Planning

**Epic:** Epic 1 - WhatsApp Pilot - Zero-Cost MVP Validation
**Story ID:** AKM-1.6
**Priority:** High (Feeds directly into Epic 2 content development)
**Estimated Effort:** 2-3 days
**Sprint:** Pilot Sprint 2 (Post-pilot planning)
**Status:** Ready for Development

---

## User Story

**As a** Content Lead,
**I want to** identify FAQ gaps from pilot and plan expansion to 200-500 Q&As,
**So that** Phase 1 web platform has comprehensive content coverage aligned with real farmer needs.

---

## Business Value

**Why This Matters:**
- **Data-driven content:** Expansion based on actual farmer questions (not assumptions)
- **Phase 1 readiness:** 200+ FAQs needed for Epic 2 launch (Story 2.3)
- **Prioritization clarity:** Know which content matters most (ROI on content creation)
- **Resource planning:** Understand effort required for content expansion

**Success Impact:**
- Phase 1 launches with relevant content (not generic FAQs)
- Content creation effort prioritized by farmer demand
- Reduces risk of Phase 1 content gaps
- Informs content creation hiring/partnerships (if needed)

---

## Acceptance Criteria

### AC1: Content Gap Analysis

**GIVEN** pilot data analyzed (Story 1.5 complete)
**WHEN** I review all unanswerable questions
**THEN:**
- [ ] **Content gaps categorized:**
  - Questions asked but NO existing FAQ matched: ___ questions
  - Categories of gaps:
    - Crop care gaps: ___ topics
    - Pest/disease gaps: ___ topics
    - Government scheme gaps: ___ topics
    - Weather/seasonal gaps: ___ topics
    - New categories discovered: ___ topics (list)

- [ ] **Gap severity assessed:**
  - **High priority gaps:** Asked 3+ times during pilot (immediate need)
  - **Medium priority gaps:** Asked 1-2 times (moderate demand)
  - **Low priority gaps:** Asked once (nice-to-have)
  - **Out of scope:** Questions not related to agriculture (note for redirect strategy)

- [ ] **Regional specificity noted:**
  - Village-specific topics (may not generalize): ___
  - Regional crops/pests (applicable to broader area): ___
  - Universal topics (applicable to all Indian farmers): ___

### AC2: Pilot Question Review

**GIVEN** top 20 most frequent questions identified (Story 1.5)
**WHEN** I analyze question patterns
**THEN:**
- [ ] **Coverage assessment:**
  - Top 20 questions already covered by 50 FAQs: ___ questions (___%)
  - Top 20 questions NOT covered: ___ questions (___%)
  - Implications: Are most popular topics already covered, or are gaps in high-demand areas?

- [ ] **Question depth analysis:**
  - Questions seeking basic info: ___ (FAQ sufficient)
  - Questions seeking detailed info: ___ (need comprehensive FAQ)
  - Questions seeking personalized advice: ___ (may need Phase 2 features like profiles)

- [ ] **Format preferences observed:**
  - Farmers satisfied with voice answers: ___% (from feedback)
  - Farmers requested visual aids (photos, diagrams): ___ requests
  - Farmers requested step-by-step guides: ___ requests
  - Implications for Phase 1 FAQ format

### AC3: Expansion Roadmap Creation

**GIVEN** gaps identified and pilot insights analyzed
**WHEN** I plan FAQ expansion to 200-500 Q&As
**THEN** roadmap includes:

**Phase 1 Immediate (200 FAQs for Epic 2 Launch):**
- [ ] **Category distribution target:**
  - Crop Care: 80 FAQs (40%)
  - Pest/Disease Management: 60 FAQs (30%)
  - Government Schemes: 40 FAQs (20%)
  - Weather/Seasonal: 20 FAQs (10%)
  - Total: 200 FAQs

- [ ] **Priority tiers:**
  - **Tier 1 (Weeks 5-7):** 50 existing + 50 new = 100 FAQs (launch minimum)
    - Focus: Fill high-priority gaps from pilot
    - Topics: Top 20 unanswered questions from pilot
  - **Tier 2 (Weeks 8-10):** 100 + 50 = 150 FAQs
    - Focus: Medium-priority gaps + regional coverage
  - **Tier 3 (Weeks 11-12):** 150 + 50 = 200 FAQs
    - Focus: Low-priority gaps + comprehensive coverage

- [ ] **Content sources identified:**
  - Agricultural university websites: [list sources]
  - Government agricultural portals: [list sources]
  - Expert consultations needed: [identify gaps requiring expert input]
  - Existing research papers/guides: [list references]

**Phase 1 Extended (300-500 FAQs for post-launch expansion):**
- [ ] **Expansion topics (Months 4-6):**
  - Niche crop varieties: ___ FAQs
  - Advanced pest management: ___ FAQs
  - Organic farming: ___ FAQs
  - Equipment/machinery: ___ FAQs
  - Market/business: ___ FAQs (may overlap with Epic 7)

### AC4: FAQ Database Expansion Roadmap Document

**GIVEN** all analysis and planning complete
**WHEN** I document roadmap
**THEN** document includes:

**Document Structure:**
- [ ] **Executive Summary:**
  - Pilot content insights (what we learned)
  - Gap analysis summary
  - Expansion targets (200 FAQs by Week 12)
  - Resource requirements (effort, experts, tools)

- [ ] **Section 1: Pilot Content Performance:**
  - 50 original FAQs: Usage breakdown (which FAQs used most)
  - Content gaps: Detailed list of unanswered questions
  - Farmer feedback on content quality

- [ ] **Section 2: Expansion Plan (50 → 200 FAQs):**
  - Priority tiers (Tier 1, 2, 3 with timelines)
  - Category distribution (how to reach 200)
  - Topic list for each tier (specific FAQ titles)

- [ ] **Section 3: Content Creation Process:**
  - Research methodology (how to find authoritative answers)
  - Verification standards (quality assurance)
  - Format guidelines (structure, length, language)
  - Review process (who validates content)

- [ ] **Section 4: Resource Requirements:**
  - Estimated effort: ___ hours for 150 new FAQs
  - Content team needs: ___ people (full-time / part-time)
  - Expert consultation: ___ subject matter experts needed
  - Tools/subscriptions: Any paid resources needed

- [ ] **Section 5: Quality Standards:**
  - Accuracy requirements (source verification)
  - Regional relevance checks (applicable to target geography)
  - Language clarity (readability for low-literacy farmers)
  - Format consistency (template compliance)

- [ ] **Appendices:**
  - Complete list of 150 new FAQ topics (Tiers 1-3)
  - Unanswered questions from pilot (raw data)
  - Pilot Top 20 questions reference

---

## Technical Notes

### Prerequisites
- Story 1.5 complete: Pilot data analyzed, gaps identified
- Access to pilot tracking data and analysis report

### Tools Needed
- **Planning:** Google Docs or Markdown for roadmap document
- **Organization:** Google Sheets for FAQ topic tracking (Tier 1/2/3 lists)
- **Research:** Internet access for content source identification

### Integration Points
- **Input ← Story 1.4:** Raw pilot questions (unanswered questions list)
- **Input ← Story 1.5:** Analysis report (top 20 questions, gaps)
- **Output → Story 2.3 (Epic 2):** FAQ expansion roadmap drives content creation
- **Output → Content team:** Roadmap becomes work plan for FAQ creation

---

## Definition of Done

### Completion Checklist
- [ ] Content gap analysis complete (AC1)
- [ ] Top 20 pilot questions reviewed (AC2)
- [ ] Expansion roadmap created (AC3)
- [ ] Roadmap document compiled (AC4)
- [ ] 150 new FAQ topics identified and prioritized (Tiers 1-3)
- [ ] Resource requirements estimated
- [ ] Document reviewed by team
- [ ] Roadmap approved for Epic 2 execution

### Documentation Requirements
- [ ] FAQ Database Expansion Roadmap (complete document)
- [ ] FAQ topic list (Google Sheet with 150 new topics, priorities, tiers)
- [ ] Content gap analysis (detailed breakdown)
- [ ] Resource plan (effort estimates, team needs)

### Quality Gates
- [ ] **Coverage:** 150 new topics identified = 200 total FAQs (target met)
- [ ] **Prioritization:** Tier 1 (50 FAQs) addresses ALL high-priority pilot gaps
- [ ] **Feasibility:** Resource plan is realistic for 8-week timeline (Weeks 5-12)
- [ ] **Alignment:** Expansion plan aligns with Phase 1 goals and farmer needs

---

## Dependencies

### Blockers (Must Complete First)
- **Story 1.4:** Pilot execution (source of unanswered questions)
- **Story 1.5:** Data analysis (gap identification, top 20 questions)

### Blocked By This Story
- **Story 2.3 (Epic 2):** FAQ content migration & expansion
- Content team hiring/partnerships (if needed)

### External Dependencies
- None (planning story, no external blockers)

---

## Risks & Mitigation

### Risk 1: Pilot Gaps Not Representative of Broader Farmer Needs
**Probability:** Medium | **Impact:** Medium (expansion plan misaligned)

**Mitigation:**
- Cross-reference pilot gaps with agricultural extension officer data (what farmers generally ask)
- Research common farmer questions from government helpline data (if accessible)
- Balance pilot-driven topics with anticipated general needs
- Accept: Pilot = 1 village, may not cover all India, but directionally correct

**Rollback:** Adjust expansion plan after Phase 1 launch based on broader usage data

---

### Risk 2: Underestimate Content Creation Effort
**Probability:** High | **Impact:** High (Phase 1 delayed)

**Mitigation:**
- Estimate 2-3 hours per FAQ (research + write + verify + format)
- 150 FAQs × 2.5 hours = 375 hours = ~9-10 weeks for 1 person
- Plan for 2 content creators OR start content creation ASAP (parallel with Epic 2 dev)
- Prioritize ruthlessly: Tier 1 (50 FAQs) is MUST-HAVE, Tier 2-3 nice-to-have

**Rollback:** Launch Phase 1 with 100-150 FAQs (not full 200) if timeline tight

---

### Risk 3: Content Quality Degrades with Speed
**Probability:** Medium | **Impact:** High (farmer trust damaged)

**Mitigation:**
- Define clear quality standards (AC4, Section 5)
- Implement review process (Content Lead + Agricultural Expert)
- Don't sacrifice accuracy for quantity
- Better to have 150 high-quality FAQs than 200 mediocre ones

**Rollback:** Slow down content creation, delay Phase 1 launch if needed for quality

---

### Risk 4: Difficulty Finding Authoritative Sources
**Probability:** Low | **Impact:** Medium (delays content creation)

**Mitigation:**
- Identify 5-10 go-to authoritative sources upfront (ICAR, state agri universities)
- Establish relationships with agricultural extension officers (subject matter experts)
- Budget for expert consultation if needed (₹5,000-10,000 for 10-15 hours)
- Acceptable: Some FAQs may have "contact local agri officer" as part of answer

**Rollback:** Partner with agricultural university for content creation support

---

## Success Metrics

### Story-Level Metrics
- Roadmap document completed within 3 days
- 150 new FAQ topics identified (Tiers 1-3)
- Resource requirements estimated (hours, team size)
- Document approved by team (ready for Epic 2 execution)

### Expansion Plan Quality Metrics
- **Coverage:** Tier 1 (50 FAQs) addresses 100% of high-priority pilot gaps
- **Balance:** Category distribution (40/30/20/10) maintained in expansion
- **Feasibility:** Resource plan realistic for 8-week Epic 2 timeline
- **Clarity:** Each FAQ topic clearly defined (not vague)

### Epic 2 Readiness
- Content team knows EXACTLY what to create (no ambiguity)
- Priorities clear (Tier 1 first, then 2, then 3)
- Quality standards defined (everyone aligned on "good FAQ")
- Timeline realistic (can launch Epic 2 with confidence)

---

## Test Scenarios

### Scenario 1: High-Priority Gap Identification
**GIVEN** pilot had 10 unanswerable questions asked 3+ times each
**WHEN** I analyze gaps
**THEN** all 10 topics included in Tier 1 (50 FAQs for launch)
**AND** researched authoritative sources identified for each
**AND** estimated effort calculated

### Scenario 2: Category Balance Maintained
**GIVEN** pilot revealed 60% questions were pest-related (vs 30% planned)
**WHEN** I plan expansion
**THEN** pest FAQ allocation increased to 40-45% (not rigidly 30%)
**AND** rationale documented (pilot demand justifies rebalancing)
**AND** crop care reduced proportionally (still well-covered)

### Scenario 3: Resource Planning Realistic
**GIVEN** 150 new FAQs needed in 8 weeks
**WHEN** I estimate effort
**THEN** calculation: 150 × 2.5 hours = 375 hours
**AND** 375 hours / 8 weeks = 47 hours/week = ~1.2 FTE needed
**AND** recommendation: 2 part-time content creators (25 hours/week each) OR 1 full-time + volunteers
**AND** timeline adjusted if resources not available

### Scenario 4: Quality Standards Defined
**GIVEN** roadmap document complete
**WHEN** content creator reviews quality standards section
**THEN** creator understands:
- What authoritative sources to use
- How to structure FAQ (format template)
- What verification process to follow
- When to escalate (complex topics needing expert)
- How to write for low-literacy audience

---

## Implementation Notes

### Recommended Approach

**Day 1: Gap Analysis**
1. Review Story 1.5 pilot report (unanswered questions list)
2. Categorize all gaps (crop, pest, scheme, weather, other)
3. Prioritize by frequency (high/medium/low)
4. Note regional vs universal topics

**Day 2: Expansion Planning**
1. Calculate target: 50 existing + 150 new = 200 total
2. Distribute 150 across categories (maintain balance)
3. Create 3 tiers (Tier 1: 50, Tier 2: 50, Tier 3: 50)
4. Assign pilot gaps to Tier 1
5. Fill Tier 2-3 with anticipated needs (research-driven)

**Day 3: Documentation & Resource Planning**
1. Write roadmap document (use AC4 structure)
2. Create FAQ topic tracking sheet (150 topics with tiers)
3. Estimate effort (2-3 hours per FAQ)
4. Identify resource needs (team size, experts, budget)
5. Review with team and finalize

### FAQ Topic Tracking Sheet Template

**Columns:**
- FAQ ID (101-250, continuing from original 50)
- Tier (1, 2, or 3)
- Category (Crop, Pest, Scheme, Weather)
- Topic Title (e.g., "How to control whitefly on cotton?")
- Priority (High, Medium, Low)
- Source of Need (Pilot gap, Anticipated, Research)
- Status (Not started, In progress, Drafted, Verified, Published)
- Assigned To (Content creator name)
- Est. Hours (2-3)
- Target Date (Based on tier timeline)

**Example Rows:**
| FAQ ID | Tier | Category | Topic | Priority | Source | Status | Assigned | Est. Hours | Target |
|--------|------|----------|-------|----------|--------|--------|----------|------------|--------|
| 051 | 1 | Pest | Whitefly control on cotton | High | Pilot gap (asked 5x) | Not started | [Name] | 2.5 | Week 6 |
| 052 | 1 | Scheme | PM-Fasal Bima Yojana eligibility | High | Pilot gap (asked 4x) | Not started | [Name] | 3 | Week 6 |
| 053 | 1 | Crop | Drip irrigation for tomatoes | Medium | Pilot gap (asked 2x) | Not started | [Name] | 2 | Week 7 |

### Content Creation Process Workflow

**For Each FAQ (2-3 hour process):**

**Step 1: Research (45-60 min)**
- Identify 2 authoritative sources
- Read and understand topic
- Note key points and recommendations

**Step 2: Drafting (30-45 min)**
- Write answer (150-225 words)
- Include source attribution
- Make language simple (Hemingway Editor tool helpful)
- Add actionable steps

**Step 3: Verification (15-30 min)**
- Cross-check facts with 2nd source
- Verify regional applicability
- Check for potential harm (safety review)
- Agricultural expert review (for Tier 1 FAQs)

**Step 4: Formatting (15-20 min)**
- Apply FAQ template
- Add metadata (category, tags, region)
- Upload to database (Epic 2, Story 2.2)
- Mark as "Verified" in tracking sheet

### Effort Estimation Guidelines

**Conservative (use for planning):**
- Simple FAQ (fertilizer application): 2 hours
- Moderate FAQ (pest treatment options): 2.5 hours
- Complex FAQ (government scheme eligibility): 3 hours
- Average: 2.5 hours per FAQ

**Team Size Calculations:**
- 150 FAQs × 2.5 hours = 375 hours total
- 8 weeks × 40 hours/week = 320 hours (1 FTE)
- Need: 1.2 FTE = 2 part-time (20-25 hours/week) OR 1 full-time + volunteer support

**Realistic Timeline:**
- Tier 1 (50 FAQs): Weeks 5-7 (125 hours = 3 weeks × 40 hours)
- Tier 2 (50 FAQs): Weeks 8-10 (125 hours)
- Tier 3 (50 FAQs): Weeks 11-12 (125 hours)

---

## Related Documents

- `docs/PROJECT_EXECUTION_GUIDE.md` - Phase 1 content planning
- `docs/prd/epic-2-web-platform-mvp.md` - Story 2.3 (FAQ expansion execution)
- `docs/prd/requirements.md` - FR2 (FAQ database requirements)
- Story 1.4 (input: unanswered questions)
- Story 1.5 (input: pilot analysis, top 20 questions)
- Story 2.2 (Epic 2) - Database schema for 200+ FAQs
- Story 2.3 (Epic 2) - Content migration & expansion execution

---

## Content Gap Examples (from Pilot)

### Example High-Priority Gaps (Tier 1)

**From Crop Care:**
1. "How to install drip irrigation for tomatoes?" (Asked 5 times)
2. "Best organic fertilizer for leafy vegetables?" (Asked 4 times)
3. "When to harvest wheat for best quality?" (Asked 3 times)

**From Pest Management:**
1. "How to control whitefly on cotton without chemicals?" (Asked 5 times)
2. "Identify and treat root rot in chili plants" (Asked 4 times)
3. "Prevent fruit fly damage in mango" (Asked 3 times)

**From Government Schemes:**
1. "PM-Fasal Bima Yojana enrollment process" (Asked 6 times)
2. "KCC (Kisan Credit Card) eligibility for small farmers" (Asked 3 times)

**From Weather/Seasonal:**
1. "Pre-monsoon preparation for paddy fields" (Asked 4 times)

---

## Notes & Learnings

### Post-Story Retrospective Questions
*Fill these in after roadmap completion:*

1. **Gap analysis:** How many high-priority gaps identified? More or less than expected?
2. **Pilot coverage:** Was 50 FAQs too few/many/just right for pilot scope?
3. **Expansion scope:** Is 200 FAQs realistic for 8 weeks? Should it be 150 or 250?
4. **Resource planning:** Actual hours per FAQ (track in Epic 2, update estimates)
5. **Topic identification:** Any difficulty defining 150 new topics, or too easy?
6. **Content sources:** Were authoritative sources readily available?
7. **Prioritization:** Did Tier 1 truly reflect highest farmer needs?
8. **Team feedback:** How did content team react to roadmap? Clear enough?
9. **Epic 2 readiness:** Looking back, was this planning sufficient for smooth Epic 2 execution?

---

**Story Created:** October 16, 2025
**Story Owner:** Product Owner (Sarah)
**Last Updated:** October 16, 2025
**Version:** 1.0
