# 5. API Specification

Complete OpenAPI 3.0 specification for AKM's REST API. All endpoints are versioned under `/api/v1/` for future compatibility.

## REST API Specification

```yaml
openapi: 3.0.0
info:
  title: Agri Knowledge Mentor (AKM) API
  version: 1.0.0
  description: |
    REST API for the AKM agricultural knowledge platform serving farmers in rural India.

    **Key Features:**
    - Full-text search optimized for Hindi language queries
    - Offline-first support via cacheable responses
    - Anonymous usage (no authentication required in v1)
    - Rate limiting: 100 requests/minute per IP

servers:
  - url: https://api.akm.example.in/api/v1
    description: Production API (Railway deployment)
  - url: http://localhost:3000/api/v1
    description: Local development server

paths:
  /faqs:
    get:
      summary: List FAQs with pagination and filtering
      parameters:
        - name: category
          in: query
          schema:
            type: string
            enum: [crops, pests, weather, schemes, market, equipment]
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: offset
          in: query
          schema:
            type: integer
            default: 0
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  data:
                    type: object
                    properties:
                      faqs:
                        type: array
                        items:
                          $ref: '#/components/schemas/FAQ'
                      total:
                        type: integer

  /faqs/{id}:
    get:
      summary: Get single FAQ by ID with related questions
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: FAQ details

  /faqs/popular:
    get:
      summary: Get most popular FAQs for offline caching priority
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            default: 50
      responses:
        '200':
          description: Popular FAQs sorted by view count

  /search:
    get:
      summary: Full-text search across FAQ database
      parameters:
        - name: q
          in: query
          required: true
          schema:
            type: string
            minLength: 2
        - name: category
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Search results ranked by relevance

  /feedback:
    post:
      summary: Submit rating and feedback for an FAQ
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - faqId
                - rating
                - sessionId
              properties:
                faqId:
                  type: string
                rating:
                  type: integer
                  minimum: 1
                  maximum: 5
                helpful:
                  type: boolean
                comment:
                  type: string
                sessionId:
                  type: string
      responses:
        '201':
          description: Feedback submitted successfully

  /diagnose/upload:
    post:
      summary: Upload crop image for disease/pest identification
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                image:
                  type: string
                  format: binary
                sessionId:
                  type: string
      responses:
        '200':
          description: Diagnosis completed

  /analytics/event:
    post:
      summary: Track usage event (privacy-friendly)
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - eventType
                - sessionId
              properties:
                eventType:
                  type: string
                eventData:
                  type: object
                sessionId:
                  type: string
      responses:
        '202':
          description: Event accepted for processing

  /health:
    get:
      summary: API health check
      responses:
        '200':
          description: API is healthy

components:
  schemas:
    FAQ:
      type: object
      properties:
        id:
          type: string
          format: uuid
        question:
          type: string
        answer:
          type: string
        category:
          type: string
        averageRating:
          type: number
```

---
