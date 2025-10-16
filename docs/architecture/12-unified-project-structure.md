# 12. Unified Project Structure

Complete monorepo layout using npm workspaces:

```
ai_in_agriculture/
│
├── .github/workflows/         # CI/CD workflows
│   ├── ci.yml
│   └── deploy.yml
│
├── apps/
│   ├── frontend/              # Preact PWA
│   │   ├── public/
│   │   │   ├── icons/
│   │   │   └── manifest.json
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── styles/
│   │   │   ├── state.ts
│   │   │   └── main.tsx
│   │   ├── tests/
│   │   ├── vite.config.ts
│   │   └── package.json
│   │
│   └── backend/               # Express API
│       ├── src/
│       │   ├── routes/
│       │   ├── controllers/
│       │   ├── services/
│       │   ├── repositories/
│       │   ├── middleware/
│       │   ├── utils/
│       │   └── server.ts
│       ├── migrations/
│       ├── tests/
│       └── package.json
│
├── packages/
│   └── shared/                # Shared types/constants
│       ├── src/
│       │   ├── types/
│       │   ├── constants/
│       │   └── utils/
│       └── package.json
│
├── scripts/                   # Build scripts
├── docs/                      # Documentation
│   ├── prd.md
│   └── architecture.md
│
├── package.json               # Root workspace config
└── README.md
```

## Root package.json

```json
{
  "name": "@akm/root",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "concurrently \"npm run dev:frontend\" \"npm run dev:backend\"",
    "dev:frontend": "npm run dev --workspace=@akm/frontend",
    "dev:backend": "npm run dev --workspace=@akm/backend",
    "build": "npm run build --workspaces",
    "test": "npm run test --workspaces"
  }
}
```

---
