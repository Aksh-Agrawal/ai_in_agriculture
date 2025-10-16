# Epic 6: Farmer Profiles & Authentication - Personalized Experience

**Epic Goal:** Implement optional user accounts with JWT authentication, enabling farmers to create profiles, track their crops and fields, save preferences, and receive personalized recommendations and history.

**Status:** Phase 2 (Post-MVP)

**Timeline:** 6-9 months post-MVP launch

**Business Value:** Increases farmer retention through personalization; enables advanced features (alerts, crop tracking, activity history); builds farmer relationship data for improved recommendations.

---

## Existing System Context

**Current relevant functionality:**
- Zero registration web platform (anonymous usage)
- No user accounts or authentication
- No personalization or usage history
- Session-based analytics only (no user-level tracking)

**Technology stack:**
- Frontend: Preact + TypeScript
- Backend: Node.js/Express + PostgreSQL
- No auth system currently implemented

**Integration points:**
- New farmer/user table in PostgreSQL
- JWT token generation and validation middleware
- Frontend auth state management (Preact Signals)
- Integration with alert system (Epic 4) for personalized alerts
- Integration with FAQ system for usage history

---

## Enhancement Details

**What's being added/changed:**
1. User registration and login system (phone number or email)
2. JWT token-based authentication
3. Farmer profile with crops, field locations, planting dates
4. Usage history (questions viewed, ratings given, images uploaded)
5. Saved FAQs and bookmarks
6. Notification preferences management
7. Optional social login (Google, WhatsApp)

**How it integrates:**
- All existing anonymous functionality remains available
- Registration is OPTIONAL (farmers can continue using without account)
- Authentication middleware added to protected endpoints
- Frontend checks auth token and shows profile-specific features

**Success criteria:**
- 40%+ of active farmers create accounts within 3 months
- 70%+ retention rate for registered users (vs 50% for anonymous)
- Account creation takes <2 minutes
- JWT token expiry/refresh works seamlessly
- Zero critical security vulnerabilities

---

## Stories

### Story 6.1: Database Schema for Users & Profiles
**Description:** Design and implement PostgreSQL schema for user accounts, authentication, and farmer profiles.

**Key Tasks:**
- Design users table (id, phone, email, password_hash, created_at)
- Design farmer_profiles table (user_id, name, location, language_preference)
- Design farmer_crops table (profile_id, crop_type, planting_date, field_size)
- Design user_activity table (user_id, faq_id, action, timestamp)
- Create database migrations and indexes
- Implement data privacy controls (DPDP Act compliance)

---

### Story 6.2: JWT Authentication Backend API
**Description:** Build registration, login, and token refresh API endpoints with JWT authentication.

**Key Tasks:**
- Implement user registration with phone/email validation
- Build login endpoint with bcrypt password verification
- Generate JWT tokens with 24-hour expiry
- Implement refresh token mechanism
- Create auth middleware for protected routes
- Add rate limiting on auth endpoints (prevent brute force)
- Build password reset flow (via SMS OTP)

---

### Story 6.3: Registration & Login UI
**Description:** Build user-friendly registration and login forms optimized for low-literacy farmers.

**Key Tasks:**
- Design simple registration form (phone number, name, village, language)
- Implement SMS OTP verification for phone numbers
- Build login screen with "Remember me" option
- Create profile setup wizard (crop selection, planting dates)
- Add visual feedback for validation errors
- Test usability with low-literacy farmers
- Support graceful fallback if SMS fails

---

### Story 6.4: Farmer Profile Management
**Description:** Build farmer profile interface for managing crops, fields, and preferences.

**Key Tasks:**
- Create profile dashboard showing crops and upcoming activities
- Build crop management UI (add, edit, delete crops and planting dates)
- Implement field location picker (map or village selection)
- Add language and notification preferences
- Build activity history view (recent FAQs, ratings, uploads)
- Support multiple crops per farmer
- Create simple, icon-based profile navigation

---

### Story 6.5: Saved FAQs & Bookmarks
**Description:** Enable farmers to bookmark useful FAQs for quick access later.

**Key Tasks:**
- Add "Save" button to FAQ answer pages
- Create saved_faqs table (user_id, faq_id, saved_at)
- Build "My Saved FAQs" page in profile
- Support offline access to saved FAQs (priority caching)
- Add "Unsave" functionality
- Show save count on FAQ pages ("47 farmers saved this")

---

### Story 6.6: Usage History & Personalized Recommendations
**Description:** Track farmer activity and provide personalized FAQ recommendations based on their crops and history.

**Key Tasks:**
- Log farmer actions (FAQs viewed, searches, ratings)
- Build recommendation engine based on crops + popular FAQs
- Display "Recommended for you" section on home screen
- Show "Recently viewed" FAQs in profile
- Track crop-specific FAQ engagement
- Generate weekly usage summary for farmers

---

### Story 6.7: Social Login Integration (Optional)
**Description:** Add Google and WhatsApp login options for faster registration.

**Key Tasks:**
- Integrate Google OAuth2 for one-click login
- Research WhatsApp login feasibility (may not be available)
- Link social accounts to existing phone-based accounts
- Handle edge cases (same phone, different email)
- Test social login on mobile browsers
- Maintain phone number as primary identifier

---

## Compatibility Requirements

- [ ] Anonymous usage remains fully functional (no forced registration)
- [ ] All existing FAQ features work without authentication
- [ ] Registration is clearly optional with benefits explained
- [ ] Farmers can export/delete their data (DPDP Act compliance)
- [ ] Performance not impacted for anonymous users
- [ ] Existing analytics continue working for both anonymous and authenticated users
- [ ] Auth tokens stored securely (httpOnly cookies or secure localStorage)

---

## Risk Mitigation

**Primary Risk:** Registration friction reduces farmer engagement ("Too complicated, I'll just use without account")

**Mitigation:**
- Make registration TRULY optional (never force or nag)
- Highlight clear benefits (save FAQs, get alerts, track crops)
- Simple 2-minute registration process
- SMS OTP for easy verification (no email required)
- Allow using platform extensively before asking for registration

**Primary Risk #2:** Phone number privacy concerns among farmers

**Mitigation:**
- Clear privacy policy in local language
- Explicit consent for data collection
- Option to use email instead of phone
- Data deletion on request
- No selling of farmer data (stated in policy)

**Rollback Plan:**
- Feature flag to disable registration without removing code
- Farmer data remains in database even if feature disabled
- Easy migration back to anonymous-only mode if needed

---

## Definition of Done

- [ ] User registration and login working end-to-end
- [ ] JWT authentication implemented with secure token storage
- [ ] Farmer profile with crop tracking functional
- [ ] Saved FAQs feature working offline
- [ ] Usage history and recommendations displaying correctly
- [ ] Password reset via SMS OTP functional
- [ ] Social login (Google) integrated
- [ ] Privacy policy updated and displayed
- [ ] DPDP Act compliance validated (data export, deletion)
- [ ] Security audit passed (no critical vulnerabilities)
- [ ] Registration takes <2 minutes for average farmer
- [ ] 40%+ of pilot farmers create accounts within 1 month
- [ ] Anonymous usage unaffected (all features still accessible)
- [ ] Documentation for auth flow and API endpoints

---
