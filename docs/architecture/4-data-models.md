# 4. Data Models

These TypeScript interfaces will be shared between frontend and backend via the `/shared` package, ensuring type safety across the full stack. Each model represents a core business entity from the PRD requirements.

## 4.1 FAQ (Frequently Asked Question)

**Purpose:** The core content entity representing a single agricultural question-answer pair with metadata for categorization, search, and trust-building (source attribution).

**Key Attributes:**
- `id`: string (UUID) - Unique identifier
- `question`: string - The farmer's question in Hindi
- `answer`: string - Verified answer in Hindi (supports markdown formatting)
- `category`: CategoryType - Primary category (Crops, Pests, Weather, Schemes, Market, Equipment)
- `subcategory`: string - Optional second-level categorization
- `tags`: string[] - Searchable keywords for full-text search
- `source`: string - Attribution (e.g., "Indian Agricultural Research Institute")
- `verifiedBy`: string - Expert name or institution
- `verifiedDate`: Date - When answer was last verified
- `language`: string - Default "hi" (Hindi), supports future localization
- `status`: 'draft' | 'published' | 'archived' - Content workflow state
- `popularity`: number - View count for caching priority
- `averageRating`: number - Calculated from Feedback entries (0-5 stars)
- `createdAt`: Date - Record creation timestamp
- `updatedAt`: Date - Last modification timestamp

**TypeScript Interface:**

```typescript
export type CategoryType = 'crops' | 'pests' | 'weather' | 'schemes' | 'market' | 'equipment';

export type FAQStatus = 'draft' | 'published' | 'archived';

export interface FAQ {
  id: string;
  question: string;
  answer: string;
  category: CategoryType;
  subcategory?: string;
  tags: string[];
  source: string;
  verifiedBy: string;
  verifiedDate: Date;
  language: string;
  status: FAQStatus;
  popularity: number;
  averageRating: number;
  createdAt: Date;
  updatedAt: Date;
}

export interface FAQResponse {
  faq: FAQ;
  relatedFAQs: FAQ[];
}
```

**Relationships:**
- One FAQ has many Feedback entries (1:N)
- One FAQ may appear in many OfflineCache priority lists (N:M via caching strategy)

## 4.2 Feedback (User Ratings and Comments)

**Purpose:** Captures farmer satisfaction with FAQ answers to identify content gaps and measure success (85%+ query resolution goal from PRD).

**TypeScript Interface:**

```typescript
export interface Feedback {
  id: string;
  faqId: string;
  rating: number; // 1-5
  helpful: boolean | null;
  comment: string | null;
  sessionId: string;
  deviceInfo: string;
  createdAt: Date;
}

export interface FeedbackStats {
  faqId: string;
  totalRatings: number;
  averageRating: number;
  helpfulPercentage: number;
}
```

## 4.3 ImageDiagnosis (Crop Disease/Pest Recognition)

**Purpose:** Tracks AI-powered image recognition requests for analytics, quality monitoring, and farmer feedback loop (Epic 3 feature).

**TypeScript Interface:**

```typescript
export interface ImageDiagnosis {
  id: string;
  imageUrl: string;
  identifiedDisease: string;
  confidence: number; // 0-100
  treatment: string;
  sessionId: string;
  cropType: string | null;
  isCorrect: boolean | null;
  kindwiseRequestId: string;
  createdAt: Date;
}

export interface ImageUploadRequest {
  imageBase64: string;
  cropType?: string;
}

export interface ImageDiagnosisResponse {
  diagnosis: ImageDiagnosis;
  alternativeDiagnoses: Array<{
    disease: string;
    confidence: number;
  }>;
  requiresBetterPhoto: boolean;
}
```

## 4.4 AnalyticsEvent (Usage Tracking)

**Purpose:** Privacy-friendly usage tracking for measuring success metrics.

**TypeScript Interface:**

```typescript
export type EventType =
  | 'page_view'
  | 'search_query'
  | 'faq_view'
  | 'voice_input_used'
  | 'image_upload'
  | 'offline_cache_hit'
  | 'feedback_submitted';

export interface AnalyticsEvent {
  id: string;
  eventType: EventType;
  eventData: Record<string, any>;
  sessionId: string;
  timestamp: Date;
  deviceInfo: string;
  connectionType: 'online' | 'offline';
}
```

## 4.5 Category (Metadata for Navigation)

**Purpose:** Defines the icon-based navigation categories with localized labels.

**TypeScript Interface:**

```typescript
export interface Category {
  id: CategoryType;
  labelHindi: string;
  labelEnglish: string;
  iconName: string;
  displayOrder: number;
  description: string;
}
```

---
