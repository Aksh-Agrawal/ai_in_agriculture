# Epic 3: Image Recognition - AI-Powered Crop Diagnosis

## Epic Overview

**Epic ID:** EPIC-3
**Epic Name:** Image Recognition - AI-Powered Crop Diagnosis
**Epic Owner:** Product Manager John
**Status:** Ready for Planning (Pending Epic 2 Completion)
**Priority:** High (Phase 1, Month 4)
**Timeline:** Weeks 11-16 (developed in parallel with Epic 2 weeks 7-12, launched in Month 4)

---

## Epic Goal

Integrate AI-powered image recognition enabling farmers to upload crop photos for disease/pest identification with treatment recommendations. Transform diagnostic accuracy from verbal descriptions (often inaccurate) to visual analysis (precise). Differentiate AKM from text-only agricultural platforms.

**Success Criteria:**
- Image upload and diagnosis workflow completes in <30 seconds on 3G connection
- AI identification accuracy >75% validated against agricultural expert review
- False positive rate <5% to prevent harmful treatment recommendations
- Confidence threshold logic (>70%) prevents low-quality diagnoses
- Treatment database contains verified recommendations for top 30-50 crop diseases/pests
- 200+ farmers use photo diagnosis feature in first month post-launch
- 70%+ satisfaction rate with diagnosis accuracy (farmer feedback)
- Kindwise API usage stays within free tier (100 requests/day) or budget ($20/month paid tier)

---

## Value Delivered

### Business Value
- **Market differentiation:** Image recognition sets AKM apart from text-only FAQ platforms
- **Increased engagement:** Photo diagnosis drives repeat visits (farmers revisit for seasonal pest/disease issues)
- **Data goldmine:** Image uploads reveal real crop issues farmers face, inform FAQ expansion
- **Revenue potential (Phase 2+):** Foundation for premium features (bulk diagnoses for extension officers, treatment product affiliate links)
- **Expert network validation:** Treatment database establishes AKM as authoritative source, builds partnerships with agricultural universities

### User Value
- **Diagnostic accuracy:** Visual analysis beats verbal descriptions (farmers often can't describe symptoms accurately)
- **Time savings:** 30-second photo diagnosis vs hours/days waiting for extension officer visit
- **Actionable treatment:** Specific chemical/organic treatment recommendations, not generic advice
- **Confidence building:** Confidence score + photo confirmation gives farmers certainty before treatment investment
- **Preventive action:** Early detection via photos enables faster intervention, reduces crop loss

### Technical/Strategic Value
- **AI integration foundation:** Establishes pattern for future AI features (weather prediction, yield estimation)
- **API architecture validation:** Tests backend scalability for resource-intensive operations
- **Image storage infrastructure:** CDN and compression patterns reusable for future media features
- **Quality monitoring:** Confidence scoring and human escalation patterns applicable to other AI features

---

## Existing System Context

**Current State (Epic 2 Complete):**
- Production web platform deployed at akm.agriknowledge.in
- 200+ FAQ database with PostgreSQL full-text search
- Icon-based navigation with 6 categories (Crops, Pests, Weather, Schemes, Market, Equipment)
- Mobile-first responsive design optimized for budget Android devices
- Service worker offline caching for 60%+ of FAQs
- Analytics tracking usage, satisfaction, performance metrics
- Admin interface for FAQ content management

**Integration Points:**

**Epic 2 Outputs (Prerequisites):**
- Production platform URL and hosting infrastructure
- PostgreSQL database with schema ready for treatments table
- API architecture supporting multipart/form-data for image uploads
- Image storage configured (Cloudflare R2 or MinIO)
- Frontend navigation with 7th icon slot reserved for "Photo Diagnosis"
- Analytics system ready to track image recognition metrics

**Epic 1 Data (Informs This Epic):**
- Pest/disease question frequency from pilot (prioritizes treatment database)
- Farmer diagnostic challenges (validates image recognition value proposition)
- Regional crop/pest patterns (focuses treatment database on local issues)

**New Technology Stack Components:**

**Image Recognition:**
- Kindwise Plant ID API (start with free tier: 100 requests/day, $20/month for 500/day)
- Alternative: PlantNet API or custom TensorFlow model (Phase 2 if Kindwise insufficient)

**Image Processing:**
- Sharp (Node.js) or Pillow (Python) for image compression/resizing
- WebP conversion with JPEG fallback
- Max upload size: 5MB, compressed to <500KB before storage

**Storage:**
- Cloudflare R2 (free tier: 10GB storage, 10 million read requests/month)
- OR MinIO (self-hosted on backend server if budget constrained)
- CDN: Cloudflare for fast image delivery

---

## Epic Description

### What's Being Built

An end-to-end AI-powered crop disease/pest diagnosis system integrated into the existing AKM web platform. Farmers can photograph affected crops, receive instant AI identification with confidence scores, and access verified treatment recommendations.

**Key Components:**

**1. Frontend Image Upload Interface (Story 3.1)**
- 7th category icon: "फोटो जांच" (Photo Diagnosis) with camera icon
- Upload screen with "Take Photo" and "Upload Photo" buttons
- Camera integration with guidance overlay ("Center leaf in frame", "Use good lighting")
- Image preview and confirmation before diagnosis
- Upload progress indicator (uploading + analyzing states)

**2. Backend AI Integration (Story 3.2)**
- Kindwise Plant ID API integration
- Image upload endpoint: `POST /api/v1/diagnose` (multipart/form-data)
- Image preprocessing: Compression, format conversion, validation
- API response parsing: Extract disease/pest name, confidence score, description
- Error handling: API rate limits, invalid images, service unavailable

**3. Diagnosis Results Display (Story 3.3)**
- Identified disease/pest name in Hindi (translated from English API response)
- Confidence percentage with color-coded visual indicator:
  - >80%: Green (High confidence)
  - 70-80%: Yellow (Medium confidence)
  - <70%: Red (Low confidence - request better photo)
- Uploaded photo thumbnail for reference
- Detailed disease/pest description and symptoms
- Treatment recommendations with actionable steps (from Story 3.4 database)
- "Not correct? Upload better photo" option for low confidence results

**4. Treatment Recommendation Database (Story 3.4)**
- PostgreSQL table: `treatments` linked to disease/pest IDs
- 30-50 verified treatment protocols for common regional diseases/pests
- Organic and chemical treatment options (farmer preference)
- Specific product names, application rates, safety precautions
- Prevention tips and early detection signs
- Source attribution (agricultural university, expert verification)

**5. Confidence Threshold & Human Escalation (Story 3.5)**
- Confidence logic: >70% show results, <70% request better photo or suggest expert
- Clear disclaimers: "AI suggestion - verify with expert for critical decisions"
- "Consult Expert" button (Phase 2: links to agricultural extension officer contact)
- Logging all diagnoses for quality review
- Farmer feedback: "Was this diagnosis correct?" (thumbs up/down)

**6. Image Recognition Analytics (Story 3.6)**
- Tracking: Total diagnoses, success rate, confidence score distribution
- Monitoring: API usage and costs (optimize free tier, plan for paid)
- Content prioritization: Most common diseases/pests diagnosed → expand treatment database
- Quality monitoring: "Not correct" feedback → identify systematic misidentifications
- Monthly reporting: Feature adoption, accuracy, cost-benefit analysis

### How It Integrates

**Inputs:**
- Epic 2 web platform infrastructure (hosting, database, API, frontend)
- Epic 1 pest/disease question frequency data (prioritizes treatment database)
- Agricultural expert knowledge (treatment verification)
- Kindwise Plant ID API (AI disease/pest identification)

**Outputs:**
- Production photo diagnosis feature accessible at akm.agriknowledge.in/diagnose
- Treatment database with 30-50 verified protocols
- Analytics dashboard showing image recognition usage and accuracy
- Farmer trust in AKM as comprehensive agricultural knowledge source (FAQs + AI diagnosis)
- Foundation for Phase 2 AI features (e.g., nutrient deficiency detection, growth stage prediction)

**Dependencies:**
- Epic 2 completion (platform, database, hosting, analytics)
- Kindwise API account and authentication key
- Image storage setup (Cloudflare R2 or MinIO)
- Agricultural experts for treatment verification
- Farmers available for usability and accuracy testing

---

## Stories

### Story 3.1: Image Upload Interface & Camera Integration

**As a** Farmer,
**I want to** easily take or upload photos of my crops from my phone,
**so that** I can get AI-powered diagnosis of diseases or pests.

**Acceptance Criteria:**

1. Add 7th category icon to homepage (from Epic 2 Story 2.4):
   - Icon: Camera or leaf with magnifying glass 🔍🌿
   - Label: "फोटो जांच" (Photo Diagnosis)
   - Position: 7th icon in grid (after Equipment category)
   - Tap navigates to `/diagnose` route
2. Create image upload screen (`/diagnose`):
   - Heading: "फसल रोग/कीट पहचान" (Crop Disease/Pest Identification)
   - Instructions: "अपनी फसल की स्पष्ट तस्वीर लें या अपलोड करें" (Take or upload clear photo of your crop)
   - Two large buttons:
     - **"कैमरा से फोटो लें"** (Take Photo) - Opens camera
     - **"गैलरी से फोटो चुनें"** (Choose from Gallery) - Opens file picker
3. Integrate device camera API:
   - Use HTML `<input type="file" accept="image/*" capture="environment">`
   - Camera preview (if supported by browser)
   - Capture button to take photo
   - Retake option if photo not satisfactory
4. Add guidance overlay for optimal photo quality:
   - Before capture: Show example good/bad photos
   - Instructions:
     - "पत्ती को फ्रेम के बीच में रखें" (Center leaf in frame)
     - "अच्छी रोशनी में फोटो लें" (Use good lighting)
     - "प्रभावित हिस्से को स्पष्ट दिखाएं" (Show affected area clearly)
     - "एक ही पत्ती/भाग की तस्वीर लें" (Focus on single leaf/part)
   - Visual: Green frame overlay on camera view to guide framing
5. Support image file selection from gallery:
   - File picker opens phone gallery
   - Filter: Images only (JPEG, PNG, HEIC)
   - Preview selected image before upload
6. Validate image format and size:
   - Accepted formats: JPEG, PNG, WebP, HEIC (convert HEIC to JPEG server-side)
   - Max size: 5MB (show error if exceeded: "फोटो बहुत बड़ी है। 5MB से छोटी फोटो चुनें")
   - Min dimensions: 300x300 pixels (too small = poor diagnosis)
7. Image preview and confirmation:
   - Show uploaded/captured image in preview
   - Buttons:
     - **"जांच शुरू करें"** (Start Diagnosis) - Proceeds to upload
     - **"दूसरी फोटो लें"** (Retake Photo) - Returns to camera/gallery
8. Upload progress indicator:
   - Show while uploading image to server:
     - Progress bar or spinner
     - Text: "फोटो अपलोड हो रही है..." (Uploading photo...)
   - Then show while analyzing:
     - Animated analysis indicator (AI brain icon, pulsing)
     - Encouraging text: "आपकी फोटो का विश्लेषण हो रहा है..." (Analyzing your photo... This may take 10-20 seconds)
9. Test on multiple Android devices and browsers:
   - Devices: Samsung, Xiaomi, Oppo (different camera APIs)
   - Browsers: Chrome (primary), Firefox, Edge
   - Test: Camera capture works, gallery selection works, file size limits enforced

**Story Points:** 8
**Priority:** Critical (Core image recognition UX)

---

### Story 3.2: Kindwise API Integration & Disease Identification

**As a** Developer,
**I want to** integrate Kindwise Plant ID API for crop disease/pest identification,
**so that** farmers receive accurate AI-powered diagnosis from their photos.

**Acceptance Criteria:**

1. Set up Kindwise API account:
   - Sign up at kindwise.com (Plant ID API)
   - Obtain API key for authentication
   - Start with free tier: 100 requests/day (sufficient for pilot testing)
   - Document upgrade path: $20/month for 500 requests/day if needed
2. Implement backend endpoint to receive image:
   - Endpoint: `POST /api/v1/diagnose`
   - Accept: `multipart/form-data` with image file
   - Validate:
     - File size <5MB
     - File type: JPEG, PNG, WebP, HEIC
     - Image dimensions >300x300 pixels
   - Return 400 Bad Request if validation fails
3. Image preprocessing before Kindwise API call:
   - Compress image if >1MB: Use Sharp (Node.js) or Pillow (Python)
   - Target: <500KB compressed size (balance quality vs API speed)
   - Convert HEIC to JPEG (Kindwise may not support HEIC)
   - Resize if >2000px width/height (maintain aspect ratio)
4. Call Kindwise Plant ID API:
   - API endpoint: `POST https://api.kindwise.com/api/v1/identification`
   - Headers: `Authorization: Api-Key {API_KEY}`, `Content-Type: multipart/form-data`
   - Body: Image file + parameters (health assessment enabled)
   - Timeout: 30 seconds (Kindwise processing can be slow)
5. Parse API response to extract key data:
   - **Disease/Pest Name:** `suggestions[0].name` (top result)
   - **Confidence Score:** `suggestions[0].probability` (0.0 to 1.0, convert to percentage)
   - **Description:** `suggestions[0].details.description` (disease symptoms, cause)
   - **Suggested Treatment:** `suggestions[0].details.treatment` (if available from API)
   - **Common Names:** `suggestions[0].details.common_names` (local language names)
   - **Image URL:** Store uploaded image for reference in results
6. Handle API errors gracefully:
   - **Rate limit exceeded (429):** Return: "दैनिक सीमा समाप्त। कल पुनः प्रयास करें" (Daily limit reached. Try again tomorrow)
   - **Invalid image (400):** Return: "फोटो स्पष्ट नहीं है। बेहतर फोटो लें" (Photo unclear. Take better photo)
   - **Service unavailable (500/503):** Return: "सेवा अस्थायी अनुपलब्ध। बाद में प्रयास करें" (Service temporarily unavailable. Try later)
   - **Timeout (30s):** Return: "विश्लेषण में देरी। पुनः प्रयास करें" (Analysis delayed. Try again)
7. Implement fallback message for unsupported crops or low-quality images:
   - If no results (empty `suggestions` array): "हम इस फोटो को पहचान नहीं सके। बेहतर रोशनी में स्पष्ट फोटो लें" (We couldn't identify this photo. Take clear photo in better light)
   - If confidence <30%: "पहचान अनिश्चित। दूसरी फोटो लें या विशेषज्ञ से संपर्क करें" (Identification uncertain. Take another photo or consult expert)
8. Track API usage to stay within free tier:
   - Log each API call: Timestamp, success/failure, confidence score
   - Monitor daily request count (alert if approaching 80% of free tier limit: 80 requests/day)
   - Story 3.6 analytics dashboard shows API usage trends
9. Store diagnosis results in database:
   - Table: `diagnoses` (id, user_fingerprint, image_url, disease_name, confidence_score, api_response_json, created_at, farmer_feedback)
   - Enables quality monitoring and accuracy tracking (Story 3.6)
10. Test with diverse crop images:
    - Disease examples: Wheat rust, tomato blight, rice blast, cotton bollworm
    - Pest examples: Aphids, whiteflies, armyworms
    - Lighting conditions: Bright sunlight, shade, indoor
    - Image quality: High-res phone camera, low-res older phone
    - Measure: Accuracy vs agricultural expert manual identification

**Story Points:** 13
**Priority:** Critical (Core AI integration)

---

### Story 3.3: Diagnosis Results Display & Treatment Recommendations

**As a** Farmer,
**I want to** see identified disease/pest with confidence score and treatment recommendations,
**so that** I know what's wrong and what action to take.

**Acceptance Criteria:**

1. Display identified disease/pest name in Hindi:
   - Translate English API response to Hindi (use translation dictionary or Google Translate API)
   - Example: "Yellow Rust" → "पीला रतुआ"
   - Format: Large heading (24-28pt), bold, primary color (#2D5016)
   - Show common Hindi name if available (from Kindwise API or manual mapping)
2. Show confidence percentage with visual indicator:
   - Percentage: "विश्वास स्तर: 85%" (Confidence level: 85%)
   - Color-coded badge:
     - **>80%: Green** "उच्च" (High confidence)
     - **70-80%: Yellow/Orange** "मध्यम" (Medium confidence)
     - **<70%: Red** "कम" (Low confidence)
   - Icon: ✓ (checkmark) for high, ⚠ (warning) for medium/low
3. Display uploaded photo thumbnail for reference:
   - Position: Below disease name, aligned left or centered
   - Size: 200x200px thumbnail (tap to view full-size in modal)
   - Caption: "आपकी फोटो" (Your photo)
   - Allows farmer to verify AI analyzed correct part of crop
4. Show detailed description of disease/pest and symptoms:
   - Source: Kindwise API description OR custom description from treatments database (Story 3.4)
   - Format: 2-3 short paragraphs, simple Hindi, 16-18pt font
   - Content:
     - What is this disease/pest? (brief intro)
     - Common symptoms to look for
     - How it spreads
     - Risk to crop yield if untreated
5. Provide specific treatment recommendations with actionable steps:
   - Source: Treatments database (Story 3.4), NOT Kindwise API (API treatment too generic)
   - Format: Numbered list or step-by-step instructions
   - Content:
     - **Immediate action:** "24 घंटे में [फफूंदनाशक/कीटनाशक] का छिड़काव करें" (Spray [fungicide/pesticide] within 24 hours)
     - **Product recommendations:** Specific chemical names and brands (e.g., "Mancozeb 75% WP @ 2g/liter")
     - **Application method:** How to mix, spray technique, safety precautions
     - **Follow-up:** Monitor for 7 days, repeat if needed
     - **Prevention:** Steps to prevent recurrence
6. Include organic and chemical treatment options:
   - **Section 1: रासायनिक उपचार** (Chemical Treatment) - Fast-acting, commonly used
   - **Section 2: जैविक उपचार** (Organic Treatment) - Eco-friendly, slower but safer
   - Farmer chooses based on preference, availability, certification (organic farming)
   - Example:
     - Chemical: "Mancozeb @ 2g/liter + Carbendazim @ 1g/liter"
     - Organic: "Neem oil @ 5ml/liter + Trichoderma spray"
7. Add "Not correct? Upload better photo" option for low confidence:
   - Show if confidence <70%: Prominent orange/red banner at top
   - Text: "पहचान अनिश्चित है। बेहतर फोटो लें या विशेषज्ञ से परामर्श करें" (Identification uncertain. Take better photo or consult expert)
   - Button: **"दूसरी फोटो अपलोड करें"** (Upload another photo) - Returns to Story 3.1 upload screen
8. Add disclaimer about AI limitations:
   - Position: Bottom of page, small italic text
   - Text: "⚠ यह AI सुझाव है। महत्वपूर्ण निर्णयों के लिए कृषि विशेषज्ञ से सत्यापित करें" (This is an AI suggestion. Verify with agricultural expert for critical decisions)
9. Show "Was this diagnosis correct?" feedback (Story 3.5):
   - Thumbs up/down: "क्या यह पहचान सही है?" (Is this identification correct?)
   - Collect feedback for accuracy monitoring (Story 3.6)
10. Related FAQs section at bottom:
    - Show 3-5 related FAQs from Epic 2 database
    - Example: If wheat rust diagnosed, show FAQs about wheat disease prevention, fungicide application, etc.
11. Performance requirements:
    - Page load <2 seconds after API response received
    - Image thumbnail lazy-loaded
    - Works on budget Android devices (tested in Story 3.1)

**Story Points:** 13
**Priority:** Critical (Core user experience for diagnosis results)

---

### Story 3.4: Treatment Recommendation Database

**As a** Content Lead,
**I want to** create database of treatment recommendations for common crop diseases/pests,
**so that** farmers receive verified, actionable advice beyond API identification.

**Acceptance Criteria:**

1. Design treatments database table:
   ```sql
   CREATE TABLE treatments (
     id SERIAL PRIMARY KEY,
     disease_pest_name_en VARCHAR(255) NOT NULL,  -- Matches Kindwise API response
     disease_pest_name_hi VARCHAR(255) NOT NULL,  -- Hindi translation
     category VARCHAR(50) NOT NULL,  -- 'disease' or 'pest'
     affected_crops TEXT[],  -- ['wheat', 'rice', 'barley']
     description_hi TEXT NOT NULL,  -- Disease/pest description in Hindi
     symptoms_hi TEXT NOT NULL,  -- Symptoms to look for
     chemical_treatment_hi TEXT NOT NULL,  -- Step-by-step chemical treatment
     organic_treatment_hi TEXT,  -- Step-by-step organic treatment (optional)
     prevention_tips_hi TEXT,  -- Prevention and early detection
     source VARCHAR(500) NOT NULL,  -- Attribution (e.g., 'ICAR', 'State Agricultural University')
     source_url TEXT,  -- Reference URL if available
     verified_by VARCHAR(255),  -- Expert name/title
     verified_date DATE,  -- Last verification date
     created_at TIMESTAMP DEFAULT NOW(),
     updated_at TIMESTAMP DEFAULT NOW()
   );
   ```
2. Research and compile treatment recommendations for top 30-50 diseases/pests:
   - Prioritize based on:
     - Epic 1 pilot data: Most frequent pest/disease questions
     - Regional importance: Common issues in target area (from village champion input)
     - Crop coverage: Ensure major crops represented (wheat, rice, cotton, vegetables)
   - Target:
     - **Diseases:** 20-25 (fungal, bacterial, viral)
     - **Pests:** 20-25 (insects, mites, nematodes)
3. Document organic and chemical treatment options:
   - **Chemical treatment:**
     - Specific product names (generic + brand examples)
     - Application rates (e.g., "Mancozeb 75% WP @ 2g/liter water")
     - Mixing instructions
     - Spray timing (morning/evening, growth stage)
     - Frequency (1st spray, repeat after X days)
     - Safety precautions (PPE, re-entry interval, PHI)
   - **Organic treatment:**
     - Botanical pesticides (neem, garlic, chili extract)
     - Biological control (Trichoderma, Bt, predator insects)
     - Cultural practices (crop rotation, field sanitation)
     - Application methods
4. Include prevention tips and early detection signs:
   - Prevention:
     - Resistant varieties to plant
     - Crop rotation recommendations
     - Field hygiene (remove crop residue, weeds)
     - Optimal sowing time to avoid peak pest pressure
   - Early detection:
     - Visual symptoms to watch for (leaf spots, yellowing, wilting)
     - When to scout (growth stages most vulnerable)
     - Monitoring tools (pheromone traps, sticky traps)
5. Verify all recommendations with agricultural experts:
   - Sources:
     - Indian Council of Agricultural Research (ICAR) recommendations
     - State Agricultural University extension guides
     - Government pesticide databases (CIB&RC approved chemicals)
     - Agricultural extension officers (local verification)
   - Document source for every treatment protocol
6. Store treatments in database with Hindi translations:
   - Use GPT-4 or manual translation for English → Hindi
   - Review translations with native Hindi speaker (ensure agricultural terminology correct)
   - Test readability with low-literacy farmers (same as Epic 2 FAQ testing)
7. Link treatments to disease/pest identifiers from Kindwise API:
   - Map Kindwise disease names to treatment records
   - Example: Kindwise returns "Yellow Rust" → Match to `treatments.disease_pest_name_en = 'Yellow Rust'`
   - Handle synonyms: "Late Blight" = "Phytophthora Blight" (use fuzzy matching or alias table)
8. Support multiple treatment options per disease:
   - Farmer choice based on:
     - Availability (what's sold locally)
     - Preference (organic vs chemical)
     - Cost (budget-friendly vs premium)
     - Severity (light infestation vs severe outbreak)
   - Display both chemical and organic in Story 3.3, farmer selects
9. Admin interface for treatment management (extend Epic 2 Story 2.13):
   - Add CRUD operations for treatments table
   - Allow Content Manager to add/edit treatments without developer
10. Quality standards:
    - Actionable: Specific steps, not vague advice ("spray fungicide" → "Mancozeb 2g/liter, spray 100-150 liters/acre")
    - Safe: Include safety warnings (PPE, PHI, toxicity ratings)
    - Current: Verify all chemical recommendations are currently approved (CIB&RC database)
    - Regional: Focus on treatments available in target region

**Story Points:** 21 (highest effort - research, verification, translation)
**Priority:** High (Critical for treatment quality, can parallelize with Stories 3.1-3.2)

---

### Story 3.5: Confidence Threshold & Human Escalation

**As a** Product Manager,
**I want to** implement confidence threshold logic with human expert escalation,
**so that** farmers don't receive incorrect diagnosis that could harm crops.

**Acceptance Criteria:**

1. Define confidence threshold logic:
   - **>70% confidence:** Show full diagnosis and treatment (Story 3.3 standard display)
   - **<70% confidence:** Show one of:
     - **Option A:** Request better photo: "पहचान अनिश्चित। बेहतर रोशनी में स्पष्ट फोटो लें" (Identification uncertain. Take clear photo in better light)
     - **Option B:** Suggest expert consultation: "हम सुनिश्चित नहीं हैं। कृषि विशेषज्ञ से परामर्श करें" (We're not sure. Consult agricultural expert)
   - **Kindwise returns no results:** "हम इस फोटो को पहचान नहीं सके। फसल का प्रभावित हिस्सा स्पष्ट दिखाएं" (We couldn't identify this photo. Show affected part clearly)
2. Display clear disclaimers about AI limitations:
   - On all diagnosis result pages (regardless of confidence):
     - Header disclaimer: "⚠ AI सुझाव - महत्वपूर्ण निर्णयों के लिए विशेषज्ञ से सत्यापित करें" (AI suggestion - verify with expert for critical decisions)
   - For medium confidence (70-80%):
     - Additional warning: "⚠ मध्यम विश्वास। यदि संभव हो तो विशेषज्ञ से पुष्टि करें" (Medium confidence. Confirm with expert if possible)
   - For low confidence (<70%):
     - Strong warning: "❌ कम विश्वास। उपचार से पहले विशेषज्ञ से अवश्य परामर्श करें" (Low confidence. MUST consult expert before treatment)
3. Implement "Consult Expert" button:
   - **Phase 1 (MVP):** Static information page
     - Button text: "विशेषज्ञ से संपर्क करें" (Contact Expert)
     - Links to: `/contact-expert` page
     - Page content:
       - Nearest Krishi Vigyan Kendra (KVK) locator instructions
       - State agricultural helpline numbers (generic list)
       - How to find local extension officer
       - AKM WhatsApp group link (for community help)
   - **Phase 2 (Future):** Live expert consultation
     - Direct chat with agricultural extension officers
     - Expert review queue for low-confidence diagnoses
     - Video call option for complex cases
4. Track low-confidence cases for analysis:
   - Log to `diagnoses` table: All diagnoses with confidence <70%
   - Analytics query (Story 3.6):
     - What % of diagnoses are low confidence?
     - Which diseases/pests most often misidentified?
     - Are low-confidence cases due to poor photo quality or API limitations?
   - Use insights to:
     - Improve photo guidance in Story 3.1
     - Identify need for better AI model (switch from Kindwise to custom model)
     - Expand treatment database with edge cases
5. Log all diagnoses for quality review:
   - Table: `diagnoses` (from Story 3.2)
   - Weekly review by Content Lead or agricultural expert:
     - Sample 20-30 random diagnoses
     - Verify accuracy against farmer feedback (thumbs up/down)
     - Identify systematic errors (e.g., always misidentifies X as Y)
   - Continuous improvement: Update Kindwise API parameters or switch to better API
6. Add farmer feedback option to confirm/correct diagnosis:
   - After showing results (Story 3.3), ask:
     - "क्या यह पहचान सही है?" (Is this identification correct?)
     - Thumbs up 👍 (Correct) | Thumbs down 👎 (Incorrect)
   - If thumbs down, optional follow-up:
     - "यह वास्तव में क्या है?" (What is it actually?)
     - Dropdown: List of common diseases/pests (top 50)
     - OR text input: Free-form farmer correction
   - Use farmer corrections to:
     - Calculate diagnosis accuracy rate (Story 3.6)
     - Train future custom AI model (Phase 2)
     - Identify Kindwise API weaknesses
7. Confidence score transparency:
   - Always show confidence score to farmer (builds trust)
   - Explain what it means:
     - >80%: "AI बहुत आश्वस्त है" (AI is very confident)
     - 70-80%: "AI काफी आश्वस्त है" (AI is fairly confident)
     - <70%: "AI अनिश्चित है" (AI is uncertain)
   - Don't hide low confidence (transparency > false confidence)

**Story Points:** 8
**Priority:** Critical (Risk mitigation - prevents harmful misdiagnoses)

---

### Story 3.6: Image Recognition Analytics & Quality Monitoring

**As a** Product Manager,
**I want to** track image recognition usage and accuracy metrics,
**so that** we can monitor quality and identify improvement opportunities.

**Acceptance Criteria:**

1. Track image recognition usage metrics:
   - **Total diagnoses:** Count of all `/api/v1/diagnose` requests
   - **Success rate:** % of diagnoses returning results (vs errors/no results)
   - **Confidence score distribution:**
     - % High confidence (>80%)
     - % Medium confidence (70-80%)
     - % Low confidence (<70%)
   - **Daily/weekly/monthly trends:** Line chart of diagnoses over time
   - **Peak usage times:** When farmers most use photo diagnosis (time of day, day of week, month/season)
2. Track farmer feedback on accuracy:
   - **Thumbs up/down data** (from Story 3.5):
     - Total feedback submitted
     - % Thumbs up (accurate diagnosis)
     - % Thumbs down (inaccurate diagnosis)
   - **Accuracy rate by disease/pest:**
     - Which diseases/pests AI identifies most accurately
     - Which diseases/pests AI frequently misidentifies
   - **Accuracy rate by confidence level:**
     - Do >80% confidence diagnoses correlate with >90% thumbs up?
     - Are <70% confidence diagnoses actually <50% accurate?
3. Monitor Kindwise API usage and costs:
   - **Request count:** Daily API calls (track against free tier limit: 100/day)
   - **Cost projection:** If exceeding free tier, calculate monthly cost at $20/month (500 requests/day)
   - **Alerts:**
     - Email if approaching 80% of free tier (80 requests/day)
     - Email if free tier exceeded (need to upgrade or throttle)
   - **Usage trends:** Is demand growing? Project when paid tier needed
4. Identify most common diseases/pests diagnosed:
   - **Top 20 diseases/pests:** Ranked by frequency
   - **Seasonal patterns:** Which diseases/pests spike in which months (wheat rust in Feb-Mar, rice blast in Jul-Aug)
   - **Regional patterns:** Compare diagnoses across different villages (if expanding beyond pilot village)
   - **Use insights to prioritize treatment database expansion (Story 3.4):**
     - If disease X diagnosed 50 times but no treatment in database, add treatment urgently
5. Track "Not correct" feedback to find systematic misidentifications:
   - **Misidentification patterns:**
     - Disease A always misidentified as Disease B (Kindwise API confusion)
     - Pest X never correctly identified (poor training data)
   - **Photo quality issues:**
     - % of low confidence due to poor lighting, blurry photos, wrong framing
     - Inform improvements to Story 3.1 photo guidance
   - **False positives:**
     - AI identifies disease/pest when none exists (healthy crop misidentified)
     - Critical to track (NFR12: False positive rate <5%)
6. Create image recognition quality dashboard (`/admin/analytics/image-recognition`):
   - **Section 1: Usage Overview**
     - Total diagnoses (all time, last 30 days, last 7 days)
     - Success rate % (results returned vs errors)
     - Average confidence score
   - **Section 2: Accuracy Metrics**
     - Overall accuracy % (thumbs up / total feedback)
     - Accuracy by confidence level (high/medium/low)
     - Top 10 most accurately identified diseases/pests
     - Top 10 most misidentified diseases/pests
   - **Section 3: API Usage & Costs**
     - Daily request count (chart)
     - Free tier remaining (e.g., "45/100 requests used today")
     - Cost projection (e.g., "At current rate, paid tier needed in 2 months")
   - **Section 4: Content Gaps**
     - Diseases/pests diagnosed but missing treatment in database
     - Prioritized list for treatment expansion
7. Generate monthly report on feature adoption and accuracy:
   - **Audience:** Product Manager, Content Lead, Stakeholders
   - **Sections:**
     - Executive summary (3-5 bullets: usage, accuracy, costs)
     - Usage trends (growth, peak times, seasonality)
     - Accuracy analysis (overall %, by disease/pest)
     - Farmer testimonials (sample thumbs up feedback comments)
     - Cost-benefit analysis (diagnoses delivered vs API costs)
     - Recommendations (expand treatment DB, improve photo guidance, upgrade API tier, etc.)
   - **Format:** PDF report emailed monthly (auto-generated from analytics data)
8. Integrate with Epic 2 analytics (Story 2.11):
   - Add image recognition metrics to main analytics dashboard
   - Compare: Photo diagnosis usage vs FAQ usage (which features farmers prefer)
   - Track: Do farmers who use photo diagnosis also use FAQs? (feature overlap)

**Story Points:** 8
**Priority:** Medium (Important for quality monitoring, not MVP blocker)

---

## Compatibility Requirements

### Epic 2 Integration Requirements

- [x] Database schema includes `treatments` table linked to disease/pest IDs (Story 3.4)
- [x] API supports image upload endpoint `POST /api/v1/diagnose` with multipart/form-data (Story 3.2)
- [x] Frontend homepage has 7th icon slot for "Photo Diagnosis" (Story 3.1)
- [x] Image storage configured (Cloudflare R2 or MinIO) with CDN delivery (Story 3.2)
- [x] Analytics system extended to track image recognition metrics (Story 3.6)
- [x] Admin interface supports treatment database CRUD operations (Story 3.4)

### Epic 1 Data Integration

- [x] Pest/disease question frequency from pilot informs treatment database priorities (Story 3.4)
- [x] Regional crop/pest patterns focus treatment database on local issues (Story 3.4)

### Browser & Device Compatibility

- [x] Camera API works on Android 6+ (Chrome 60+, tested in Story 3.1)
- [x] Image upload <5MB supported on budget smartphones (Story 3.1)
- [x] Diagnosis results page loads <2 seconds on 3G (Story 3.3)
- [x] Works on budget devices with 2GB RAM (tested in Story 3.1)

### NFR Compliance

- [x] Image recognition accuracy >75% (validated in Story 3.2 testing)
- [x] False positive rate <5% (monitored in Story 3.6)
- [x] Confidence threshold >70% enforced (Story 3.5)
- [x] Infrastructure costs within ₹500-2,000/month (Kindwise free tier or $20/month = ₹1,680)

---

## Risk Mitigation

### Primary Risk 1: Kindwise API accuracy insufficient (<75%)

**Impact:** High (farmers receive incorrect diagnoses, lose trust)
**Probability:** Medium (AI accuracy depends on training data quality)

**Mitigation:**
- Test extensively with diverse crop images during Story 3.2 development
- Use confidence threshold (Story 3.5): Only show results if >70% confidence
- Collect farmer feedback (thumbs up/down) to measure real-world accuracy
- Clear disclaimers: "AI suggestion - verify with expert"
- Treatment database (Story 3.4) provides verified advice even if AI identification slightly off

**Rollback Plan:**
- If accuracy <60% after 1 month, evaluate alternatives:
  - Switch to PlantNet API (free, open-source)
  - Build custom TensorFlow model trained on regional crops (Phase 2)
  - De-emphasize photo diagnosis, make it "beta" feature with strong warnings

---

### Primary Risk 2: Kindwise API free tier insufficient (>100 requests/day)

**Impact:** Medium (feature unavailable or unbudgeted costs)
**Probability:** Medium (depends on farmer adoption rate)

**Mitigation:**
- Monitor API usage daily (Story 3.6 alerts at 80% of free tier)
- Budget allows for paid tier: $20/month (₹1,680) within ₹2,000/month budget
- Throttling fallback: If free tier exceeded, show message "Daily limit reached. Try again tomorrow" (acceptable for MVP)
- Cache results: If same disease photo uploaded multiple times, return cached result (don't re-call API)

**Rollback Plan:**
- If costs exceed budget (>500 requests/day = $70/month):
  - Implement daily request limit per farmer (e.g., 3 diagnoses/day max)
  - OR charge small fee for photo diagnosis (₹5/diagnosis via UPI - Phase 2)
  - OR seek grant/subsidy to cover API costs

---

### Primary Risk 3: Treatment database incomplete (Story 3.4 delays)

**Impact:** High (farmers get diagnosis but no treatment - frustrating)
**Probability:** Medium (content creation is time-consuming)

**Mitigation:**
- Start Story 3.4 early (parallel with Stories 3.1-3.2)
- Prioritize top 15-20 most common diseases/pests (MVP scope, expand post-launch)
- Fallback: If treatment not in database, show generic advice + "Consult expert" button
- Use Kindwise API treatment suggestions as temporary placeholder (even though generic, better than nothing)

**Rollback Plan:**
- Launch with 15-20 verified treatments (MVP), continue expanding post-launch
- Clearly communicate: "Treatment database expanding weekly. Check back soon for more."

---

### Primary Risk 4: Poor photo quality leads to low confidence (<70%)

**Impact:** Medium (farmers frustrated, can't get diagnosis)
**Probability:** High (farmers may not know how to take good crop photos)

**Mitigation:**
- Story 3.1 photo guidance: Visual examples of good/bad photos, framing overlay
- Allow multiple photo uploads (if 1st photo fails, encourage retake with better lighting/angle)
- Collect feedback: Track % of low confidence due to photo quality vs AI limitations (Story 3.6)
- Educational content: FAQ on "How to take good crop photos" added to Epic 2 FAQ database

**Rollback Plan:**
- If >50% of diagnoses are low confidence due to photo quality:
  - Improve Story 3.1 guidance with video tutorial (show farmer taking good photo)
  - Add photo quality check: Warn before upload if photo too dark, too blurry (use basic image analysis)

---

### Primary Risk 5: Image storage costs exceed budget (>10GB on Cloudflare R2)

**Impact:** Low (unlikely in Phase 1 with <10,000 users)
**Probability:** Low

**Mitigation:**
- Compress all images to <500KB before storage (Story 3.2)
- Delete images after 90 days (privacy + cost savings)
- Cloudflare R2 free tier: 10GB storage, 10M read requests/month (sufficient for MVP)
- Monitor storage usage monthly (Story 3.6 analytics)

**Rollback Plan:**
- If approaching 10GB, implement aggressive compression (<200KB per image)
- OR reduce retention to 30 days
- OR upgrade to paid tier (Cloudflare R2: $0.015/GB/month = very cheap)

---

### Primary Risk 6: Farmer adoption lower than expected (<50 users in 1 month)

**Impact:** Medium (feature investment not justified)
**Probability:** Low (Epic 1 pilot showed strong demand for pest/disease help)

**Mitigation:**
- Promote photo diagnosis in Epic 2 WhatsApp group (village champion demo)
- Add "Try Photo Diagnosis" prompt on pest/disease FAQ pages (cross-promotion)
- Story 3.6 analytics track adoption, flag if <50 users by week 2 post-launch
- Success stories: Share farmer testimonials ("Photo diagnosis saved my wheat crop!")

**Rollback Plan:**
- If <25 users after 1 month, conduct user research (why low adoption? awareness? usability?)
- May need UX improvements or better promotion

---

## Definition of Done

- [ ] All 6 stories completed with acceptance criteria met
- [ ] 7th homepage icon "Photo Diagnosis" functional and tested
- [ ] Image upload interface works on multiple Android devices and browsers
- [ ] Kindwise API integrated, preprocessing and error handling implemented
- [ ] Diagnosis results display with confidence scores, treatments, and disclaimers
- [ ] Treatment database seeded with 30+ verified disease/pest protocols
- [ ] Confidence threshold logic (>70%) enforces quality standard
- [ ] Farmer feedback mechanism (thumbs up/down) captures accuracy data
- [ ] Image recognition analytics dashboard operational
- [ ] End-to-end testing: Upload photo → Diagnosis → Treatment (tested with real farmers)
- [ ] 200+ farmers use photo diagnosis in first month post-launch
- [ ] 70%+ satisfaction rate (thumbs up feedback)
- [ ] Diagnosis accuracy >75% (validated against expert review)
- [ ] False positive rate <5% (monitored via farmer feedback)
- [ ] API costs within budget (free tier or ≤₹1,680/month paid tier)
- [ ] Zero critical bugs in production (diagnosis failures, incorrect treatments)

---

## Success Metrics

### Quantitative Metrics (First Month Post-Launch)

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Unique Users (Photo Diagnosis) | ≥200 | ___ | ___ |
| Total Diagnoses | ≥500 | ___ | ___ |
| Success Rate (Results Returned) | ≥90% | ___% | ___ |
| Average Confidence Score | ≥75% | ___% | ___ |
| High Confidence Diagnoses (>80%) | ≥60% | ___% | ___ |
| Diagnosis Accuracy (Thumbs Up) | ≥70% | ___% | ___ |
| False Positive Rate | <5% | ___% | ___ |
| Average Diagnosis Time | <30 seconds | ___ s | ___ |
| Farmer Feedback Rate | ≥40% | ___% | ___ |
| Treatment Database Coverage | ≥30 diseases/pests | ___ | ___ |
| API Usage (Daily Average) | <100/day (free tier) | ___ | ___ |
| API Costs | ≤₹1,680/month | ₹___ | ___ |

### Qualitative Success Indicators

- [ ] Farmer testimonials demonstrate value ("Photo diagnosis saved my crop")
- [ ] Village champion reports strong positive feedback from community
- [ ] Farmers use photo diagnosis for preventive monitoring (early detection)
- [ ] No reports of harmful misdiagnoses (safety validation)
- [ ] Treatment recommendations validated as actionable and effective
- [ ] Feature drives repeat visits (farmers return to check different crops)

### Technical Performance Metrics

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Image Upload Success Rate | ≥95% | ___% | ___ |
| Kindwise API Response Time (P95) | <20 seconds | ___ s | ___ |
| End-to-End Diagnosis Time (P95) | <30 seconds | ___ s | ___ |
| Diagnosis Results Page Load Time | <2 seconds | ___ s | ___ |
| Image Storage Used | <5GB/month | ___ GB | ___ |
| Error Rate (API failures) | <5% | ___% | ___ |

---

## Dependencies

### Prerequisites (Epic 2 Outputs)

- [x] Production web platform deployed and operational
- [x] PostgreSQL database with schema supporting `treatments` table
- [x] API architecture with multipart/form-data support
- [x] Image storage configured (Cloudflare R2 or MinIO)
- [x] Frontend homepage with 7th icon slot reserved
- [x] Analytics infrastructure ready for image recognition metrics
- [x] Admin interface extensible for treatment management

### External Dependencies

**AI Service:**
- [ ] Kindwise API account created and API key obtained
- [ ] Free tier limits understood (100 requests/day)
- [ ] Upgrade path documented ($20/month for 500 requests/day)

**Content Resources:**
- [ ] Content Lead available for Story 3.4 treatment database creation (30-50 protocols)
- [ ] Agricultural experts available for treatment verification
- [ ] Translation resources for English → Hindi disease/pest names

**Testing Resources:**
- [ ] Farmers available for usability testing (Story 3.1 camera/upload UX)
- [ ] Diverse crop disease/pest images for AI accuracy testing (Story 3.2)
- [ ] Real-world testing scenarios (different lighting, crops, devices)

**Budget Approval:**
- [ ] ₹5,000 one-time (testing incentives, device rentals)
- [ ] ₹1,680/month recurring if free tier exceeded (Kindwise paid tier)

### Outputs for Future Phases

**Phase 2 Enhancements:**
- Live expert consultation (extend Story 3.5 "Consult Expert" button)
- Custom AI model trained on regional crops (replace Kindwise if accuracy insufficient)
- Bulk diagnosis for extension officers (upload multiple photos at once)
- Treatment product affiliate links (revenue generation)

**Data Assets:**
- Diagnosis dataset (farmer photos + AI results + farmer feedback) for custom model training
- Treatment database expandable to 100+ protocols in Phase 2
- Farmer engagement patterns (when they use photo diagnosis) for marketing

---

## Timeline & Sequencing

### Week 11 (Parallel with Epic 2 Week 7): Preparation & Backend
- **Days 1-40 (ongoing):** Story 3.4 - Treatment Recommendation Database (start early, parallel)
- **Days 1-3:** Story 3.2 - Kindwise API Integration (backend work)

### Week 12 (Parallel with Epic 2 Week 8): Frontend
- **Days 4-7:** Story 3.1 - Image Upload Interface & Camera Integration

### Week 13: Results Display & Quality
- **Days 8-12:** Story 3.3 - Diagnosis Results Display & Treatment Recommendations
- **Days 13-15:** Story 3.5 - Confidence Threshold & Human Escalation

### Week 14: Analytics & Testing
- **Days 16-18:** Story 3.6 - Image Recognition Analytics & Quality Monitoring
- **Days 19-21:** End-to-end testing with real farmers and diverse images

### Week 15-16: Soft Launch & Stabilization
- **Day 22:** Soft launch to subset of Epic 2 users (50-100 farmers)
- **Days 23-35:** Monitor metrics, collect feedback, fix bugs
- **Day 36:** Full launch promotion to all users

**Total Duration:** 6 weeks (developed in parallel with Epic 2 weeks 7-12, launched 2-4 weeks after Epic 2)

**Critical Path:** Story 3.4 (treatment DB) → Story 3.2 (API) → Story 3.1 (upload UI) → Story 3.3 (results display) → Story 3.5 (threshold logic) → Testing → Launch

**Parallelizable:**
- Story 3.4 (content) runs parallel to ALL technical stories (independent work)
- Story 3.6 (analytics) can develop parallel to Stories 3.1-3.3

---

## Team & Roles

| Role | Responsibilities | Time Commitment |
|------|------------------|-----------------|
| **Backend Developer** | Story 3.2 Kindwise API integration, image processing, endpoint implementation | Full-time (Weeks 11-12), Part-time (Weeks 13-14) |
| **Frontend Developer** | Stories 3.1, 3.3 (upload UI, results display, camera integration) | Full-time (Weeks 12-13) |
| **Content Lead** | Story 3.4 treatment database (30-50 protocols, verification, translation) | Full-time (Weeks 11-14) |
| **Product Manager (John)** | Stories 3.5, 3.6 (threshold logic, analytics), launch coordination | Part-time (10-15 hours/week) |
| **Agricultural Experts** | Treatment verification, accuracy validation, diagnosis review | Consultation (20-30 hours total) |
| **QA / Tester** | End-to-end testing (Story 3.1 camera on multiple devices, Story 3.2 AI accuracy, Story 3.3 UX) | Part-time (Weeks 14-15) |
| **Farmers (Pilot Testers)** | Usability testing (upload UX), accuracy validation (diagnosis feedback) | 10-15 farmers, 2-3 hours each |

**Note:** Same team from Epic 2 can handle Epic 3 (Backend + Frontend developers + Content Lead)

---

## Budget & Resources

### One-Time Costs

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Kindwise API Setup | ₹0 | Free tier for testing |
| Disease/Pest Test Images | ₹1,000 | Purchase stock images or hire farmer to photograph crops |
| Farmer Testing Incentives | ₹2,000 | 10 farmers x ₹200 (usability + accuracy testing) |
| Device Testing (Rentals) | ₹1,500 | Rent 3-4 Android devices for camera testing |
| Agricultural Expert Consultation | ₹3,000 | Treatment verification, diagnosis accuracy review |
| Translation Services (if outsourced) | ₹1,500 | English → Hindi for disease/pest names and treatments |
| **Total One-Time** | **₹9,000** | ~$108 USD |

### Recurring Monthly Costs

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Kindwise API (Free Tier) | ₹0 | Up to 100 requests/day (sufficient for MVP testing) |
| Kindwise API (Paid Tier) | ₹0-1,680/month | $20/month = ₹1,680 for 500 requests/day (if free tier exceeded) |
| Image Storage (Cloudflare R2) | ₹0 | Free tier: 10GB storage (sufficient for Phase 1) |
| Additional CDN/Bandwidth | ₹0 | Cloudflare free tier covers image delivery |
| **Total Recurring (Free Tier)** | **₹0/month** | Best case: stay within free tiers |
| **Total Recurring (Paid Tier)** | **₹1,680/month** | Worst case: upgrade to Kindwise paid tier |

### Budget Summary

- **Epic 2 Infrastructure Budget:** ₹500-2,000/month
- **Epic 3 Additional Costs:** ₹0-1,680/month (Kindwise API)
- **Total Phase 1 Budget:** ₹500-3,680/month (within ₹4,000/month if needed)
- **One-Time Epic 3 Costs:** ₹9,000 (~$108 USD)

**Budget Status:** ✓ Within constraints (Epic 3 adds ₹0-1,680/month to Epic 2 ₹500-2,000/month baseline)

---

## Handoff to Phase 2

### Future Enhancements (Beyond Epic 3 Scope)

**Live Expert Consultation:**
- Extend Story 3.5 "Consult Expert" button to connect farmers with agricultural extension officers
- Video call or chat interface for complex diagnoses
- Expert review queue for low-confidence AI diagnoses

**Custom AI Model:**
- Train TensorFlow/PyTorch model on regional crop dataset (if Kindwise accuracy insufficient)
- Use farmer feedback data from Story 3.6 to improve model
- Reduce API costs (self-hosted model = ₹0/month vs Kindwise $20/month)

**Bulk Diagnosis:**
- Extension officers upload multiple field photos at once
- Batch processing for farm surveys
- Dashboard showing disease/pest prevalence across region

**Treatment Product Integration:**
- Affiliate links to purchase recommended pesticides/fungicides
- Revenue generation (commission on sales)
- Farmer convenience (direct purchase links)

**Nutrient Deficiency Detection:**
- Expand beyond diseases/pests to identify nutrient deficiencies (nitrogen, potassium, etc.)
- Fertilizer recommendations based on leaf color analysis

---

## Notes & Learnings

### Key Assumptions
- Kindwise API accuracy >75% for common Indian crop diseases/pests (needs validation during Story 3.2 testing)
- Farmers can take adequate quality photos with budget smartphones (Epic 1 farmers successfully used WhatsApp photo sharing)
- Free tier (100 requests/day) sufficient for MVP (assumes <100 farmers/day use photo diagnosis, realistic for Phase 1)
- Treatment database (30-50 protocols) covers 80%+ of diagnosed diseases/pests (based on Epic 1 pest/disease question frequency)

### Open Questions
- **Kindwise accuracy for Indian crops:** How well does Kindwise (trained on global dataset) perform on Indian wheat, rice, cotton diseases? (Test during Story 3.2)
- **Optimal confidence threshold:** Is 70% the right cutoff or should it be higher (80%)? (Monitor Story 3.6 accuracy metrics, adjust)
- **Photo quality impact:** What % of low confidence is due to photo quality vs AI limitations? (Track in Story 3.6)
- **Seasonal demand:** Will photo diagnosis usage spike during monsoon (high disease pressure)? (Monitor Story 3.6 trends)

### Continuous Improvement
- **Weekly accuracy reviews:** Content Lead reviews sample of diagnoses against farmer feedback (Story 3.5)
- **Monthly API cost tracking:** Product Manager monitors Kindwise usage, flags if approaching free tier limit (Story 3.6)
- **Treatment database expansion:** Add 5-10 new protocols monthly based on Story 3.6 content gap analysis
- **Photo guidance iteration:** Update Story 3.1 photo instructions based on low-confidence diagnosis patterns

### Risk Register (Monitor Throughout Epic)
- **API accuracy risk:** Track Story 3.6 accuracy % weekly, flag if <70% (may need to switch API or add custom model)
- **API cost risk:** Track Story 3.6 daily request count, flag if approaching 80 requests/day (free tier limit)
- **Treatment coverage risk:** Track Story 3.6 content gaps (diagnoses without treatment), flag if >20% of diagnoses uncovered
- **Farmer adoption risk:** Track Story 3.6 usage metrics, flag if <50 users by week 2 post-launch

### Success Indicators for Go/No-Go Phase 2 Investment
**GO to Phase 2 Custom AI Model if:**
- Kindwise accuracy <70% (farmer feedback thumbs up rate)
- API costs >₹3,000/month (exceeds budget)
- Frequent misidentifications of specific Indian crop diseases

**GO to Live Expert Consultation if:**
- >30% of diagnoses are low confidence (<70%)
- Farmers frequently request human verification
- Extension officers express interest in partnering

**CONTINUE with Kindwise if:**
- Accuracy >75%, costs within budget, farmer satisfaction >70%

---

**Epic Status:** Ready for Planning (Pending Epic 2 Completion)
**Next Action:** Review Epic 2 timeline, schedule Epic 3 kickoff for Week 11
**Epic Owner Approval:** _________________ Date: _________
**Tech Lead Approval:** _________________ Date: _________
**Content Lead Approval:** _________________ Date: _________

