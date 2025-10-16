# 13. Development Workflow

## Local Development Setup

```bash
# Prerequisites: Node.js 20+, PostgreSQL 14+

# Clone repository
git clone https://github.com/your-org/ai_in_agriculture.git
cd ai_in_agriculture

# Install dependencies
npm install

# Setup environment
cp .env.example .env
cp apps/frontend/.env.example apps/frontend/.env.local
cp apps/backend/.env.example apps/backend/.env

# Configure DATABASE_URL in apps/backend/.env

# Run migrations
npm run migrate --workspace=@akm/backend

# Seed data
npm run seed --workspace=@akm/backend

# Start development servers
npm run dev
```

## Development Commands

```bash
# Start all services
npm run dev

# Start frontend only (http://localhost:5173)
npm run dev:frontend

# Start backend only (http://localhost:3000)
npm run dev:backend

# Run tests
npm test

# Lint
npm run lint

# Build for production
npm run build
```

## Environment Variables

**Frontend (.env.local):**
```
VITE_API_URL=http://localhost:3000/api/v1
```

**Backend (.env):**
```
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/akm_dev
KINDWISE_API_KEY=your_api_key
R2_ACCESS_KEY_ID=your_access_key
R2_SECRET_ACCESS_KEY=your_secret_key
```

---
