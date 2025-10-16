# Next Steps

## UX Expert Prompt

Hello UX Expert!

The Agri Knowledge Mentor (AKM) Product Requirements Document is complete. Please review the **User Interface Design Goals** section and create detailed UX/UI specifications including:

- Wireframes for 6 core screens (Home, Category, Answer Display, Image Upload, Search Results, Offline Mode)
- Icon design proposals for low-literacy farmer testing
- Detailed interaction specifications for voice interface
- Accessibility compliance checklist for WCAG AA
- Mobile-first responsive design specifications

Focus on the unique constraint: 45-50% of users have limited literacy. Visual design must prioritize comprehension over aesthetics.

Reference: `docs/prd.md` - User Interface Design Goals section

---

## Architect Prompt

Hello Architect!

The Agri Knowledge Mentor (AKM) Product Requirements Document is complete and validated (95% completeness, READY FOR ARCHITECT status). Please create comprehensive technical architecture documentation based on this PRD.

**Your primary tasks:**

1. **Choose core technology stack:** Make final decision on Node.js/Express vs Python/FastAPI based on team expertise and project constraints
2. **Design database schema:** FAQ entities, categories, tagging, full-text search optimization for Hindi text
3. **Define API architecture:** RESTful endpoints, authentication strategy (none for MVP, JWT for Phase 2), rate limiting
4. **Plan deployment strategy:** Finalize hosting provider selection (Netlify + Railway vs alternatives), CI/CD pipeline details
5. **Service worker caching strategy:** Which FAQs to cache, invalidation policy, storage limits
6. **Image storage architecture:** Where uploaded images are stored, CDN configuration

**Critical constraints from PRD:**
- Budget: Rs 500-2,000/month for Phase 1 (free tier hosting required)
- Performance: <3s page load on 3G, <5s time to interactive on budget devices (2GB RAM)
- Offline: 60%+ of FAQs must be accessible without connectivity
- Bundle size: JavaScript <100KB gzipped, CSS <50KB

**Please review:**
- Requirements (FR1-FR20, NFR1-NFR20)
- Technical Assumptions section
- Epic 2 stories (15 stories detailing web platform implementation)

**Deliverable:** Technical Architecture Document covering system architecture, database design, API specs, deployment plan, and development guidelines.

Reference: `docs/prd.md` - Complete PRD  
Next Phase: Architecture Design → Epic 1 Execution (WhatsApp Pilot can begin immediately, no code required)

---

**Document Version:** 1.0  
**Last Updated:** October 16, 2025  
**Document Owner:** Product Manager John  
**Status:** Complete - Ready for UX & Architecture Phase

