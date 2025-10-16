# 19. Monitoring and Observability

## Monitoring Stack

- **Frontend:** Browser console errors, performance API
- **Backend:** Railway metrics (CPU, memory, response time)
- **Error Tracking:** Winston logs, Sentry (Phase 2)
- **Performance:** Lighthouse CI

## Key Metrics

**Frontend:**
- Core Web Vitals (LCP, FID, CLS)
- JavaScript errors
- API response times
- Offline cache hit rate

**Backend:**
- Request rate
- Error rate (5xx responses)
- Response time (p50, p95, p99)
- Database query performance

## Winston Logger

```typescript
// utils/logger.ts
import winston from 'winston';

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'error.log', level: 'error' })
  ]
});
```

## Analytics Dashboard

```sql
-- Daily active sessions
SELECT DATE(timestamp), COUNT(DISTINCT session_id)
FROM analytics_events
WHERE timestamp >= NOW() - INTERVAL '7 days'
GROUP BY DATE(timestamp);

-- Popular searches
SELECT event_data->>'query' as query, COUNT(*) as count
FROM analytics_events
WHERE event_type = 'search_query'
GROUP BY query
ORDER BY count DESC
LIMIT 20;

-- Cache effectiveness
SELECT
  COUNT(*) FILTER (WHERE event_type = 'offline_cache_hit') as hits,
  COUNT(*) FILTER (WHERE event_type = 'faq_view') as views,
  ROUND(COUNT(*) FILTER (WHERE event_type = 'offline_cache_hit')::numeric /
        COUNT(*) FILTER (WHERE event_type = 'faq_view') * 100, 2) as hit_rate
FROM analytics_events;
```

---
