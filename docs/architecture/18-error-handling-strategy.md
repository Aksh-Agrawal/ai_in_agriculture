# 18. Error Handling Strategy

## Error Flow

```mermaid
sequenceDiagram
    Client->>API: Request
    API->>Service: Business logic
    Service->>Repository: Data access
    Repository->>DB: Query
    DB-->>Repository: Error
    Repository-->>Service: throw DBError
    Service-->>API: throw ServiceError
    API->>API: Error middleware
    API-->>Client: {success: false, error}
```

## Error Response Format

```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

## Frontend Error Handling

```typescript
try {
  const data = await api.getFAQById(id);
  return data;
} catch (error) {
  if (error instanceof APIError) {
    if (error.statusCode === 404) {
      showNotification('FAQ not found');
    } else if (error.statusCode >= 500) {
      showNotification('Server error');
    }
  }
  throw error;
}
```

## Backend Error Handling

```typescript
// middleware/errorHandler.ts
export function errorHandler(err: Error, req: Request, res: Response, next: NextFunction) {
  logger.error('Request error', { error: err.message, path: req.path });

  if (err instanceof ApiError) {
    return res.status(err.statusCode).json({
      success: false,
      error: err.message
    });
  }

  res.status(500).json({
    success: false,
    error: 'Internal server error'
  });
}
```

---
