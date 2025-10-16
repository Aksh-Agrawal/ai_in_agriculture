# 14. Deployment Architecture

## Deployment Strategy

**Frontend:**
- Platform: Netlify
- Build: `npm run build --workspace=@akm/frontend`
- Output: `apps/frontend/dist`

**Backend:**
- Platform: Railway
- Build: `npm run build --workspace=@akm/backend`
- Start: `npm run start --workspace=@akm/backend`

## CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: akm_test

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

## Environments

| Environment | Frontend URL | Backend URL | Purpose |
|-------------|--------------|-------------|---------|
| Development | http://localhost:5173 | http://localhost:3000 | Local dev |
| Staging | https://staging.akm.in | https://api-staging.akm.in | Testing |
| Production | https://akm.in | https://api.akm.in | Live |

---
