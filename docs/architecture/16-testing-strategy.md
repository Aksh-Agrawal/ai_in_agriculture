# 16. Testing Strategy

## Testing Pyramid

```
        E2E (10%)
       /        \
  Integration (30%)
 /                \
Frontend (30%)  Backend (30%)
```

## Test Organization

**Frontend Tests:**
```
apps/frontend/tests/
├── unit/components/
├── unit/hooks/
└── integration/
```

**Backend Tests:**
```
apps/backend/tests/
├── unit/services/
├── unit/repositories/
└── integration/api/
```

**E2E Tests:**
```
tests/e2e/
├── search-flow.spec.ts
└── image-upload.spec.ts
```

## Test Examples

**Frontend Component Test:**
```typescript
import { render, fireEvent } from '@testing-library/preact';
import { FAQCard } from '../components/faq/FAQCard';

describe('FAQCard', () => {
  it('renders question', () => {
    const faq = { id: '1', question: 'Test', /* ... */ };
    const { getByText } = render(<FAQCard faq={faq} onSelect={() => {}} />);
    expect(getByText('Test')).toBeInTheDocument();
  });
});
```

**Backend API Test:**
```typescript
import request from 'supertest';
import { app } from '../src/server';

describe('GET /api/v1/faqs', () => {
  it('returns FAQ list', async () => {
    const res = await request(app)
      .get('/api/v1/faqs?category=crops')
      .expect(200);

    expect(res.body.success).toBe(true);
    expect(res.body.data.faqs).toBeInstanceOf(Array);
  });
});
```

**E2E Test:**
```typescript
import { test, expect } from '@playwright/test';

test('search and view FAQ', async ({ page }) => {
  await page.goto('/');
  await page.fill('[data-testid="search"]', 'टमाटर');
  await page.click('[data-testid="search-btn"]');
  await expect(page.locator('.search-results')).toBeVisible();
  await page.click('.faq-card:first-child');
  await expect(page.locator('.faq-detail')).toBeVisible();
});
```

---
