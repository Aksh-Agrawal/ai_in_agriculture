# Story 1.1: Village Partnership & Champion Recruitment

**Epic:** Epic 1 - WhatsApp Pilot - Zero-Cost MVP Validation
**Story ID:** AKM-1.1
**Priority:** Critical (Blocker for all other Epic 1 stories)
**Estimated Effort:** 3-5 days
**Sprint:** Pilot Sprint 0 (Pre-pilot preparation)
**Status:** Ready for Development

---

## User Story

**As a** Project Lead,
**I want to** secure commitment from an ideal pilot village with a village champion,
**So that** we have a receptive farmer community and local facilitator for the 2-week WhatsApp pilot.

---

## Business Value

**Why This Matters:**
- Village champion is critical success factor for pilot adoption
- Wrong village selection = pilot failure regardless of product quality
- Village context determines content relevance and farmer engagement
- Champion provides credibility and reduces farmer hesitation

**Success Impact:**
- Accelerates farmer onboarding (target: 100+ farmers in 2-3 days vs weeks)
- Increases engagement rate by 30-40% through trusted local promotion
- Provides cultural/linguistic context for content adaptation
- Validates product-market fit in real farming community

---

## Acceptance Criteria

### Functional Requirements

**AC1: Village Candidate Identification**
- [ ] GIVEN I need to find pilot villages
- [ ] WHEN I research candidate villages
- [ ] THEN I identify 3-5 villages meeting ALL criteria:
  - 100-150 farming households (verified via panchayat records or local inquiry)
  - Existing farmer cooperative or self-help group (organizational structure present)
  - 2G/3G mobile connectivity confirmed (test on-site or verify with locals)
  - Crop diversity (minimum 3 different crops grown in village)
  - WhatsApp adoption >70% among farming households (informal survey or estimate)
  - Geographic accessibility (reachable within 2 hours from base)

**AC2: Village Leader Commitment**
- [ ] GIVEN I have identified candidate villages
- [ ] WHEN I meet with village leaders (sarpanch/cooperative head)
- [ ] THEN I secure written or verbal commitment from 1 village including:
  - Permission to run 2-week pilot
  - Agreement to promote pilot in village meeting
  - Access to post promotional materials (posters, announcements)
  - Willingness to provide feedback post-pilot

**AC3: Village Champion Recruitment**
- [ ] GIVEN village leader has committed
- [ ] WHEN I identify and recruit village champion
- [ ] THEN champion meets ALL criteria:
  - Respected in community (verified via village leader recommendation)
  - Has smartphone with active WhatsApp account
  - Comfortable with basic smartphone operations (can send/receive messages, voice notes)
  - Available 8 AM - 8 PM daily for 2 weeks
  - Committed to:
    - Promoting pilot to farmers (minimum 2-3 village meetings or door-to-door)
    - Helping farmers join WhatsApp group
    - Facilitating questions from less tech-savvy farmers
    - Collecting informal feedback

**AC4: Village Profile Documentation**
- [ ] GIVEN village and champion are committed
- [ ] WHEN I document village profile
- [ ] THEN documentation includes:
  - Village name, district, state
  - Village demographics (households, farming families, avg farm size)
  - Primary crops grown and current season
  - Connectivity assessment (2G/3G/4G availability, signal strength)
  - Village champion profile (name, contact, role in community)
  - Pilot kickoff date scheduled
  - Village leader and champion contact details
  - Map/location pin for reference

---

## Technical Notes

### Prerequisites
- No technical prerequisites (non-technical story)
- Budget: ₹0 (travel costs only if needed)

### Tools Needed
- Smartphone for communication
- Google Maps for location/accessibility check
- Notebook or Google Doc for village profile documentation
- Camera for village photos (optional but recommended)

### Integration Points
- **None** - This is first story, no system integration
- Output feeds into Story 1.2 (content must match village crops/context)
- Output feeds into Story 1.3 (champion executes onboarding)

---

## Definition of Done

### Completion Checklist
- [ ] 1 village committed (confirmed via leader)
- [ ] 1 village champion recruited and trained
- [ ] Village meets ALL selection criteria
- [ ] Village profile documented with all required fields
- [ ] Pilot kickoff date scheduled (specific date, not "next week")
- [ ] Champion understands responsibilities and timeline
- [ ] Travel/logistics planned for pilot kickoff
- [ ] Risk assessment completed (see below)

### Documentation Requirements
- [ ] Village profile document created (Google Doc or Markdown file)
- [ ] Champion contact details saved in team accessible location
- [ ] Photos of village (optional but recommended for context)
- [ ] Signed commitment letter or email confirmation from village leader

### Quality Gates
- [ ] Village champion can demonstrate basic WhatsApp operations
- [ ] Village leader confirms farming community is receptive to pilot
- [ ] Connectivity tested on-site (successful WhatsApp message sent/received)
- [ ] Team lead approves village selection

---

## Dependencies

### Blockers (Must Complete First)
- None - This is the first story

### Blocked By This Story
- Story 1.2: FAQ Content (content must match village crops/region)
- Story 1.3: WhatsApp Group Setup (champion needed for onboarding)
- Story 1.4: Pilot Execution (village must be ready)

### External Dependencies
- Village leader availability for meeting
- Village champion availability for 2 weeks
- Weather/harvest season considerations (avoid peak harvest)

---

## Risks & Mitigation

### Risk 1: No Suitable Village Found
**Probability:** Low | **Impact:** Critical (blocks pilot)

**Mitigation:**
- Start with 3-5 candidate villages (not just 1)
- Expand search radius if needed
- Consider partnering with agricultural NGO for introductions
- Accept slightly relaxed criteria if core requirements met

**Rollback:** Delay pilot, expand search, or consider different region

---

### Risk 2: Village Champion Unavailable Mid-Pilot
**Probability:** Medium | **Impact:** High (reduces engagement)

**Mitigation:**
- Recruit backup champion (deputy) during selection
- Set clear expectations about 2-week commitment upfront
- Provide incentive (recognition, certificate, or nominal compensation)
- Project lead available to step in if champion unavailable

**Rollback:** Project lead takes over champion duties temporarily

---

### Risk 3: Village Leader Withdraws Support
**Probability:** Low | **Impact:** Critical

**Mitigation:**
- Get written/email confirmation (not just verbal)
- Explain pilot clearly (no cost, no obligation, helps farmers)
- Address concerns upfront (data privacy, time commitment)
- Build relationship with multiple village stakeholders (not just leader)

**Rollback:** Switch to backup village from candidate list

---

## Success Metrics

### Story-Level Metrics
- Village meets ≥80% of selection criteria (all critical criteria must be met)
- Champion confirms availability for full 2 weeks
- Village profile documentation completed within 5 days of story start
- Pilot kickoff scheduled within 7 days of village commitment

### Leading Indicators
- Multiple village candidates identified (reduces risk)
- Village leader enthusiastic (not just agreeable)
- Champion proactively suggests promotion ideas
- Other farmers express early interest

---

## Test Scenarios

### Scenario 1: Ideal Village Selection
**GIVEN** I have identified 3 candidate villages
**WHEN** I evaluate all 3
**THEN** at least 1 village meets ALL selection criteria
**AND** village leader and champion both commit
**AND** pilot can start within 7-10 days

### Scenario 2: Champion Training
**GIVEN** I have recruited a village champion
**WHEN** I brief the champion on responsibilities
**THEN** champion can:
- Explain pilot purpose to other farmers (tested via role-play)
- Send WhatsApp voice note and text message
- Add farmers to WhatsApp group (demonstrated)
- Understands 2-week time commitment

### Scenario 3: Village Profile Completeness
**GIVEN** I have documented village profile
**WHEN** team reviews documentation
**THEN** all required fields are filled
**AND** contact details are verified (test call/message sent)
**AND** pilot kickoff date is confirmed by all parties

---

## Implementation Notes

### Recommended Approach

**Day 1-2: Research & Outreach**
1. List 5-10 villages within 2-hour radius
2. Check mobile connectivity via online coverage maps
3. Contact village leaders via phone/existing contacts
4. Schedule in-person meetings with 3-5 most promising villages

**Day 3-4: Village Visits & Selection**
1. Visit candidate villages
2. Meet with village leaders (sarpanch, cooperative heads)
3. Present pilot concept (15-min pitch)
4. Assess farmer receptivity (informal conversations)
5. Check connectivity on-site (WhatsApp test)
6. Select 1 village

**Day 5: Champion Recruitment & Training**
1. Ask village leader for champion recommendation (2-3 names)
2. Interview candidates (15-20 min each)
3. Select champion based on criteria
4. Brief champion on responsibilities (30-45 min)
5. Test champion's WhatsApp skills
6. Schedule pilot kickoff meeting

### Pitch Template for Village Leaders

> "Namaste [Leader Name],
>
> We're testing a free agricultural knowledge service via WhatsApp for 2 weeks. Farmers can ask questions about crops, pests, government schemes - and get verified answers via voice message within 2 hours.
>
> We need 100 farmers from your village to test it. No cost. No obligation. Just 2 weeks.
>
> If it works, farmers get a valuable resource. If it doesn't, we learn what farmers really need.
>
> Can we try it in your village?"

### Champion Selection Criteria (Priority Order)

1. **Trust** - Respected by farmers (most important)
2. **Availability** - Can commit 2 weeks full-time
3. **Tech comfort** - Comfortable with WhatsApp
4. **Communication** - Can explain clearly in local dialect
5. **Motivation** - Genuinely wants to help farmers

**Ideal candidates:**
- Progressive farmers
- Cooperative staff members
- Agricultural extension volunteers
- Village youth with farming background

---

## Related Documents

- `docs/QUICK_START.md` - Day 1-3 action checklist
- `docs/PROJECT_EXECUTION_GUIDE.md` - Epic 1 execution plan
- `docs/brief.md` - Target user profiles (Primary User Segment section)
- `docs/prd/epic-1-whatsapp-pilot-zero-cost-mvp-validation.md` - Epic overview

---

## Notes & Learnings

### Post-Story Retrospective Questions
*Fill these in after story completion:*

1. How many villages did we evaluate before selecting one?
2. What was the primary reason farmers/leaders agreed to participate?
3. Any selection criteria we should add/remove for future?
4. Champion recruitment: What worked? What didn't?
5. Time taken: faster or slower than 5-day estimate?

---

**Story Created:** October 16, 2025
**Story Owner:** Product Owner (Sarah)
**Last Updated:** October 16, 2025
**Version:** 1.0
