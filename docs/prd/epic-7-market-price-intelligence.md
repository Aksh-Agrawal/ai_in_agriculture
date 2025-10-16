# Epic 7: Market Price Intelligence - Crowd-Sourced Price Reporting

**Epic Goal:** Implement crowd-sourced market price reporting system enabling farmers to report and view real-time mandi (market) prices, helping them make informed selling decisions and get fair prices for their produce.

**Status:** Phase 2 (Post-MVP)

**Timeline:** 9-12 months post-MVP launch (requires critical mass of users)

**Business Value:** Empowers farmers with price transparency; reduces information asymmetry with middlemen; creates bi-directional value (farmers contribute data, receive insights); strengthens daily engagement.

---

## Existing System Context

**Current relevant functionality:**
- FAQ-based knowledge system (one-way information flow)
- No user-generated content or community features
- No real-time data collection or display
- Farmer profiles exist (Epic 6) for verified reporting

**Technology stack:**
- Frontend: Preact + TypeScript
- Backend: Node.js/Express + PostgreSQL
- Authentication: JWT-based (Epic 6 prerequisite)

**Integration points:**
- Requires farmer authentication (Epic 6) for verified reporting
- New market_prices table in PostgreSQL
- Real-time price updates (consider WebSockets or polling)
- Price verification and anomaly detection system
- Integration with location data for regional prices

---

## Enhancement Details

**What's being added/changed:**
1. Price reporting interface for farmers at mandi
2. Market price database with location, crop, date, source
3. Price verification system to prevent manipulation
4. Real-time price display by crop and location
5. Price trend visualization (7-day, 30-day charts)
6. Price alerts when target price reached
7. Reputation system for verified price reporters

**How it integrates:**
- New "Market Prices" category on home screen
- Backend API for price CRUD operations
- Verification rules: multiple sources, outlier detection, trusted farmer weighting
- SMS/push notifications for price alerts (if Epic 4 notification system exists)

**Success criteria:**
- 1,000+ price reports per month from 200+ farmers
- Price data coverage for top 20 crops in target regions
- 90%+ price accuracy (verified against government mandi data where available)
- 50%+ of farmers check prices before selling
- Farmers report saving 5-10% through better price visibility

---

## Stories

### Story 7.1: Price Database Schema & API
**Description:** Design and implement database schema for market prices with location, crop, reporter tracking, and verification status.

**Key Tasks:**
- Design market_prices table (id, crop_id, location_id, price, unit, reporter_id, verified, reported_at)
- Design verification_votes table (price_id, voter_id, vote_type, voted_at)
- Create price reporting API endpoints (create, update, flag)
- Build price query API with filters (crop, location, date range)
- Implement price aggregation logic (median of reports within 24hr window)
- Add database indexes for fast price queries

---

### Story 7.2: Price Reporting UI for Farmers
**Description:** Build simple mobile interface for farmers to quickly report prices they see at mandi.

**Key Tasks:**
- Create "Report Price" button/screen in Market Prices section
- Build form with: crop selector, location (auto-detect or manual), price input, unit, photo of price board (optional)
- Implement GPS-based location detection with manual override
- Add recent price context ("Yesterday: ₹25/kg") for reference
- Create quick-report flow (<30 seconds to complete)
- Show thank you message and contributor badge
- Test usability at actual mandis with farmers

---

### Story 7.3: Price Verification & Anomaly Detection
**Description:** Implement verification system to detect and filter fraudulent or erroneous price reports.

**Key Tasks:**
- Build outlier detection algorithm (flag prices >30% different from recent reports)
- Implement multi-source verification (require 2-3 farmers reporting similar price)
- Create trusted reporter weighting (farmers with accurate history get higher weight)
- Build admin review interface for flagged prices
- Implement automatic rejection of obvious errors (₹1/quintal or ₹10,000/kg)
- Add community voting for price accuracy
- Track reporter reputation score

---

### Story 7.4: Real-Time Price Display & Search
**Description:** Build farmer-facing interface to view current and historical market prices by crop and location.

**Key Tasks:**
- Create Market Prices home screen with popular crops
- Build search by crop name (Hindi + regional languages)
- Display current price with last updated timestamp and reporter count
- Show price by nearby markets (sort by distance from farmer's location)
- Add filter by date range
- Display price unit clearly (per kg, quintal, etc.)
- Show verification badge (verified by 5 farmers, government data match)

---

### Story 7.5: Price Trend Visualization
**Description:** Build visual charts showing price trends over 7-day, 30-day, and seasonal periods.

**Key Tasks:**
- Implement lightweight charting library (Chart.js or custom)
- Create line charts for price over time
- Show min/max/average price bands
- Add comparison across markets (Mandi A vs Mandi B)
- Display seasonal price patterns (last 3 years average)
- Keep charts accessible for low-literacy farmers (large text, color coding)
- Optimize chart rendering for budget devices

---

### Story 7.6: Price Alerts & Notifications
**Description:** Enable farmers to set target prices and receive alerts when market reaches desired price.

**Key Tasks:**
- Build price alert creation UI (crop, target price, location)
- Store price_alerts table (user_id, crop_id, target_price, location, active)
- Create cron job to check price updates against active alerts
- Send SMS/push notification when target price reached
- Allow farmers to manage (view, edit, delete) their alerts
- Track alert effectiveness (did farmer sell after receiving alert?)

---

## Compatibility Requirements

- [ ] Existing FAQ functionality unaffected
- [ ] Price reporting requires authentication (Epic 6) but viewing can be anonymous
- [ ] Price data stored separately from FAQ data (no schema conflicts)
- [ ] Offline mode shows cached prices with "last updated" warning
- [ ] Performance: price queries <1 second even with 100,000+ price records
- [ ] Price feature can be disabled via feature flag if quality issues arise

---

## Risk Mitigation

**Primary Risk:** Price manipulation by middlemen or competitors (report false low prices to discourage farmers)

**Mitigation:**
- Multi-source verification (require 2-3 independent reports)
- Trusted farmer weighting (established users get higher credibility)
- Community voting on price accuracy
- Cross-reference with government mandi data where available
- Flag and review outlier prices before displaying
- Show confidence score with each price ("Verified by 5 farmers")

**Primary Risk #2:** Insufficient farmer participation (not enough price reports for accuracy)

**Mitigation:**
- Gamification: contributor badges, leaderboard for top reporters
- Social proof: "You're one of 47 farmers helping your community"
- Clear value proposition: "Report prices, help farmers like you"
- Simple <30 second reporting flow
- SMS reminders on mandi days to report prices
- Partnership with progressive farmers as "price champions"

**Rollback Plan:**
- Feature flag disables price feature without code changes
- Price data preserved in database even if feature disabled
- Farmers continue using FAQ system as primary value

---

## Definition of Done

- [ ] Price database schema implemented and tested
- [ ] Price reporting API with verification logic functional
- [ ] Farmer price reporting UI tested at real mandis
- [ ] Anomaly detection catching 90%+ of fraudulent reports
- [ ] Real-time price display working for top 20 crops
- [ ] Price trend charts rendering on budget devices
- [ ] Price alerts sending via SMS (if Epic 4 notification system exists)
- [ ] 1,000+ price reports collected in first month
- [ ] Price accuracy >90% (verified against government data)
- [ ] Farmers rate price transparency feature >4.0/5.0
- [ ] Performance: price queries <1s, reporting <30s
- [ ] Offline mode shows cached prices with appropriate warnings
- [ ] Documentation for price verification rules and admin review process
- [ ] No negative impact on existing FAQ platform performance

---
