# Story 1.4: Pilot Execution & Daily Response Management

**Epic:** Epic 1 - WhatsApp Pilot - Zero-Cost MVP Validation
**Story ID:** AKM-1.4
**Priority:** Critical (Core pilot activity)
**Estimated Effort:** 14 days (2 weeks full-time monitoring)
**Sprint:** Pilot Sprint 1 (Pilot execution)
**Status:** Ready for Development

---

## User Story

**As a** Project Lead,
**I want to** manually respond to farmer questions with pre-recorded voice messages for 2 weeks,
**So that** farmers receive verified answers and we collect comprehensive usage data to inform Phase 1 decisions.

---

## Business Value

**Why This Matters:**
- This IS the pilot - validates entire business model
- Response quality and speed determine farmer trust and retention
- Usage data drives ALL Phase 1 product decisions (features, content, UX)
- Farmer feedback reveals product-market fit or misfit

**Success Impact:**
- Validates demand: Do farmers actually use agricultural Q&A service?
- Validates content coverage: Do our 50 FAQs cover farmer needs?
- Validates delivery model: Is WhatsApp + voice effective?
- Generates real usage data for Phase 1 planning (what to build)
- Builds farmer testimonials for marketing/funding

**Failure Cost:**
- If pilot fails, prevents wasting 3-6 months building wrong product
- If response quality poor, farmers never return (lost trust permanently)

---

## Acceptance Criteria

### AC1: Daily Monitoring & Response Operations

**GIVEN** pilot is launched with 100+ farmers in WhatsApp group
**WHEN** pilot runs for 14 consecutive days
**THEN** for each day:
- [ ] WhatsApp group monitored from 8 AM - 8 PM (12 hours daily)
- [ ] All farmer questions identified and acknowledged within 15 minutes
- [ ] Responses sent within 2 hours for 85%+ of questions
- [ ] No question goes unanswered for >4 hours during operational hours
- [ ] After-hours questions (8 PM - 8 AM) answered by 9 AM next day

**Response Protocol:**
1. **Acknowledge (within 15 min):** "Question received. Answer coming within 2 hours. 🌾"
2. **Find answer:** Search FAQ index (Story 1.2) for matching voice file
3. **Send voice message:** Forward relevant pre-recorded FAQ
4. **Request feedback:** "Was this helpful? 👍 👎"
5. **Log data:** Record in tracking spreadsheet

### AC2: Question Tracking & Data Collection

**GIVEN** farmers are asking questions during pilot
**WHEN** each question is received
**THEN** following data logged in tracking spreadsheet:
- [ ] **Date:** When question asked (YYYY-MM-DD)
- [ ] **Time:** When question received (HH:MM)
- [ ] **Farmer ID:** Anonymous ID (Farmer 001, 002, etc.) - maintain privacy
- [ ] **Question Text:** Exact question as asked
- [ ] **Question Category:** Crop care / Pest-Disease / Scheme / Weather / Other
- [ ] **Crop Mentioned:** If applicable (tomato, wheat, cotton, etc.)
- [ ] **Response File:** Which voice FAQ sent (faq-crop-012.mp3)
- [ ] **Response Time:** Timestamp when answer sent
- [ ] **Response Duration:** Minutes from question to answer
- [ ] **Feedback:** Thumbs up / Thumbs down / No response
- [ ] **Follow-up:** Did farmer ask clarifying question?
- [ ] **Notes:** Any context (e.g., "couldn't find matching FAQ", "new topic")

**Tracking Tool:** Google Sheets with columns for all above fields

### AC3: Feedback Collection

**GIVEN** answer has been sent to farmer
**WHEN** farmer receives voice message
**THEN:**
- [ ] Feedback request sent with every answer: "Was this helpful? Reply 👍 or 👎"
- [ ] Farmer feedback recorded in tracking sheet
- [ ] Feedback rate target: ≥60% of farmers provide thumbs up/down
- [ ] For 👎 responses: Follow-up question asked "What was missing? Please tell us"
- [ ] Positive feedback acknowledged: "Thank you! Keep asking questions. 🌾"

### AC4: Response Quality Standards

**GIVEN** farmer asks question
**WHEN** response is prepared
**THEN** response meets quality standards:
- [ ] **Accuracy:** Answer verified against FAQ source (Story 1.2)
- [ ] **Clarity:** Voice message is clear and understandable
- [ ] **Completeness:** Answer addresses farmer's specific question (not generic)
- [ ] **Timeliness:** Sent within 2 hours (target: 85%+ of questions)
- [ ] **Appropriateness:** If FAQ doesn't match perfectly, note it and provide best available answer
- [ ] **Escalation:** If question too complex or outside scope, honest response: "This needs expert consultation. Contact [local agri officer] for this specific case."

### AC5: Daily Operations Checklist

**GIVEN** pilot is running
**WHEN** each day begins and ends
**THEN** daily checklist completed:

**Morning (8 AM):**
- [ ] Check group for overnight questions
- [ ] Answer all overnight questions by 9 AM
- [ ] Review tracking sheet from previous day
- [ ] Note any trends or patterns

**During Day (8 AM - 8 PM):**
- [ ] Monitor group every 30 minutes (set phone alerts)
- [ ] Respond to questions within 2 hours
- [ ] Log all data in tracking sheet in real-time
- [ ] Handle edge cases (off-topic questions, spam, technical issues)

**Evening (8 PM):**
- [ ] Final check for unanswered questions
- [ ] Complete day's data logging
- [ ] Calculate daily metrics: questions received, avg response time, feedback rate
- [ ] Brief notes on day's observations

**Weekly Check (Day 7):**
- [ ] Mid-pilot review with team
- [ ] Analyze first week data
- [ ] Identify any issues or adjustments needed
- [ ] Ensure on track for success metrics

---

## Technical Notes

### Prerequisites
- Story 1.1: Village & champion committed
- Story 1.2: 50 FAQs with voice messages ready
- Story 1.3: WhatsApp group with 100+ farmers onboarded

### Tools Needed
- **Primary:** Smartphone with WhatsApp (Project Lead)
- **Backup:** Secondary device with WhatsApp Web (for multitasking)
- **Tracking:** Google Sheets (real-time data logging)
- **FAQ Access:** Google Drive folder with voice files and index (Story 1.2 output)
- **Communication:** Village champion on standby for translation/clarification if needed
- **Backup plan:** Laptop/tablet for faster searching if high question volume

### Integration Points
- **Input ← Story 1.2:** Voice FAQ files and index for responses
- **Input ← Story 1.3:** WhatsApp group with farmers
- **Output → Story 1.5:** Usage data for analysis
- **Output → Story 1.6:** Content gaps for expansion planning

---

## Definition of Done

### Completion Checklist
- [ ] 14 days of pilot execution completed (consecutive, no gaps)
- [ ] 8 AM - 8 PM monitoring maintained every day
- [ ] 85%+ of questions answered within 2 hours
- [ ] 100% of questions answered (no farmer ignored)
- [ ] All questions logged in tracking spreadsheet with complete data
- [ ] Feedback collected for 60%+ of responses
- [ ] Daily metrics calculated for all 14 days
- [ ] Mid-pilot review completed (Day 7)
- [ ] No critical issues or complaints from farmers
- [ ] Village champion supportive throughout pilot

### Documentation Requirements
- [ ] Complete tracking spreadsheet (14 days of data)
- [ ] Daily metrics summary (questions/day, response time, feedback rate)
- [ ] Notable observations log (patterns, issues, farmer quotes)
- [ ] Screenshots of sample interactions (anonymized)
- [ ] Farmer testimonials collected (5-10 farmers)

### Quality Gates
- [ ] **Response time:** 85%+ within 2 hours (measured daily)
- [ ] **Satisfaction:** 70%+ thumbs up rate (measured across pilot)
- [ ] **Coverage:** 70%+ questions answerable with existing FAQs (content adequacy)
- [ ] **Engagement:** 50%+ farmers ask ≥1 question during 2 weeks
- [ ] **No harm:** Zero instances of harmful/incorrect advice given

---

## Dependencies

### Blockers (Must Complete First)
- **Story 1.1:** Village partnership (CRITICAL)
- **Story 1.2:** FAQ content ready (CRITICAL)
- **Story 1.3:** Farmers onboarded (CRITICAL)

### Blocked By This Story
- **Story 1.5:** Data analysis (needs pilot data)
- **Story 1.6:** Expansion planning (needs content gaps identified)
- **Epic 2:** Phase 1 decisions (informed by pilot results)

### External Dependencies
- Project Lead availability: Full-time for 14 days (12 hours/day)
- Village champion availability: On-call for translation/facilitation
- Internet connectivity: Stable WhatsApp access required
- Farmers' willingness to engage (risk: low participation)

---

## Risks & Mitigation

### Risk 1: Low Question Volume (Farmers Don't Engage)
**Probability:** Medium | **Impact:** Critical (pilot fails to validate demand)

**Mitigation:**
- **Days 1-2:** Seed initial questions via village champion asking on behalf of farmers
- **Day 3:** If <10 questions, champion promotes actively in village
- **Day 5:** If still low, conduct mid-pilot village meeting to re-engage
- **Throughout:** Respond FAST to early questions (builds trust, encourages more)
- **Accept:** Minimum 30 total questions over 14 days = enough data for decision

**Rollback:** If <20 questions by Day 10, extend pilot by 1 week or switch villages

---

### Risk 2: Question Volume Too High (Overwhelms Manual Response)
**Probability:** Low | **Impact:** High (response time target missed)

**Mitigation:**
- **Prepare:** Have 2-3 pre-written "high volume" responses for common questions
- **Delegate:** Village champion helps with simple, repeated questions
- **Prioritize:** Answer unique/complex questions first, batch similar questions
- **Set expectations:** If overwhelmed, post message "High volume today, responses may take 3-4 hours"
- **Learn:** High volume = GREAT problem to have (strong demand validated)

**Rollback:** None needed - adapt in real-time, document learnings for automation in Phase 1

---

### Risk 3: FAQ Coverage Insufficient (Many "No Answer Available")
**Probability:** Medium | **Impact:** High (farmer dissatisfaction)

**Mitigation:**
- **Prepare:** Have process for creating new FAQs on-the-fly (research + record = 2-4 hours)
- **Be honest:** "Great question! We don't have this yet. Let me research and get back to you by tomorrow."
- **Track gaps:** Log every unanswerable question for Story 1.6 expansion planning
- **Leverage champion:** Champion may know local solutions to unexpected questions
- **Set expectations:** Pilot is testing service, not promising 100% coverage

**Rollback:** Acceptable to have 20-30% unanswerable questions in pilot (learning opportunity)

---

### Risk 4: Farmer Expectations Unrealistic
**Probability:** Medium | **Impact:** Medium (farmer frustration)

**Mitigation:**
- **Clear messaging:** Welcome message emphasizes "2 week trial" and "testing service"
- **Manage scope:** If farmer asks "Can you come to my field?", clarify "WhatsApp Q&A only for now"
- **Set boundaries:** Pilot is for informational questions, not emergency services
- **Redirect:** For urgent/complex issues, recommend local agricultural extension officer

**Rollback:** Post clarifying message to group if multiple farmers have unrealistic expectations

---

### Risk 5: Project Lead Burnout (12 hours/day for 14 days)
**Probability:** Medium | **Impact:** High (quality degrades, pilot abandoned)

**Mitigation:**
- **Share load:** Village champion handles simple/repeated questions after training
- **Schedule breaks:** 1-2 hour breaks midday when question volume typically low
- **Batch responses:** Respond to similar questions together (efficiency)
- **Stay motivated:** Remember this is CRITICAL data collection, not busywork
- **Support:** Check in with team/mentor for encouragement

**Rollback:** Take 1 day off mid-pilot if needed (Day 8-9), resume next day

---

## Success Metrics

### Story-Level Metrics (Must Meet for "Success")
- **Question volume:** ≥50 total questions over 14 days (avg 3-4/day)
- **Response time:** 85%+ answered within 2 hours
- **Farmer satisfaction:** 70%+ thumbs up rate
- **Engagement rate:** 50%+ farmers ask ≥1 question
- **FAQ coverage:** 70%+ questions answerable with existing FAQs
- **Completion:** 14 days executed without gaps

### Leading Indicators (Tracked Daily)
- **Day 1-2:** ≥5 questions (early engagement indicates interest)
- **Day 3-4:** Repeat questions from same farmers (indicates value found)
- **Day 5-7:** New farmers joining questions (word spreading)
- **Day 8-10:** Question diversity increasing (farmers comfortable asking anything)
- **Day 11-14:** Sustained or growing question volume (not declining)

### Lagging Indicators (Evaluated Post-Pilot in Story 1.5)
- **Retention:** % farmers who asked question in Week 1 also ask in Week 2
- **Depth:** Average questions per engaged farmer
- **Satisfaction:** Testimonials collected (5-10 positive farmers)
- **Content validation:** Top 20 questions identified for Phase 1 priority

---

## Test Scenarios

### Scenario 1: Happy Path - Question to Answer Flow
**GIVEN** farmer asks question in WhatsApp group
**WHEN** Project Lead receives question
**THEN:**
- Acknowledge within 15 minutes
- Search FAQ index and find matching voice file
- Send voice file within 2 hours
- Request feedback
- Log all data in tracking sheet
- Farmer responds with 👍

### Scenario 2: FAQ Coverage Gap
**GIVEN** farmer asks question not covered by 50 FAQs
**WHEN** Project Lead searches index and finds no match
**THEN:**
- Respond honestly: "Excellent question! This isn't in our current 50 FAQs. Let me research and get back to you within 24 hours."
- Research answer from authoritative sources
- Record new voice message (if needed)
- Send answer within 24 hours
- Log as "content gap" for Story 1.6
- Thank farmer for expanding our knowledge

### Scenario 3: High Volume Day
**GIVEN** 15 questions received in 1 hour (unusually high)
**WHEN** Project Lead is overwhelmed
**THEN:**
- Post group message: "Many great questions today! Responses may take 3-4 hours. Thank you for patience."
- Prioritize unique/complex questions first
- Batch similar questions (send same answer to multiple farmers)
- Enlist village champion to help with simple repeats
- All questions still answered same day
- Document learnings for automation planning

### Scenario 4: Negative Feedback Response
**GIVEN** farmer responds with 👎 to answer
**WHEN** Project Lead sees negative feedback
**THEN:**
- Follow up within 1 hour: "Sorry that didn't help. What was missing? Please tell us."
- Listen to farmer's concern
- Provide additional clarification or alternative answer
- Log feedback details for content improvement
- Thank farmer for honest feedback

---

## Implementation Notes

### Recommended Daily Routine

**8:00 AM - Morning Setup**
- Check overnight questions (answer by 9 AM)
- Review previous day's metrics
- Set up workspace: laptop open, phone charged, FAQ index ready

**8:30 AM - 12:00 PM - Peak Morning Hours**
- Monitor group every 30 minutes
- Respond to questions as they come
- Log data in real-time

**12:00 PM - 2:00 PM - Midday Break**
- Quick lunch (question volume typically lower)
- Catch up on any delayed responses
- Check tracking sheet completeness

**2:00 PM - 6:00 PM - Afternoon Peak**
- Monitor actively (farmers often free after field work)
- Respond promptly
- Continue logging

**6:00 PM - 8:00 PM - Evening Wind-Down**
- Final monitoring
- Complete day's data logging
- Calculate daily metrics
- Note observations

**8:00 PM - End of Day**
- Final unanswered question check
- Brief summary notes
- Prepare for next day

### Response Templates

**Acknowledgment:**
> "प्रश्न मिला। 2 घंटे में जवाब भेजेंगे। धन्यवाद! 🌾"
> "Question received. Answer coming in 2 hours. Thank you! 🌾"

**Feedback Request:**
> "क्या यह मददगार था? 👍 या 👎"
> "Was this helpful? 👍 or 👎"

**Content Gap Response:**
> "बहुत अच्छा सवाल! यह अभी हमारे पास नहीं है। कल तक जवाब देंगे। 🌱"
> "Great question! We don't have this yet. Will answer by tomorrow. 🌱"

**Complex Question Redirect:**
> "यह जटिल मामला है। कृपया [name] कृषि अधिकारी से संपर्क करें - [phone]. हम सामान्य सलाह देते हैं।"
> "This is complex. Please contact [name] agricultural officer at [phone]. We provide general advice only."

### Data Logging Best Practices

**DO:**
- ✅ Log in real-time (not end of day from memory)
- ✅ Copy exact question text (reveals how farmers phrase things)
- ✅ Note edge cases and unusual questions
- ✅ Capture farmer quotes for testimonials
- ✅ Track repeat questions (indicates importance)

**DON'T:**
- ❌ Identify farmers by name (use Farmer 001, 002 for privacy)
- ❌ Skip logging "easy" questions (all data matters)
- ❌ Forget to note "unanswerable" questions (key learning)
- ❌ Delay logging (memory fails, data inaccurate)

### Mid-Pilot Review Checklist (Day 7)

Conduct 30-minute review with team:
- [ ] Week 1 metrics: Total questions, avg response time, feedback rate
- [ ] Engagement assessment: Which farmers active? Which silent?
- [ ] Content gaps: What's missing from 50 FAQs?
- [ ] Any operational issues: Technical problems, farmer complaints, burnout?
- [ ] Adjustments needed: More promotion? Better responses? Champion help?
- [ ] Week 2 goals: Based on Week 1 learnings

---

## Related Documents

- `docs/QUICK_START.md` - Day 11-24 execution checklist
- `docs/PROJECT_EXECUTION_GUIDE.md` - Epic 1 execution plan
- `docs/prd/epic-1-whatsapp-pilot-zero-cost-mvp-validation.md` - Epic overview
- Story 1.2 (input: voice FAQs)
- Story 1.5 (output: data for analysis)
- Story 1.6 (output: content gaps)

---

## Notes & Learnings

### Daily Log Template
*Use this to capture daily observations:*

**Date:** ______
**Questions received:** ___
**Avg response time:** ___ minutes
**Thumbs up / down:** ___ / ___
**Notable questions:** ______________________________
**Content gaps:** ______________________________
**Farmer quotes:** ______________________________
**Observations:** ______________________________
**Tomorrow's focus:** ______________________________

### Post-Story Retrospective Questions
*Fill these in after 14-day pilot:*

1. **Question volume:** Actual vs expected (50 target)? Pattern over 14 days?
2. **Response time:** Did we meet 85% within 2 hours? Bottlenecks?
3. **Content coverage:** What % answerable with 50 FAQs? Biggest gaps?
4. **Farmer engagement:** Which farmers most active? Why?
5. **Satisfaction:** Thumbs up rate? Common complaints?
6. **Operational learnings:** What worked? What was harder than expected?
7. **Burnout assessment:** Was 12 hours/day sustainable? Adjustments needed?
8. **Champion role:** How helpful was village champion? Areas for improvement?
9. **Unexpected insights:** Anything surprising about farmer behavior/needs?
10. **GO/NO-GO recommendation:** Proceed to Phase 1? Why or why not?

---

**Story Created:** October 16, 2025
**Story Owner:** Product Owner (Sarah)
**Last Updated:** October 16, 2025
**Version:** 1.0
