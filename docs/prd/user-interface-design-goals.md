# User Interface Design Goals

## Overall UX Vision

AKM's user experience prioritizes **speed, simplicity, and accessibility** over feature richness or visual sophistication. The interface design philosophy is "efficiency over elegance" - farmers need answers in under 30 seconds, not beautiful animations or complex interactions.

**Core UX Principles:**

1. **Visual-First with Voice Enhancement** - Icon-based navigation serves as the primary interaction model, with voice input as an optional accelerator for experienced users or hands-free field use
2. **Zero Learning Curve** - Universal symbols and familiar mobile patterns (tap, swipe, back button) require no training or onboarding
3. **Progressive Disclosure** - Start simple (main categories), reveal complexity only when needed (subcategories, filters, advanced search)
4. **Respectful of Time** - Every interaction optimized to minimize taps/time to answer; no forced registration, splash screens, or marketing interruptions
5. **Trustworthy & Authoritative** - Clean, credible design language that signals reliability without looking governmental/bureaucratic (avoid intimidation)
6. **Offline-Aware** - Clear visual indicators of online/offline status, graceful degradation, proactive caching messages

**Emotional Goals:**
- Farmers should feel **confident** (this is the right answer, I can trust it)
- Farmers should feel **efficient** (I got my answer quickly, didn't waste time)
- Farmers should feel **capable** (I can use this without help, despite low digital literacy)

## Key Interaction Paradigms

**1. Icon-Based Category Navigation**
- Home screen displays 5-6 large, tappable category icons (Crops, Pests, Weather, Government Schemes, Market Prices)
- Icons must be culturally appropriate and universally understood by low-literacy users
- Text labels below icons in large, readable Hindi font (18-20pt minimum)
- Tapping category reveals subcategories or common questions as large buttons

**2. Voice Query Shortcut**
- Persistent microphone icon in top-right corner (always visible, always accessible)
- Single tap activates voice input with visual feedback (waveform animation, "Listening..." text)
- Voice query bypasses navigation hierarchy, directly searches FAQ database
- Text transcript displayed for confirmation/editing before search
- Graceful fallback to text input if voice recognition fails

**3. Search-First Alternative Path**
- Prominent search bar at top of home screen (alternative to icon navigation)
- Supports both text typing and voice input within search field
- Auto-suggest/auto-complete based on FAQ database questions
- Fuzzy matching for spelling errors or phonetic Hindi input

**4. Rapid Feedback Loop**
- Every answer displays 5-star rating immediately below content
- Optional "Did this help?" thumbs up/down for quick feedback
- Single tap records feedback, no modal dialogs or forced comments
- Visual confirmation ("Thank you!") then auto-dismisses

**5. Offline Mode Transparency**
- Persistent offline indicator badge (cloud icon with slash) when disconnected
- FAQ content loads normally from cache, image recognition shows "Requires internet connection" placeholder
- Background sync icon appears when reconnected, indicating content updates downloading

## Core Screens and Views

**1. Home Screen (Landing Page)**
- Large category icon grid (2-3 columns depending on screen width)
- Search bar at top
- Voice input shortcut (microphone icon, top-right)
- Optional: Featured/trending question of the day
- Minimal header with AKM logo/name, no hamburger menus or complex navigation

**2. Category View**
- Breadcrumb navigation (Home > Crops) for context
- List or grid of subcategories or common questions
- Each item as large, tappable button with icon + text
- "Can't find your question?" link to search at bottom

**3. Answer Display Page**
- Question at top as heading (confirms farmer found right answer)
- Source attribution badge (e.g., "Verified by: Indian Agricultural Research Institute")
- Answer content in clear, readable Hindi (16pt+ font, short paragraphs)
- "Listen" button to trigger text-to-speech
- Actionable next steps highlighted in colored box
- Last verified date for time-sensitive content
- 5-star rating + optional comment field at bottom
- "Related questions" links at bottom

**4. Image Upload/Diagnosis Screen**
- Simple "Take Photo" or "Upload Photo" large buttons
- Camera preview with guidance overlay ("Center leaf in frame")
- After upload: Loading indicator with encouraging message ("Analyzing your photo...")
- Results: Identified disease/pest name, confidence %, photo thumbnail
- Treatment recommendations with actionable steps
- "Not correct? Upload better photo" option

**5. Search Results Page**
- Query displayed at top ("You searched for: tomato blight")
- Ranked list of matching FAQ entries (question preview + snippet)
- Number of results shown
- Option to refine search or switch to voice

**6. Offline Mode Screen**
- Accessed when user tries online-only feature while offline
- Friendly message: "This feature needs internet connection"
- List of what IS available offline (FAQ browsing, cached answers)
- "Try again when connected" button

## Accessibility: WCAG AA

**AKM commits to WCAG 2.1 Level AA compliance** to ensure accessibility for farmers with varying abilities:

- **Color contrast:** Minimum 4.5:1 ratio for normal text, 3:1 for large text/icons
- **Touch targets:** Minimum 44x44 CSS pixels for all tappable elements (accommodates imprecise taps, older hands)
- **Text sizing:** Support browser zoom up to 200% without horizontal scrolling
- **Alternative text:** All icons have text labels, all images have alt text
- **Keyboard navigation:** Full functionality without mouse/touch (for future desktop use)
- **Voice interface:** Provides alternative input modality for low-literacy users
- **Error messages:** Clear, specific guidance on how to fix issues (not just "Error occurred")

**Beyond WCAG:**
- Field usability: High contrast for bright sunlight readability
- Simple language: Avoid jargon, use farmer-familiar terms
- No time limits: No auto-logout or time-pressured interactions

## Branding

**Design Philosophy: "Trustworthy Simplicity"**

AKM's visual identity should convey **credibility, accessibility, and farmer-centricity** without appearing governmental (which can intimidate) or corporate-commercial (which erodes trust).

**Visual Language:**
- **Color Palette:**
  - Primary: Deep Green (#2D5016) - agriculture, growth, nature
  - Secondary: Warm Orange (#FF8C42) - sun, energy, approachability
  - Neutral: Soft Cream (#F5F1E8) - earth, simplicity
  - Accent: Sky Blue (#87CEEB) - water, weather, clarity
- **Typography:**
  - Sans-serif font optimized for Hindi (Noto Sans Devanagari or similar)
  - High x-height for readability on small screens
  - Bold weights for headings, regular for body
- **Iconography:**
  - Simple, filled (not outlined) icons for clarity
  - Culturally resonant symbols (avoid Western metaphors)
  - Test with farmers for comprehension before finalizing
- **Imagery:**
  - Real farmer photos (not stock), showing diversity of Indian agriculture
  - Minimal use - prioritize text and icons over decorative images
- **Tone:**
  - Respectful, knowledgeable, helpful (like a trusted extension officer)
  - No condescension or overly formal language

**Logo/Name Display:**
- Simple text logo "AKM - Agri Knowledge Mentor" with small leaf icon
- Prominent on home screen, minimal header on other pages
- No animated splash screens or loading brand experiences

## Target Device and Platforms: Web Responsive (Mobile-First)

**Primary Target: Mobile Web (90% of usage)**
- Android smartphones, Chrome browser (85% market share)
- Budget devices: Rs 5,000-10,000, 2-4 years old
- Screen sizes: 4.5" - 6.5" (480x800 to 1080x1920 resolution)
- Android 6.0+ operating system

**Secondary Support: Tablet and Desktop Web**
- Responsive layout adapts to larger screens
- Same functionality, optimized for occasional use by extension officers or family members

**No Native Apps:**
- Progressive Web App (PWA) provides "Add to Home Screen" for app-like experience
- Avoids Google Play Store submission, update delays, download friction
- Web-first enables rapid iteration based on user feedback

**Browser Compatibility:**
- Chrome (primary): Full feature support including Web Speech API
- Firefox, Edge, Safari: Core functionality, voice input may degrade gracefully to text
- Opera Mini: Basic functionality, no voice features

**Network Conditions:**
- Optimized for 2G/3G (4G not guaranteed in rural areas)
- Progressive enhancement: Core features work on slow connections, enhanced features load when bandwidth available
- Offline-first architecture: Service workers cache critical content

---
