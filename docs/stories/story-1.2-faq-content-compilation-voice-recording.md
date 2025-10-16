# Story 1.2: FAQ Content Compilation & Voice Recording

**Epic:** Epic 1 - WhatsApp Pilot - Zero-Cost MVP Validation
**Story ID:** AKM-1.2
**Priority:** Critical (Blocker for pilot execution)
**Estimated Effort:** 5-7 days
**Sprint:** Pilot Sprint 0 (Pre-pilot preparation)
**Status:** Ready for Development

---

## User Story

**As a** Content Lead,
**I want to** compile and record 50 verified agricultural Q&As as voice messages in local dialect,
**So that** farmers receive fast, trusted answers during the WhatsApp pilot.

---

## Business Value

**Why This Matters:**
- Content quality determines pilot success (bad answers = lost trust permanently)
- Voice format critical for 45-50% low-literacy farmers
- Source attribution builds credibility ("According to ICAR..." > generic advice)
- Pilot validates which content resonates before investing in 200+ FAQ database

**Success Impact:**
- Farmer trust established through accurate, verified information
- Voice delivery enables low-literacy farmer access
- Pilot data reveals which topics matter most (informs Phase 1 priorities)
- Reusable content foundation for web platform FAQ database

---

## Acceptance Criteria

### AC1: FAQ Content Research & Compilation

**GIVEN** I need to create 50 agricultural Q&As
**WHEN** I research and compile FAQ content
**THEN** I have 50 Q&As covering:
- [ ] **Crop Care: 20 Q&As** (40% of total)
  - Examples: Irrigation timing, fertilizer application, soil preparation, crop rotation
  - Coverage: Top 3-5 crops in pilot village region
- [ ] **Pest/Disease Management: 15 Q&As** (30% of total)
  - Examples: Common pest identification, organic/chemical treatment, prevention
  - Coverage: Most common pests/diseases for village crops
- [ ] **Government Schemes: 10 Q&As** (20% of total)
  - Examples: PM-Kisan eligibility, subsidy applications, crop insurance, soil health card
  - Coverage: Schemes accessible to small/marginal farmers
- [ ] **Weather/Seasonal Advice: 5 Q&As** (10% of total)
  - Examples: Pre-monsoon preparation, drought management, seasonal crop selection
  - Coverage: Current and upcoming season for pilot region

**AND** each FAQ includes:
- [ ] Question phrased as farmers would ask it (natural language)
- [ ] Answer in simple, actionable language (avoid jargon)
- [ ] Specific steps/recommendations (not vague advice)
- [ ] Answer length: 60-90 seconds when read aloud (150-225 words)

### AC2: Source Verification & Attribution

**GIVEN** I have compiled 50 FAQ answers
**WHEN** I verify each answer
**THEN** for each FAQ:
- [ ] Answer is verified against authoritative source:
  - Agricultural university websites (ICAR, state agricultural universities)
  - Government agricultural department publications
  - Agricultural extension officer consultation
  - Peer-reviewed agricultural research (accessible sources)
- [ ] Source is documented in source attribution log:
  - FAQ ID (1-50)
  - Question
  - Answer summary
  - Source name and URL/reference
  - Date verified
  - Verifier name
- [ ] No conflicting information between sources (or note if controversy exists)
- [ ] Information is current (published/updated within last 3 years)
- [ ] Regional relevance confirmed (works for pilot village's geography/climate)

### AC3: Voice Message Recording

**GIVEN** I have 50 verified FAQ answers
**WHEN** I record voice messages
**THEN** for all 50 FAQs:
- [ ] Voice message recorded in Hindi OR regional language (match village dialect)
- [ ] Recording duration: 60-90 seconds per FAQ
- [ ] Audio quality:
  - Clear speech (no background noise, echo, or distortion)
  - Natural conversational tone (not robotic reading)
  - Appropriate pace (not too fast for comprehension)
  - Tested on 2-3 budget smartphones for playback quality
- [ ] File format: .mp3 or .opus (WhatsApp compatible)
- [ ] File size: <500KB per recording (fast delivery on 2G/3G)
- [ ] File naming convention: `faq-{category}-{number}.mp3`
  - Examples: `faq-crop-001.mp3`, `faq-pest-012.mp3`
- [ ] Source attribution included in audio:
  - "According to [Source Name], ..." embedded naturally in answer
  - Builds trust through transparency

### AC4: FAQ Index Creation

**GIVEN** I have 50 voice recordings
**WHEN** I create FAQ index
**THEN** index includes:
- [ ] Mapping of question variations to voice file:
  - Column 1: Primary question
  - Column 2: Alternate phrasings (2-3 per FAQ)
  - Column 3: Keywords for searching
  - Column 4: Voice file name
  - Column 5: Category tag (crop/pest/scheme/weather)
  - Column 6: FAQ ID (1-50)
- [ ] Format: Google Sheet or CSV (easily searchable during pilot)
- [ ] Search-optimized: Can find relevant FAQ in <30 seconds
- [ ] Example row:
  ```
  Primary Question: "When to water tomato plants in summer?"
  Alternates: "tomato watering", "how often water tomato", "tomato irrigation summer"
  Keywords: tomato, water, irrigation, summer, drip
  File: faq-crop-008.mp3
  Category: Crop Care
  ID: 008
  ```

---

## Technical Notes

### Prerequisites
- Story 1.1 completed (village selected, know regional crops/context)
- Smartphone or recording device available
- Quiet recording environment
- Audio editing app (optional): Audacity (free) for noise reduction

### Tools Needed
- **Recording:** Smartphone voice recorder app or laptop microphone
- **Editing (optional):** Audacity, Adobe Audition, or online tool for noise reduction
- **Storage:** Google Drive folder for voice files + index spreadsheet
- **Research:** Internet access for source verification
- **Documentation:** Google Sheets for FAQ index and source log

### Integration Points
- **Output → Story 1.3:** Voice files used in pilot execution
- **Output → Story 1.4:** Index enables fast FAQ lookup during pilot
- **Output → Story 1.6:** Content gaps identified inform expansion planning
- **Output → Epic 2:** Verified FAQs seed Phase 1 FAQ database

---

## Definition of Done

### Completion Checklist
- [ ] 50 FAQs compiled (20 crop + 15 pest + 10 scheme + 5 weather)
- [ ] All 50 answers verified with authoritative sources
- [ ] Source attribution log complete (50 entries with URLs/references)
- [ ] 50 voice messages recorded in Hindi/regional language
- [ ] Audio quality tested on 3 budget smartphones (playback successful)
- [ ] All files <500KB (fast delivery confirmed)
- [ ] FAQ index created and searchable
- [ ] Files organized in Google Drive with clear folder structure
- [ ] Content review completed (see Quality Gates below)

### Documentation Requirements
- [ ] FAQ Source Attribution Log (Google Sheet)
- [ ] FAQ Index with question variations (Google Sheet)
- [ ] Voice files folder with clear naming (Google Drive)
- [ ] Content guidelines document (for future FAQ creation consistency)

### Quality Gates
- [ ] **Accuracy Check:** 5 random FAQs reviewed by agricultural expert (external validation)
- [ ] **Comprehension Test:** 3 farmers (different literacy levels) listen to 5 FAQs and confirm understanding
- [ ] **Technical Test:** Voice files play successfully on WhatsApp (tested by sending to self)
- [ ] **Completeness:** All categories proportionally covered (no category <80% of target)
- [ ] **Regional Relevance:** Village champion confirms content matches village crops/context

---

## Dependencies

### Blockers (Must Complete First)
- **Story 1.1:** Village selected (determines regional crops, language dialect, seasonal context)

### Blocked By This Story
- **Story 1.3:** WhatsApp setup (needs content ready)
- **Story 1.4:** Pilot execution (cannot answer questions without content)

### External Dependencies
- Agricultural expert availability for content review
- Internet access for research and source verification
- Agricultural university websites accessible
- Village champion availability for regional relevance review

---

## Risks & Mitigation

### Risk 1: Content Accuracy Errors
**Probability:** Medium | **Impact:** Critical (destroys farmer trust)

**Mitigation:**
- Multi-source verification (check 2-3 sources per FAQ)
- Agricultural expert review (5-10 random FAQs)
- Conservative advice (when unsure, say "consult local agricultural officer")
- Disclaimer in welcome message: "Verified information, but consult expert for critical decisions"

**Rollback:** Correct immediately if error discovered during pilot, acknowledge mistake to farmers

---

### Risk 2: Poor Audio Quality
**Probability:** Low | **Impact:** Medium (farmers can't understand)

**Mitigation:**
- Record in quiet environment (no fans, traffic, echo)
- Test playback on budget smartphones BEFORE finalizing
- Re-record if quality issues detected
- Use free noise reduction tools if needed (Audacity)
- Keep phone 6-12 inches from mouth during recording

**Rollback:** Re-record poor quality files (2-3 hours max)

---

### Risk 3: Content Not Regionally Relevant
**Probability:** Medium | **Impact:** High (farmers ignore if not applicable)

**Mitigation:**
- Review village profile from Story 1.1 BEFORE content creation
- Focus on crops grown in pilot village
- Validate with village champion ("Do farmers ask this?")
- Include regional context in answers ("For North India climate...")
- Adapt generic advice to local conditions

**Rollback:** Swap out 10-15 FAQs during Week 1 of pilot based on farmer feedback

---

### Risk 4: Insufficient Content Coverage
**Probability:** Medium | **Impact:** Medium (many "we don't have answer" responses)

**Mitigation:**
- Start with 50 most common questions (research via agricultural extension data)
- Prepare 10-15 "backup" FAQs for quick additions during pilot
- Track unanswered questions during pilot for future expansion
- Set expectations: "We have 50 verified answers. If your question isn't covered, we'll research and add it"

**Rollback:** Prepare additional FAQs on-the-fly during pilot (2-4 hour turnaround)

---

## Success Metrics

### Story-Level Metrics
- 50 FAQs completed within 7 days
- 100% of FAQs have documented source attribution
- Audio quality passes playback test on 3 different budget smartphones
- Agricultural expert validates accuracy of 5 random FAQs (100% pass rate)
- Village champion confirms regional relevance (>80% FAQs applicable)

### Leading Indicators
- Source verification finds consistent information (no major conflicts)
- Voice recordings sound natural (not stiff reading)
- FAQ index enables <30 second lookup time
- Team can easily find answers during mock pilot test

---

## Test Scenarios

### Scenario 1: FAQ Accuracy Validation
**GIVEN** I have 50 compiled FAQs
**WHEN** agricultural expert reviews 5 random FAQs
**THEN** all 5 are factually accurate
**AND** advice is actionable and safe
**AND** no critical errors that could harm crops/farmers

### Scenario 2: Voice Message Comprehension
**GIVEN** I have recorded voice messages
**WHEN** 3 farmers (varying literacy) listen to 5 FAQs each
**THEN** all 3 farmers can:
- Understand the question being answered
- Summarize the advice given
- Identify the source of information
- Rate clarity as ≥4/5

### Scenario 3: Quick Lookup During Pilot
**GIVEN** pilot is running and farmer asks question
**WHEN** I search FAQ index for relevant answer
**THEN** I find matching FAQ in <30 seconds
**AND** voice file sends successfully via WhatsApp
**AND** farmer receives message within 2 minutes

### Scenario 4: Regional Relevance Check
**GIVEN** FAQ content is compiled for pilot village
**WHEN** village champion reviews 50 FAQs
**THEN** ≥40 FAQs (80%) are directly relevant to village farmers
**AND** champion can identify which crops/topics matter most
**AND** any irrelevant FAQs are replaced before pilot

---

## Implementation Notes

### Recommended Approach

**Day 1-2: Research & FAQ Compilation**
1. Review agricultural extension officer reports for common farmer questions
2. Research government agricultural websites (ICAR, state agri dept)
3. Draft 50 Q&As in Google Doc
4. Prioritize topics: village crops first, then common pests, then schemes
5. Keep answers simple: 150-225 words per FAQ

**Day 3-4: Source Verification**
1. For each FAQ, find 2 authoritative sources
2. Document sources in attribution log (Google Sheet)
3. Check for conflicting information (resolve or note controversy)
4. Validate regional applicability (check climate zone, crop varieties)
5. Review with agricultural expert (if accessible)

**Day 5-6: Voice Recording**
1. Set up quiet recording environment
2. Practice reading 2-3 FAQs naturally (not robotic)
3. Record all 50 voice messages (1-2 hours of recording time)
4. Test playback on 3 different smartphones
5. Re-record any poor quality files
6. Export as .mp3, optimize file size (<500KB each)

**Day 7: Index Creation & Quality Check**
1. Create FAQ index in Google Sheet
2. Map question variations to voice files
3. Test searchability (mock pilot scenario: find answers quickly)
4. Organize files in Google Drive (clear folder structure)
5. Run comprehension test with 3 farmers
6. Final review with village champion

### FAQ Content Template

```markdown
**FAQ ID:** 012
**Category:** Pest Management
**Question:** "How do I treat aphids on cotton plants?"

**Answer (150-225 words):**
"According to the Indian Council of Agricultural Research (ICAR), aphids on cotton can be controlled using both organic and chemical methods.

For organic treatment:
Mix 5ml neem oil with 1 liter of water. Add 2-3 drops of soap to help it mix. Spray this on affected plants early in the morning or evening. Repeat every 7 days for 3 weeks.

For chemical treatment:
Use Imidacloprid 17.8% SL at 0.5ml per liter of water. Spray when you first see aphids. One spray is usually enough. Wait 15 days before harvest.

Prevention tips:
Check plants every 3 days during flowering stage. Remove and destroy heavily infested leaves. Aphids spread fast, so early detection is important.

If infestation is severe or spreading to many plants, contact your local agricultural extension officer for field inspection and additional advice."

**Source:** ICAR Cotton Research Guidelines 2023
**Regional Note:** Applicable for North India cotton belt
**Voice File:** faq-pest-012.mp3
**Recording Duration:** 75 seconds
```

### Voice Recording Best Practices

**DO:**
- ✅ Speak naturally (conversational tone)
- ✅ Pause briefly between sentences
- ✅ Emphasize key numbers/measurements
- ✅ Pronounce technical terms clearly
- ✅ Include source attribution naturally in flow
- ✅ Record in one take if possible (sounds more natural)

**DON'T:**
- ❌ Read mechanically (sounds like robot)
- ❌ Rush through content (farmers need time to absorb)
- ❌ Use English jargon excessively (translate when possible)
- ❌ Record near fans, traffic, or echo-prone rooms
- ❌ Edit heavily (spliced audio sounds unnatural)

---

## Related Documents

- `docs/QUICK_START.md` - Day 4-7 action checklist
- `docs/brief.md` - Target users (literacy levels, language preferences)
- `docs/prd/requirements.md` - FR2 (FAQ database requirements)
- `docs/prd/epic-1-whatsapp-pilot-zero-cost-mvp-validation.md` - Epic overview

---

## Content Distribution Guidelines

### Crop Care (20 FAQs - 40%)
- Irrigation/watering: 5 FAQs
- Fertilizer application: 5 FAQs
- Soil preparation: 3 FAQs
- Crop rotation/selection: 3 FAQs
- General crop care: 4 FAQs

### Pest/Disease Management (15 FAQs - 30%)
- Common pest identification: 4 FAQs
- Organic treatment methods: 4 FAQs
- Chemical pest control: 4 FAQs
- Disease prevention: 3 FAQs

### Government Schemes (10 FAQs - 20%)
- PM-Kisan: 2 FAQs
- Crop insurance (PMFBY): 2 FAQs
- Subsidies (fertilizer, equipment): 3 FAQs
- Soil health card: 1 FAQ
- Other schemes: 2 FAQs

### Weather/Seasonal (5 FAQs - 10%)
- Pre-monsoon preparation: 1 FAQ
- Drought management: 1 FAQ
- Seasonal crop planning: 2 FAQs
- Weather alerts interpretation: 1 FAQ

---

## Notes & Learnings

### Post-Story Retrospective Questions
*Fill these in after story completion:*

1. How many FAQs required source verification from multiple sources due to conflicts?
2. Voice recording: Average time per FAQ? Any quality issues?
3. Agricultural expert feedback: Any surprising inaccuracies caught?
4. Village champion review: Which FAQs were most/least relevant?
5. Time taken: Faster or slower than 7-day estimate?
6. What would we do differently for next 200 FAQs (Epic 2)?

---

**Story Created:** October 16, 2025
**Story Owner:** Product Owner (Sarah)
**Last Updated:** October 16, 2025
**Version:** 1.0
