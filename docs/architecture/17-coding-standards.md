# 17. Coding Standards

## Critical Fullstack Rules

- **Type Sharing:** Always define types in `packages/shared` and import
- **API Calls:** Never make direct HTTP calls - use service layer
- **Environment Variables:** Access via config, never `process.env` directly
- **Error Handling:** All API routes use standard error handler
- **State Updates:** Never mutate state - use Preact Signals `.value`
- **Database Access:** Always use repository pattern
- **Async Operations:** Always use try-catch with async/await

## Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `UserProfile.tsx` |
| Hooks | camelCase with 'use' | - | `useAuth.ts` |
| API Routes | - | kebab-case | `/api/user-profile` |
| DB Tables | - | snake_case | `user_profiles` |
| Service Methods | camelCase | camelCase | `getFAQById()` |

---
