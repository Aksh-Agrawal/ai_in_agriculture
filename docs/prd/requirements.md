# Requirements

## Functional Requirements

**FR1:** System shall provide WhatsApp-based pilot with manual response mechanism where team member sends pre-recorded voice messages matching farmer queries

**FR2:** System shall maintain curated FAQ database of 200-500 verified agricultural Q&As covering crop care, pest/disease management, government schemes, and weather/seasonal topics

**FR3:** System shall display icon-based navigation with universal visual symbols for main categories (crops, pests, weather, government schemes, market prices) optimized for low-literacy users

**FR4:** System shall provide voice input capability using Web Speech API for Chrome/Edge browsers to enable hands-free queries

**FR5:** System shall provide text-to-speech output using Web Speech Synthesis API to read answers aloud in Hindi

**FR6:** System shall implement service worker caching to enable offline access to FAQ database for at least 60% of common queries

**FR7:** System shall require zero registration for initial access, with optional profile creation for saving preferences in Phase 2

**FR8:** System shall display source attribution for every answer (agricultural university, government documentation, expert verification)

**FR9:** System shall provide 5-star rating mechanism with optional comment field for feedback after each answer

**FR10:** System shall track usage analytics including query topics, session duration, return users, satisfaction scores, and offline cache hit rate

**FR11:** System shall support photo upload functionality for crop disease/pest identification via web interface

**FR12:** System shall integrate with Kindwise Plant ID API or AgriGuard for AI-powered image recognition of crop diseases, pests, and nutrient deficiencies

**FR13:** System shall display confidence scores for image recognition results and request additional photos if confidence <70%

**FR14:** System shall provide specific treatment recommendations with actionable next steps based on identified crop issues

**FR15:** System shall implement full-text search capability across FAQ database with Hindi language support

**FR16:** System shall display "last verified date" for time-sensitive content (government schemes, seasonal advice)

**FR17:** System shall support both tap-based navigation and voice query pathways to accommodate different user preferences

**FR18:** System shall implement graceful degradation when connectivity fails, clearly indicating offline vs online features

**FR19:** System shall collect pilot data including farmer questions, response times, satisfaction feedback, and usage patterns

**FR20:** System shall provide admin interface for FAQ content management (create, update, verify, deprecate)

## Non-Functional Requirements

**NFR1:** Page load time must be <3 seconds on 3G connection, target <2 seconds on 4G

**NFR2:** Time to interactive must be <5 seconds on budget Android devices with 2GB RAM

**NFR3:** Platform must work on Android 6.0+ devices (covering 90%+ of rural farmer smartphones)

**NFR4:** Platform must function on budget smartphones (₹5,000-10,000 price range, 3-4 years old)

**NFR5:** Session data usage must average <500KB, with <5MB per day for active users

**NFR6:** Offline cache storage footprint must be <10MB to accommodate limited smartphone storage

**NFR7:** System uptime must be ≥99.5% during operational hours

**NFR8:** Query response time must be <2 seconds for cached answers, <5 seconds for dynamic queries

**NFR9:** Platform must support responsive design across mobile (primary), tablet, and desktop form factors

**NFR10:** Voice API must provide graceful fallback to text input when speech recognition fails or is unavailable

**NFR11:** Image recognition accuracy must be >75% validated against agricultural expert review

**NFR12:** False positive rate for image recognition must be <5% to prevent harmful treatment recommendations

**NFR13:** Infrastructure costs must stay within ₹500-2,000/month budget for Phase 1 using free tier services

**NFR14:** Platform must use only free/open-source technologies with no proprietary licensing fees

**NFR15:** Content updates must propagate to users within 24 hours via service worker update mechanism

**NFR16:** Analytics data collection must comply with minimal data collection principles and DPDP Act 2023

**NFR17:** All production traffic must use HTTPS with Let's Encrypt SSL certificates

**NFR18:** FAQ database must support concurrent read access for 100+ simultaneous users without performance degradation

**NFR19:** Voice message files for WhatsApp pilot must be <500KB each for fast delivery on slow connections

**NFR20:** Platform must support browser back button and deep linking for direct access to specific FAQ topics

---
