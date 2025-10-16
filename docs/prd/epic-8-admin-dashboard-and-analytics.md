# Epic 8: Admin Dashboard & Enhanced Analytics

**Epic Goal:** Build comprehensive admin dashboard with analytics, reporting, content management tools, and system health monitoring to enable data-driven decisions and efficient platform management.

**Status:** Phase 2 (Post-MVP)

**Timeline:** 3-6 months post-MVP launch

**Business Value:** Enables team to monitor platform health, make data-driven product decisions, manage content efficiently, identify issues proactively, and demonstrate impact to funders/partners.

---

## Existing System Context

**Current relevant functionality:**
- Basic admin interface for FAQ CRUD operations (Epic 2, Story 2.13)
- Simple analytics tracking (page views, popular FAQs, ratings)
- PostgreSQL database with usage logs
- No advanced reporting or visualization
- Manual monitoring via Railway/Netlify dashboards

**Technology stack:**
- Frontend: Preact + TypeScript
- Backend: Node.js/Express + PostgreSQL
- Hosting: Railway (backend) + Netlify (frontend)
- Logging: Winston (backend logs)

**Integration points:**
- Extends existing admin routes (`/admin/*`)
- Queries existing analytics tables
- Integrates with all platform features for comprehensive reporting
- May add dedicated analytics database or Redis for aggregations

---

## Enhancement Details

**What's being added/changed:**
1. Comprehensive analytics dashboard with key metrics visualization
2. FAQ performance reports (views, ratings, search misses)
3. User engagement reports (DAU, MAU, retention cohorts)
4. Content quality monitoring (low-rated FAQs, outdated content)
5. System health monitoring (API response times, error rates, uptime)
6. Image recognition accuracy tracking and review interface
7. Export functionality for reports (CSV, PDF)
8. Role-based access control for admin users

**How it integrates:**
- New admin dashboard built as separate section (`/admin/dashboard`)
- Analytics service queries PostgreSQL for aggregated data
- Real-time metrics via cron jobs updating cached statistics
- Integration with all existing features (FAQ, search, image recognition, alerts)

**Success criteria:**
- Dashboard loads in <5 seconds with 90 days of data
- Key metrics updated daily via automated jobs
- Team uses dashboard weekly for product decisions
- Content issues identified and fixed within 48 hours
- System alerts trigger before farmers experience downtime
- Funders/partners receive quarterly impact reports from dashboard

---

## Stories

### Story 8.1: Analytics Data Model & Aggregation Pipeline
**Description:** Design analytics data model and build ETL pipeline to aggregate raw logs into queryable metrics.

**Key Tasks:**
- Design analytics tables (daily_metrics, faq_performance, user_engagement)
- Build cron jobs to aggregate raw logs into daily summaries
- Create materialized views for fast dashboard queries
- Implement data retention policy (keep raw logs 90 days, aggregates 2 years)
- Optimize queries with proper indexes
- Consider Redis for real-time metric caching

---

### Story 8.2: Admin Dashboard Home Screen with KPIs
**Description:** Build main dashboard screen displaying key performance indicators at a glance.

**Key Tasks:**
- Design dashboard layout with metric cards and charts
- Display core metrics: DAU, MAU, total FAQs viewed, avg rating, uptime
- Show trend indicators (up/down arrows, percentage changes)
- Create time range selector (today, 7 days, 30 days, 90 days)
- Implement responsive charts (Chart.js or lightweight alternative)
- Add quick links to detailed reports
- Test performance with 6 months of data

---

### Story 8.3: FAQ Performance & Content Quality Reports
**Description:** Build reports showing FAQ engagement, ratings, search patterns, and content gaps.

**Key Tasks:**
- Create "Popular FAQs" report (top 50 by views)
- Build "Low-Rated FAQs" report (rating <3.0) for content improvement
- Show "Search Misses" report (searches with zero results)
- Display "Outdated Content" alerts (FAQs not updated in 6+ months)
- Create FAQ comparison view (engagement trends over time)
- Add export to CSV functionality
- Build content recommendation engine (suggested new FAQs based on gaps)

---

### Story 8.4: User Engagement & Retention Analytics
**Description:** Build reports tracking user engagement patterns, retention cohorts, and churn analysis.

**Key Tasks:**
- Create DAU/MAU/WAU charts with trends
- Build retention cohort analysis (% of users returning after 7/30/90 days)
- Display session duration and pages per session metrics
- Show new vs returning user ratio
- Create user journey funnel (home → search → answer → rating)
- Track geographic distribution of users (state/district heatmap)
- Analyze drop-off points in user journey

---

### Story 8.5: Image Recognition Quality Monitoring
**Description:** Build dashboard for monitoring image recognition accuracy, confidence distribution, and farmer feedback.

**Key Tasks:**
- Display image recognition usage (uploads per day, success rate)
- Show confidence score distribution (how many <70%, 70-80%, >80%)
- Create "Low Confidence Cases" review queue for manual expert review
- Track farmer feedback on diagnosis accuracy
- Build systematic error detection (specific disease consistently misidentified)
- Generate monthly accuracy report for improving training data
- Add interface to label images for future model improvement

---

### Story 8.6: System Health Monitoring & Alerts
**Description:** Build system health dashboard with proactive alerts for errors, performance degradation, and service outages.

**Key Tasks:**
- Display API response time percentiles (p50, p95, p99)
- Show error rate dashboard (4xx, 5xx errors by endpoint)
- Monitor external API health (Kindwise, Weather API uptime and latency)
- Track database connection pool and query performance
- Display service worker cache hit rate and offline usage
- Set up automated alerts (email/SMS) for critical issues (error rate >5%, API down)
- Integrate with Railway/Netlify monitoring APIs

---

### Story 8.7: Impact Reports for Funders & Partners
**Description:** Build customizable reports demonstrating platform impact for government, NGO, and investor presentations.

**Key Tasks:**
- Create "Impact Summary" report (farmers reached, questions answered, ratings)
- Build "Geographic Reach" visualization (map of active districts)
- Display "Outcome Tracking" metrics (crop losses prevented, schemes accessed)
- Generate farmer testimonial showcase
- Create quarterly report template with export to PDF
- Add comparison reports (quarter-over-quarter, year-over-year)
- Build customizable date ranges for ad-hoc reports

---

### Story 8.8: Role-Based Admin Access Control
**Description:** Implement role-based permissions for admin users (super admin, content manager, analyst, viewer).

**Key Tasks:**
- Design admin_users and admin_roles tables
- Define permission levels (super_admin, content_manager, analyst, viewer)
- Implement role-based middleware for admin routes
- Build admin user management interface (create, edit, deactivate users)
- Restrict sensitive operations (delete FAQ, export user data) to super admin
- Audit log for admin actions (who changed what and when)
- Test permission enforcement across all admin features

---

## Compatibility Requirements

- [ ] Dashboard does not impact frontend user experience (separate admin domain or `/admin` route)
- [ ] Analytics collection remains privacy-compliant (DPDP Act)
- [ ] Dashboard works on desktop and tablet (not optimized for mobile admin use)
- [ ] Report generation does not slow down production database
- [ ] Real-time metrics cached to prevent query overload
- [ ] Admin authentication separate from farmer authentication
- [ ] Dashboard accessible only from whitelisted IPs (optional security layer)

---

## Risk Mitigation

**Primary Risk:** Analytics queries slow down production database, impacting farmer experience

**Mitigation:**
- Use read replicas for analytics queries (if budget allows)
- Pre-aggregate data in daily cron jobs (query summaries, not raw logs)
- Implement query timeouts and caching
- Run expensive reports during off-peak hours
- Consider separate analytics database if performance issues arise

**Primary Risk #2:** Sensitive data exposure through admin dashboard (farmer PII, usage patterns)

**Mitigation:**
- Role-based access control (limit who sees what)
- Anonymize user data in reports (aggregate only, no individual farmers)
- Audit log for all admin actions
- Two-factor authentication for super admin accounts
- Regular security audits of admin interfaces

**Rollback Plan:**
- Admin dashboard is non-critical (can be disabled without impacting farmers)
- Feature flag allows disabling dashboard if performance issues
- Team can fall back to manual database queries if needed

---

## Definition of Done

- [ ] Admin dashboard accessible at `/admin/dashboard` with authentication
- [ ] Core KPIs (DAU, MAU, ratings, uptime) displayed and updating daily
- [ ] FAQ performance reports functional with export to CSV
- [ ] User engagement and retention analytics working
- [ ] Image recognition quality monitoring operational
- [ ] System health dashboard tracking API performance and errors
- [ ] Automated alerts configured for critical issues
- [ ] Impact reports generated and tested with funder presentation
- [ ] Role-based access control implemented for 4 roles
- [ ] Audit log tracking all admin actions
- [ ] Dashboard loads in <5 seconds with 90 days of data
- [ ] Analytics queries do not impact production performance
- [ ] Team trained on dashboard usage and report interpretation
- [ ] Documentation for adding new metrics and reports

---
