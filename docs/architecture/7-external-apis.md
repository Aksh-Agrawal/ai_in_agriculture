# 7. External APIs

## 7.1 Kindwise Plant ID API

**Purpose:** AI-powered identification of crop diseases, pests, and nutrient deficiencies from uploaded images.

**Documentation:** https://plant.id/docs

**Base URL:** `https://api.plant.id/v3/`

**Authentication:** API Key via HTTP header

**Rate Limits:**
- Free tier: 100 requests/day
- Paid tier: 500-5000 requests/month (€19-€99/month)

**Key Endpoints:**

```
POST /identification - Identify disease/pest from image
GET /health_check - Verify API availability
```

**Integration Notes:**
- Circuit breaker: If API fails, show "Image recognition temporarily unavailable"
- Image preprocessing: Resize to max 1500px, convert to JPEG 85% quality
- Cost optimization: Track daily usage, alert at 80 requests/day, user limit 3 uploads/session

## 7.2 Cloudflare R2 (S3-Compatible Storage)

**Purpose:** Cost-effective object storage for uploaded crop images with CDN delivery.

**Authentication:** S3-compatible access keys

**Rate Limits:** Free tier: 10 GB storage, 10 million operations/month

**Key Operations:**
- Upload Image (PutObject)
- Delete Image (DeleteObject) - Cleanup job for images >90 days old

**Integration Notes:**
- Images stored with unique filenames: `sessionId_timestamp_hash.jpg`
- 90-day retention policy for privacy and cost optimization
- CDN enabled for fast delivery

## 7.3 Web Speech API (Browser-Native)

**Purpose:** Voice input and text-to-speech output for low-literacy accessibility.

**Browser Support:**
- Chrome/Edge: Full support
- Firefox: Limited support
- Graceful degradation to text input

**Key Operations:**
- Voice Input (SpeechRecognition): Hindi language support (`lang='hi-IN'`)
- Text-to-Speech (SpeechSynthesis): Read FAQ answers aloud

**Integration Notes:**
- Always show transcript for user confirmation
- Requires internet connection (server-side processing)
- Fallback to text input if unavailable

---
