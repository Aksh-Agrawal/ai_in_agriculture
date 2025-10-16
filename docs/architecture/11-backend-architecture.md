# 11. Backend Architecture

## 11.1 Service Architecture

### Controller/Route Organization

```
backend/src/
├── routes/              # Route definitions
├── controllers/         # Request handlers
├── services/           # Business logic
├── repositories/       # Data access layer
├── middleware/         # Express middleware
├── utils/              # Helper utilities
├── config/             # Configuration
└── server.ts           # Express app entry
```

### Controller Template

```typescript
// controllers/faq.controller.ts
import { Request, Response, NextFunction } from 'express';
import { faqService } from '../services/faq.service';
import { ApiError } from '../utils/errors';

export const faqController = {
  async listFAQs(req: Request, res: Response, next: NextFunction) {
    try {
      const { category, limit = '20', offset = '0' } = req.query;

      const parsedLimit = Math.min(parseInt(limit as string, 10), 100);
      const parsedOffset = parseInt(offset as string, 10);

      const result = await faqService.listFAQs({
        category: category as string,
        limit: parsedLimit,
        offset: parsedOffset
      });

      res.json({ success: true, data: result });
    } catch (error) {
      next(error);
    }
  },

  async getFAQById(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params;
      const result = await faqService.getFAQById(id);

      if (!result) {
        throw new ApiError('FAQ not found', 404);
      }

      res.json({ success: true, data: result });
    } catch (error) {
      next(error);
    }
  }
};
```

## 11.2 Database Architecture

### Data Access Layer (Repository Pattern)

```typescript
// repositories/base.repository.ts
import { Pool } from 'pg';
import { db } from '../utils/db';

export abstract class BaseRepository<T> {
  protected pool: Pool;
  protected tableName: string;

  constructor(tableName: string) {
    this.pool = db;
    this.tableName = tableName;
  }

  protected async query(text: string, params?: any[]) {
    return this.pool.query<T>(text, params);
  }

  async findById(id: string): Promise<T | null> {
    const result = await this.query(
      `SELECT * FROM ${this.tableName} WHERE id = $1`,
      [id]
    );
    return result.rows[0] || null;
  }

  async create(data: Partial<T>): Promise<T> {
    const keys = Object.keys(data);
    const values = Object.values(data);
    const placeholders = keys.map((_, i) => `$${i + 1}`).join(', ');

    const result = await this.query(
      `INSERT INTO ${this.tableName} (${keys.join(', ')})
       VALUES (${placeholders}) RETURNING *`,
      values
    );
    return result.rows[0];
  }
}
```

```typescript
// repositories/faq.repository.ts
import { BaseRepository } from './base.repository';
import type { FAQ } from '@akm/shared/types';

export class FAQRepository extends BaseRepository<FAQ> {
  constructor() {
    super('faqs');
  }

  async list(filters: any) {
    const conditions: string[] = [];
    const params: any[] = [];

    if (filters.category) {
      conditions.push(`category = $${params.length + 1}`);
      params.push(filters.category);
    }

    const whereClause = conditions.length > 0
      ? `WHERE ${conditions.join(' AND ')}`
      : '';

    const result = await this.query(
      `SELECT * FROM ${this.tableName} ${whereClause}
       ORDER BY popularity DESC
       LIMIT $${params.length + 1} OFFSET $${params.length + 2}`,
      [...params, filters.limit, filters.offset]
    );

    return result.rows;
  }

  async search(query: string, category?: string, limit = 10) {
    const result = await this.query(
      `SELECT * FROM search_faqs($1, $2, $3)`,
      [query, category || null, limit]
    );
    return result.rows;
  }

  async incrementPopularity(id: string) {
    await this.query(
      `UPDATE ${this.tableName} SET popularity = popularity + 1 WHERE id = $1`,
      [id]
    );
  }
}

export const faqRepository = new FAQRepository();
```

## 11.3 Authentication and Authorization

**MVP (Phase 1): No Authentication**

```typescript
// middleware/auth.ts
export function requireAuth(req: Request, res: Response, next: NextFunction) {
  // MVP: Skip authentication
  // Phase 2: Validate JWT token
  next();
}
```

---
