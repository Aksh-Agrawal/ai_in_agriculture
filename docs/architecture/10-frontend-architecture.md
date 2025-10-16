# 10. Frontend Architecture

## 10.1 Component Architecture

### Component Organization

```
frontend/src/
├── components/
│   ├── layout/          # Header, Footer, OfflineIndicator
│   ├── navigation/      # CategoryGrid, CategoryIcon, Breadcrumb
│   ├── faq/            # FAQList, FAQCard, FAQDetail, SourceBadge
│   ├── search/         # SearchBar, VoiceButton, SearchResults
│   ├── feedback/       # StarRating, ThumbsFeedback, FeedbackForm
│   ├── image/          # ImageCapture, DiagnosisResults
│   └── common/         # Button, Loading, ErrorMessage, Modal
├── pages/              # Home, Category, FAQ, Search, ImageDiagnosis
├── hooks/              # useAPI, useCache, useVoiceRecognition
├── services/           # api.ts, cache.ts, analytics.ts
├── utils/              # markdown.ts, debounce.ts, validators.ts
├── styles/             # global.css, accessibility.css
└── state.ts            # Global state (Preact Signals)
```

### Component Template Example

```typescript
// components/faq/FAQCard.tsx
import { h } from 'preact';
import { useCallback } from 'preact/hooks';
import type { FAQ } from '@akm/shared/types';
import './FAQCard.css';

interface FAQCardProps {
  faq: FAQ;
  onSelect: (id: string) => void;
}

export function FAQCard({ faq, onSelect }: FAQCardProps) {
  const handleClick = useCallback(() => {
    onSelect(faq.id);
  }, [faq.id, onSelect]);

  const handleKeyPress = useCallback((e: KeyboardEvent) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      onSelect(faq.id);
    }
  }, [faq.id, onSelect]);

  return (
    <div
      className="faq-card"
      role="button"
      tabIndex={0}
      onClick={handleClick}
      onKeyPress={handleKeyPress}
      aria-label={`प्रश्न: ${faq.question}`}
    >
      <h3 className="faq-card__question">{faq.question}</h3>
      <div className="faq-card__meta">
        <span className="faq-card__category">{faq.category}</span>
        {faq.averageRating > 0 && (
          <span className="faq-card__rating">
            ⭐ {faq.averageRating.toFixed(1)}
          </span>
        )}
      </div>
    </div>
  );
}
```

```css
/* FAQCard.css */
.faq-card {
  min-height: 44px; /* WCAG AA touch target */
  padding: 16px;
  margin-bottom: 12px;
  background: var(--color-cream);
  border: 2px solid var(--color-green);
  border-radius: 8px;
  cursor: pointer;
}

.faq-card:hover,
.faq-card:focus {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  outline: 2px solid var(--color-orange);
}

.faq-card__question {
  font-size: 18px;
  font-weight: 600;
  color: var(--color-green);
  line-height: 1.5;
}
```

## 10.2 State Management Architecture

```typescript
// state.ts
import { signal, computed } from '@preact/signals';
import type { FAQ, Category } from '@akm/shared/types';

export const appState = {
  isOnline: signal(navigator.onLine),
  categories: signal<Category[]>([]),
  currentCategory: signal<string | null>(null),
  currentFAQId: signal<string | null>(null),
  searchQuery: signal(''),
  searchResults: signal<FAQ[]>([]),
  isSearching: signal(false),
  sessionId: signal(localStorage.getItem('sessionId') || generateSessionId()),
  isVoiceActive: signal(false),
  showOfflineMessage: signal(false),
  cacheProgress: signal(0),
  isCacheReady: signal(false)
};

export const isOfflineMode = computed(() => !appState.isOnline.value);

function generateSessionId(): string {
  const id = crypto.randomUUID();
  localStorage.setItem('sessionId', id);
  return id;
}
```

## 10.3 Routing Architecture

```typescript
// router.ts
import { h } from 'preact';
import Router from 'preact-router';

import { Home } from './pages/Home';
import { Category } from './pages/Category';
import { FAQ } from './pages/FAQ';
import { Search } from './pages/Search';
import { ImageDiagnosis } from './pages/ImageDiagnosis';

export function AppRouter() {
  return (
    <Router>
      <Home path="/" />
      <Category path="/category/:id" />
      <FAQ path="/faq/:id" />
      <Search path="/search" />
      <ImageDiagnosis path="/diagnose" />
    </Router>
  );
}
```

## 10.4 Frontend Services Layer

```typescript
// services/api.ts
const API_BASE = import.meta.env.VITE_API_URL || 'http://localhost:3000/api/v1';

export class APIError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public details?: any
  ) {
    super(message);
  }
}

async function fetchWithTimeout(url: string, options: RequestInit = {}, timeout = 10000): Promise<Response> {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout);

  try {
    const response = await fetch(url, { ...options, signal: controller.signal });
    clearTimeout(timeoutId);
    return response;
  } catch (error) {
    clearTimeout(timeoutId);
    if (error.name === 'AbortError') {
      throw new APIError('Request timeout', 408);
    }
    throw error;
  }
}

export const api = {
  async getFAQs(filters: { category?: string; limit?: number; offset?: number }) {
    const params = new URLSearchParams(filters as any);
    const response = await fetchWithTimeout(`${API_BASE}/faqs?${params}`);
    const data = await response.json();
    return data.data;
  },

  async getFAQById(id: string) {
    const response = await fetchWithTimeout(`${API_BASE}/faqs/${id}`);
    const data = await response.json();
    return data.data;
  },

  async search(query: string, category?: string) {
    const params = new URLSearchParams({ q: query });
    if (category) params.append('category', category);
    const response = await fetchWithTimeout(`${API_BASE}/search?${params}`);
    const data = await response.json();
    return data.data;
  },

  async submitFeedback(feedbackData: any) {
    const response = await fetchWithTimeout(`${API_BASE}/feedback`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(feedbackData)
    });
    return response.json();
  },

  async uploadImage(imageFile: File, sessionId: string) {
    const formData = new FormData();
    formData.append('image', imageFile);
    formData.append('sessionId', sessionId);

    const response = await fetchWithTimeout(`${API_BASE}/diagnose/upload`, {
      method: 'POST',
      body: formData
    }, 30000);
    const data = await response.json();
    return data.data;
  }
};
```

---
