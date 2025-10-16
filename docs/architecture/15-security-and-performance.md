# 15. Security and Performance

## Security Requirements

**Frontend Security:**
- CSP Headers configured
- XSS Prevention via input sanitization
- Secure Storage (session ID only)

**Backend Security:**
- Input Validation: validator.js on all endpoints
- Rate Limiting: 100 requests/minute per IP
- CORS Policy: Whitelist frontend domain

**Authentication (Phase 2):**
- JWT in Authorization header
- 24-hour token expiry

## Performance Optimization

**Frontend:**
- Bundle Size Target: <100KB JS gzipped
- Code splitting by route
- Service worker caches top 60% FAQs

**Backend:**
- Response Time Target: <200ms cached, <1s database
- Database indexes on category, popularity
- Redis caching (Phase 2)

---
