# Story 1.3: WhatsApp Group Setup & Farmer Onboarding

**Epic:** Epic 1 - WhatsApp Pilot - Zero-Cost MVP Validation
**Story ID:** AKM-1.3
**Priority:** Critical (Blocker for pilot execution)
**Estimated Effort:** 2-3 days
**Sprint:** Pilot Sprint 0 (Pre-pilot preparation)
**Status:** Ready for Development

---

## User Story

**As a** Project Lead,
**I want to** create AKM WhatsApp group and onboard 100+ farmers,
**So that** farmers can start asking agricultural questions during the pilot.

---

## Business Value

**Why This Matters:**
- Group onboarding determines pilot reach and engagement rate
- Poor onboarding = low participation regardless of content quality
- Village champion effectiveness validated through onboarding success
- First impression determines farmer willingness to engage

**Success Impact:**
- 100+ farmers reached = statistically meaningful pilot data
- Clear onboarding instructions reduce friction and hesitation
- Pinned welcome message sets expectations and encourages questions
- Strong start builds momentum for 2-week pilot

---

## Acceptance Criteria

### AC1: WhatsApp Group Creation

**GIVEN** village and champion are committed (Story 1.1 complete)
**WHEN** I create AKM WhatsApp group
**THEN:**
- [ ] Group created with name: "AKM खेती ज्ञान - [Village Name] पायलट" (or regional language equivalent)
- [ ] Group description set:
  ```
  कृषि सवाल पूछें, 2 घंटे में आवाज़ में जवाब मिलेगा

  Ask farming questions, get voice answers in 2 hours

  मुफ्त सेवा | Free Service
  2 सप्ताह परीक्षण | 2 Week Trial
  ```
- [ ] Project Lead added as admin
- [ ] Village champion added as admin (verified champion can perform admin functions)
- [ ] Group icon set: Agriculture-related image (crop, tractor, or AKM logo if available)
- [ ] Group settings configured:
  - Only admins can change group info: YES
  - Send messages: ALL (farmers must be able to post)
  - Edit group info: ONLY ADMINS

### AC2: Promotional Material Creation

**GIVEN** WhatsApp group is created
**WHEN** I create promotional materials
**THEN:**
- [ ] QR code poster designed with:
  - Group name in Hindi/regional language
  - Large QR code (easily scannable from 2 feet away)
  - Key benefits (bullet points):
    - "खेती के सवाल पूछें" (Ask farming questions)
    - "2 घंटे में जवाब" (Answers in 2 hours)
    - "मुफ्त सेवा" (Free service)
    - "WhatsApp Group Join करें" (Join WhatsApp Group)
  - Visual: Agriculture imagery (crops, farmer, smartphone)
  - Size: A3 or larger for visibility
- [ ] Poster printed in 5 copies (or digital version for village champion to share)
- [ ] Poster locations identified: 3-5 high-traffic spots
  - Cooperative office
  - Village panchayat office
  - Tea shop/common gathering place
  - Grain market (mandi)
  - Temple or community center
- [ ] Village champion has digital copy to share via WhatsApp status/personal messages

### AC3: Village Meetings & Promotion

**GIVEN** promotional materials are ready
**WHEN** village champion promotes pilot
**THEN:**
- [ ] Minimum 2 village meetings conducted:
  - Meeting 1: Cooperative members or farmer group
  - Meeting 2: Open village meeting or door-to-door
- [ ] Pilot explained clearly in each meeting:
  - What: Free agricultural Q&A via WhatsApp
  - How: Join group, ask questions, get voice answers in 2 hours
  - Duration: 2 weeks trial
  - Who: All farmers welcome
  - Why: Test service to help farmers with trusted information
- [ ] QR code demonstrated:
  - Champion shows how to scan and join
  - Helps 2-3 farmers join during meeting (live demo)
- [ ] Champion available for individual assistance:
  - Farmers who need help joining after meeting
  - Door-to-door follow-up if needed

### AC4: Farmer Onboarding

**GIVEN** pilot is promoted and farmers are joining
**WHEN** farmers join WhatsApp group
**THEN:**
- [ ] Minimum 100 farmers onboarded to group
- [ ] Onboarding timeline: Within 3-5 days of group creation
- [ ] Onboarding support provided:
  - Champion assists farmers who struggle with QR code
  - Alternative: Champion adds farmers manually if needed
  - Personal invitations to known progressive farmers (seed group with early adopters)
- [ ] Farmer diversity achieved:
  - Mix of tech-savvy and less tech-savvy farmers
  - Mix of crop types (if village has diversity)
  - Mix of age groups (attempt to include younger and older farmers)

### AC5: Welcome Message & Pilot Launch

**GIVEN** 100+ farmers have joined group
**WHEN** pilot is ready to launch
**THEN:**
- [ ] Welcome message sent and pinned to group:
  ```
  🌾 AKM खेती ज्ञान में आपका स्वागत है! 🌾
  Welcome to AKM Agricultural Knowledge!

  अपना कोई भी खेती का सवाल पूछें:
  Ask ANY farming question:
  • फसल की देखभाल (Crop care)
  • कीट/रोग नियंत्रण (Pest/disease control)
  • सरकारी योजनाएं (Government schemes)
  • मौसम/मौसम सलाह (Weather/seasonal advice)

  आपको 2 घंटे में आवाज़ संदेश मिलेगा
  You'll get verified voice answer in 2 hours

  हर जवाब के बाद 👍 👎 दें
  After each answer, give 👍 or 👎

  मुफ्त सेवा | 2 सप्ताह परीक्षण
  Free service | 2 week trial

  सवाल पूछें, हम मदद करेंगे! 🌱
  Ask questions, we're here to help! 🌱
  ```
- [ ] Welcome message pinned to top of group
- [ ] Project Lead and Champion introduce themselves briefly
- [ ] Pilot kickoff date announced
- [ ] First question encouraged: "Feel free to ask your first question now!"

---

## Technical Notes

### Prerequisites
- Story 1.1 complete: Village selected, champion recruited
- Story 1.2 complete: Content ready (not strictly blocking, but ideal to have FAQs ready)
- WhatsApp Business app installed (optional, but helpful for broadcast lists if needed)

### Tools Needed
- Smartphone with WhatsApp (Project Lead and Champion)
- QR code generator: Free online tool (qr-code-generator.com or similar)
- Poster design: Canva (free), PowerPoint, or local print shop design
- Printer access (for posters) or digital distribution capability

### Integration Points
- **Input ← Story 1.1:** Village profile, champion identified
- **Output → Story 1.4:** Group ready for pilot execution
- **External:** Village champion is key integration point (executes majority of onboarding)

---

## Definition of Done

### Completion Checklist
- [ ] WhatsApp group created with proper settings
- [ ] 100+ farmers successfully onboarded
- [ ] QR code poster created and distributed (5 locations)
- [ ] Minimum 2 village meetings conducted by champion
- [ ] Welcome message sent and pinned
- [ ] Pilot kickoff date announced
- [ ] Project Lead and Champion confirmed as admins
- [ ] Group is active (farmers responding to welcome message)

### Documentation Requirements
- [ ] Screenshot of group info (name, member count, admins)
- [ ] Photos of posters in village locations
- [ ] List of farmer contacts (if possible, for follow-up)
- [ ] Meeting notes: Attendance, questions asked, feedback
- [ ] Onboarding metrics: Target 100, actual enrolled, timeline

### Quality Gates
- [ ] **Farmer diversity check:** Mix of tech literacy levels present
- [ ] **Engagement test:** At least 5 farmers respond to welcome message within 24 hours
- [ ] **Champion capability:** Champion can independently add farmers and answer basic questions
- [ ] **Group health:** No spam, inappropriate content, or confusion about pilot purpose

---

## Dependencies

### Blockers (Must Complete First)
- **Story 1.1:** Village selection and champion recruitment (CRITICAL)
- Village champion availability for 2-3 days of onboarding work

### Blocked By This Story
- **Story 1.4:** Pilot execution (cannot start pilot without farmer group)

### External Dependencies
- Village champion commitment and time availability
- Farmer willingness to join (mitigated by champion trust factor)
- Internet connectivity in village for WhatsApp usage
- Print shop availability (for posters) or digital distribution capability

---

## Risks & Mitigation

### Risk 1: Fewer Than 100 Farmers Join
**Probability:** Medium | **Impact:** High (insufficient pilot data)

**Mitigation:**
- Start promotion 5-7 days before pilot kickoff (give time to reach 100)
- Champion does door-to-door follow-up after village meetings
- Personally invite progressive farmers (seed group with early adopters)
- Extend onboarding by 2-3 days if needed
- Acceptable minimum: 75 farmers (still meaningful data)

**Rollback:** If <50 farmers after 1 week, reassess village selection or extend onboarding

---

### Risk 2: Low-Quality Onboarding (Wrong Farmers Join)
**Probability:** Low | **Impact:** Medium (skewed pilot data)

**Mitigation:**
- Champion targets actual farmers (not village youth who don't farm)
- Meetings at cooperative (farmer-dense environment)
- Poster locations chosen for farmer traffic (not general public)
- Welcome message explicitly states "for farmers"
- Monitor first questions - if off-topic, gently redirect

**Rollback:** Remove non-farming members if pattern of irrelevant questions emerges

---

### Risk 3: Technical Barriers (Farmers Can't Join Group)
**Probability:** Medium | **Impact:** Medium (reduces onboarding rate)

**Mitigation:**
- Champion provides hands-on help (QR code scanning assistance)
- Alternative method: Champion adds farmers manually (phone numbers)
- Village meetings include live demo of joining process
- Champion available for 1-on-1 help post-meeting
- Printed instructions (with screenshots) if needed

**Rollback:** Champion manually adds farmers who struggle with QR code

---

### Risk 4: Village Champion Disengaged or Unavailable
**Probability:** Low | **Impact:** Critical (onboarding fails)

**Mitigation:**
- Set clear expectations with champion in Story 1.1 (avoid surprises)
- Provide champion with all materials (posters, scripts) ready to use
- Project Lead available for daily check-ins during onboarding
- Backup plan: Project Lead travels to village to co-facilitate if needed
- Incentivize champion (recognition, certificate, or nominal compensation)

**Rollback:** Project Lead takes over onboarding if champion unavailable (time-intensive but feasible)

---

## Success Metrics

### Story-Level Metrics
- 100+ farmers onboarded within 3-5 days
- Onboarding completion rate: ≥80% of farmers who express interest actually join
- Village meetings attendance: ≥30 farmers attend across 2 meetings
- Engagement rate: ≥5 farmers respond to welcome message within 24 hours
- Champion effectiveness: ≥70% of onboarding done by champion (not Project Lead)

### Leading Indicators
- Posters visible and QR codes working (tested by scanning)
- Farmers asking "how to join" (indicates interest)
- Early adopters joining within hours of promotion
- Positive sentiment in village meetings ("This will be helpful!")
- Champion proactively promoting (without constant reminders)

---

## Test Scenarios

### Scenario 1: QR Code Onboarding
**GIVEN** farmer has smartphone with WhatsApp installed
**WHEN** farmer scans QR code poster
**THEN** WhatsApp opens group join page
**AND** farmer successfully joins group with 1 tap
**AND** farmer sees welcome message immediately

### Scenario 2: Manual Onboarding by Champion
**GIVEN** farmer cannot scan QR code (technical difficulty)
**WHEN** farmer contacts village champion for help
**THEN** champion adds farmer to group manually via phone number
**AND** farmer receives group invitation within 5 minutes
**AND** farmer can see group messages and post questions

### Scenario 3: Village Meeting Effectiveness
**GIVEN** champion conducts village meeting with 20 farmers
**WHEN** champion explains pilot and demonstrates QR code
**THEN** ≥50% of attendees (10 farmers) join group during/after meeting
**AND** farmers understand pilot purpose (tested via Q&A)
**AND** at least 2 farmers ask clarifying questions (indicates engagement)

### Scenario 4: Welcome Message Engagement
**GIVEN** 100 farmers are in group
**WHEN** welcome message is sent and pinned
**THEN** ≥5 farmers respond within 24 hours (thumbs up, questions, or acknowledgment)
**AND** no confusion about pilot purpose (no "what is this?" messages)
**AND** at least 1 farmer asks first agricultural question

---

## Implementation Notes

### Recommended Approach

**Day 1: Group Setup & Materials**
1. Create WhatsApp group (5 minutes)
2. Configure group settings (5 minutes)
3. Generate QR code (10 minutes)
4. Design poster (1-2 hours, or outsource to print shop)
5. Print 5 posters or prepare digital version
6. Brief champion on promotion strategy (30 minutes)

**Day 2: Village Promotion**
1. Post posters at 5 locations (morning)
2. Champion conducts Meeting 1 (cooperative/farmer group - afternoon)
3. Help farmers join during meeting (live demo)
4. Share QR code via WhatsApp status and personal messages (evening)

**Day 3: Follow-Up Onboarding**
1. Champion conducts Meeting 2 (open village meeting or door-to-door)
2. Project Lead monitors group member count
3. Champion provides 1-on-1 help for struggling farmers
4. Target: 50-75 farmers by end of Day 3

**Day 4-5: Final Push to 100+**
1. Champion door-to-door follow-up if needed
2. Personal invitations to known farmers
3. Monitor group health (engagement, spam, confusion)
4. Send welcome message when 100+ farmers reached
5. Announce pilot kickoff date

### WhatsApp Group Settings Best Practices

**Enable:**
- ✅ All members can send messages (critical for Q&A)
- ✅ Group description visible to all
- ✅ Members can see other members (builds community feel)

**Restrict:**
- ✅ Only admins can change group info (prevents accidental changes)
- ✅ Only admins can send messages → NO (farmers must be able to post)

**Avoid:**
- ❌ Disappearing messages (need to track questions for analysis)
- ❌ Overly restrictive settings (reduces engagement)

### Poster Design Template

```
┌─────────────────────────────────────┐
│                                     │
│      🌾 AKM खेती ज्ञान 🌾          │
│   Agri Knowledge Mentor             │
│                                     │
│   [LARGE QR CODE HERE]              │
│                                     │
│ अपने खेती के सवाल पूछें!            │
│ Ask Your Farming Questions!         │
│                                     │
│ ✅ 2 घंटे में जवाब | Answer in 2hrs│
│ ✅ मुफ्त सेवा | Free Service        │
│ ✅ आवाज़ में जवाब | Voice Answers   │
│                                     │
│ WhatsApp Group Join करें            │
│ Scan QR Code ↑                      │
│                                     │
│ 📍 [Village Name] Pilot             │
│ 📅 2 सप्ताह परीक्षण | 2 Week Trial  │
│                                     │
└─────────────────────────────────────┘
```

### Village Meeting Script (For Champion)

**Opening (2 minutes):**
> "Namaste everyone. I'm [Champion Name]. We're testing a new free service called AKM for 2 weeks in our village. It helps farmers get trusted agricultural information via WhatsApp."

**Explanation (3 minutes):**
> "Here's how it works:
> 1. Join WhatsApp group by scanning QR code [show poster]
> 2. Ask ANY farming question - crop care, pest control, government schemes, weather
> 3. Get verified voice answer in 2 hours
> 4. It's completely free. No cost. No catch.
>
> We want to test if this helps our farmers. If it works, it continues. If not, we learn what's needed."

**Demo (5 minutes):**
> "Let me show you. [Open WhatsApp, scan QR code, join group]
> See? That easy. Who wants to try? [Help 2-3 farmers join live]"

**Q&A (5 minutes):**
> "Any questions?
> - Yes, completely free.
> - Yes, your information is safe.
> - Yes, any farmer can join.
> - Only 2 weeks for now, we'll see after that."

**Call to Action (1 minute):**
> "Please join now or after meeting. I'll help anyone who needs it. Let's try this together for our village!"

---

## Related Documents

- `docs/QUICK_START.md` - Day 8-10 action checklist
- `docs/PROJECT_EXECUTION_GUIDE.md` - Epic 1 execution plan
- `docs/prd/epic-1-whatsapp-pilot-zero-cost-mvp-validation.md` - Epic overview
- Story 1.1 (output: champion recruited)
- Story 1.4 (blocked by this story)

---

## Notes & Learnings

### Post-Story Retrospective Questions
*Fill these in after story completion:*

1. How many farmers joined per day? Was 100+ target reached within 3-5 days?
2. Which promotion method worked best? (Posters, meetings, door-to-door, digital sharing)
3. Village champion effectiveness: Did champion need significant Project Lead support?
4. Technical barriers: How many farmers struggled with QR code joining?
5. Farmer demographics: Did we get diverse mix, or mostly tech-savvy young farmers?
6. Early engagement: How many farmers responded to welcome message in first 24 hours?
7. What would we change for scaling to more villages?

---

**Story Created:** October 16, 2025
**Story Owner:** Product Owner (Sarah)
**Last Updated:** October 16, 2025
**Version:** 1.0
