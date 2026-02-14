# Quick Reference Guide

One-page reference for the most important commands, configs, and patterns.

---

## 🚀 Essential Commands

### Initial Setup
```bash
# Clone and setup
git clone <repo>
cd content-gen-platform
pnpm install

# Start infrastructure
docker-compose up -d

# Database setup
cd packages/database
npx prisma migrate dev --name init
npx prisma generate
npx prisma db seed

# Start all services
pnpm dev
```

### Development
```bash
# Start specific apps
pnpm dev:web          # Next.js on :3000
pnpm dev:mobile       # Expo on :8081
pnpm dev:worker       # BullMQ workers

# Database operations
pnpm db:migrate       # Run migrations
pnpm db:push          # Push schema changes
pnpm db:seed          # Seed database
pnpm db:studio        # Prisma Studio GUI

# Build
pnpm build            # Build all apps
pnpm lint             # Lint all code
pnpm test             # Run tests
```

### Docker Operations
```bash
# Start all services
docker-compose up -d

# Start specific services
docker-compose up -d postgres redis minio

# View logs
docker-compose logs -f web
docker-compose logs -f worker

# Restart service
docker-compose restart web

# Stop all
docker-compose down

# Clean everything
docker-compose down -v  # Remove volumes too
```

### Ollama Operations
```bash
# Pull models
docker-compose exec ollama ollama pull llama3.2
docker-compose exec ollama ollama pull mistral

# List models
docker-compose exec ollama ollama list

# Test generation
docker-compose exec ollama ollama run llama3.2 "Hello, world!"
```

### Prisma Commands
```bash
# Create migration
npx prisma migrate dev --name description

# Apply migrations (production)
npx prisma migrate deploy

# Reset database (development)
npx prisma migrate reset

# Generate client
npx prisma generate

# Format schema
npx prisma format

# Open Studio
npx prisma studio
```

---

## 📁 Key File Locations

### Configuration
```
.env                              # Environment variables
docker-compose.yml                # Infrastructure
turbo.json                        # Turborepo config
pnpm-workspace.yaml               # Workspace definition
```

### Database
```
packages/database/prisma/schema.prisma    # Prisma schema
packages/database/prisma/migrations/      # Migration history
packages/database/src/client.ts           # Prisma client
```

### Web App (Next.js)
```
apps/web/src/app/                         # App Router pages
apps/web/src/server/routers/              # tRPC routers
apps/web/src/lib/auth/nextauth.ts         # NextAuth config
apps/web/src/lib/db/prisma.ts             # DB connection
apps/web/src/lib/queue/bullmq.ts          # Queue client
```

### Workers
```
apps/worker/src/index.ts                  # Worker entry
apps/worker/src/workers/                  # Worker implementations
apps/worker/src/services/                 # AI service clients
```

### Mobile App (Expo)
```
apps/mobile/src/app/                      # Expo Router
apps/mobile/src/lib/api/trpc.ts           # tRPC client
```

---

## 🔧 Essential Code Snippets

### tRPC Procedure
```typescript
// apps/web/src/server/routers/example.ts
import { router, publicProcedure } from '.'
import { z } from 'zod'

export const exampleRouter = router({
  create: publicProcedure
    .input(z.object({ name: z.string() }))
    .mutation(async ({ ctx, input }) => {
      return await ctx.prisma.example.create({
        data: { name: input.name },
      })
    }),
    
  list: publicProcedure
    .query(async ({ ctx }) => {
      return await ctx.prisma.example.findMany()
    }),
})
```

### React Query Hook
```typescript
// Client component
'use client'
import { trpc } from '@/lib/api/trpc'

export function ExampleComponent() {
  const { data, isLoading } = trpc.example.list.useQuery()
  const createMutation = trpc.example.create.useMutation()
  
  const handleCreate = () => {
    createMutation.mutate({ name: 'Test' })
  }
  
  if (isLoading) return <div>Loading...</div>
  
  return (
    <div>
      {data?.map(item => <div key={item.id}>{item.name}</div>)}
      <button onClick={handleCreate}>Create</button>
    </div>
  )
}
```

### Submit Job
```typescript
// apps/web/src/server/routers/jobs.ts
import { textQueue } from '@/lib/queue/bullmq'

export const jobsRouter = router({
  submitTextJob: publicProcedure
    .input(z.object({
      projectId: z.string(),
      prompt: z.string(),
    }))
    .mutation(async ({ ctx, input }) => {
      const job = await ctx.prisma.job.create({
        data: {
          userId: ctx.session.user.id,
          projectId: input.projectId,
          type: 'TEXT_GENERATION',
          status: 'QUEUED',
          input,
        },
      })
      
      await textQueue.add('generate', {
        jobId: job.id,
        ...input,
      })
      
      return { jobId: job.id }
    }),
})
```

### Worker Process Job
```typescript
// apps/worker/src/workers/text.worker.ts
import { BaseWorker } from './base.worker'
import { OllamaService } from '../services/ollama'

export class TextWorker extends BaseWorker {
  private ollama = new OllamaService()
  
  constructor() {
    super('text-generation')
  }
  
  protected async process(job: Job) {
    const { jobId, prompt } = job.data
    
    await this.updateJobStatus(jobId, 'PROCESSING', {
      startedAt: new Date(),
    })
    
    const result = await this.ollama.generate(prompt)
    
    await this.prisma.content.create({
      data: {
        jobId,
        type: 'TEXT',
        title: prompt.slice(0, 50),
        metadata: { prompt },
      },
    })
    
    await this.updateJobStatus(jobId, 'COMPLETED', {
      completedAt: new Date(),
      output: { text: result },
    })
  }
}
```

### Protected API Route
```typescript
// apps/web/src/server/routers/protected.ts
import { router, protectedProcedure } from '.'

// In index.ts, define protectedProcedure
export const protectedProcedure = publicProcedure.use(
  async ({ ctx, next }) => {
    if (!ctx.session?.user) {
      throw new Error('Unauthorized')
    }
    return next({
      ctx: {
        ...ctx,
        session: ctx.session,
      },
    })
  }
)

export const protectedRouter = router({
  getMyProjects: protectedProcedure
    .query(async ({ ctx }) => {
      return await ctx.prisma.project.findMany({
        where: { userId: ctx.session.user.id },
      })
    }),
})
```

---

## 🔐 Environment Variables

### Required (.env)
```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/contentgen"

# Auth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"

# Redis
REDIS_URL="redis://localhost:6379"

# MinIO (S3)
S3_ENDPOINT="http://localhost:9000"
S3_BUCKET="contentgen"
S3_ACCESS_KEY="minioadmin"
S3_SECRET_KEY="minioadmin123"
S3_REGION="us-east-1"

# AI Services
OLLAMA_URL="http://localhost:11434"
COMFYUI_URL="http://localhost:8188"
```

### Optional (.env)
```bash
# OAuth (Google)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# OAuth (GitHub)
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""

# Hugging Face (alternative to Ollama)
HF_TOKEN=""

# Monitoring
SENTRY_DSN=""
```

---

## 📊 Service Ports

| Service | Port | URL | Purpose |
|---------|------|-----|---------|
| Next.js Web | 3000 | http://localhost:3000 | Web application |
| Expo Metro | 8081 | - | Mobile dev server |
| PostgreSQL | 5432 | - | Database |
| Redis | 6379 | - | Cache + Queue |
| MinIO API | 9000 | http://localhost:9000 | S3 storage |
| MinIO Console | 9001 | http://localhost:9001 | Storage UI |
| Ollama | 11434 | http://localhost:11434 | Text generation |
| ComfyUI | 8188 | http://localhost:8188 | Image/Video gen |
| Qdrant | 6333 | http://localhost:6333 | Vector DB |
| Prisma Studio | 5555 | http://localhost:5555 | Database GUI |

---

## 🎯 Common Tasks

### Add New tRPC Router
```bash
# 1. Create router file
touch apps/web/src/server/routers/myrouter.ts

# 2. Define router
# (see code snippet above)

# 3. Add to index.ts
# apps/web/src/server/routers/index.ts
export const appRouter = router({
  // ...existing routers
  myrouter: myrouterRouter,
})
```

### Add Database Table
```bash
# 1. Edit schema
# packages/database/prisma/schema.prisma

# 2. Create migration
cd packages/database
npx prisma migrate dev --name add_mytable

# 3. Generate client
npx prisma generate
```

### Add New AI Model
```bash
# For Ollama
docker-compose exec ollama ollama pull modelname

# For ComfyUI
# Download model to: comfyui_data/models/checkpoints/
```

### Deploy New Version
```bash
# 1. Build images
docker-compose build web worker

# 2. Push to registry (optional)
docker tag contentgen-web:latest registry.io/contentgen-web:v1.0.0
docker push registry.io/contentgen-web:v1.0.0

# 3. Update and restart
docker-compose up -d

# 4. Run migrations
docker-compose exec web npx prisma migrate deploy
```

---

## 🐛 Troubleshooting

### Database connection errors
```bash
# Check PostgreSQL is running
docker-compose ps postgres

# Check connection string
echo $DATABASE_URL

# Reset database
cd packages/database
npx prisma migrate reset
```

### Redis connection errors
```bash
# Check Redis is running
docker-compose ps redis

# Test connection
docker-compose exec redis redis-cli ping
# Should return PONG
```

### Ollama model not found
```bash
# List available models
docker-compose exec ollama ollama list

# Pull missing model
docker-compose exec ollama ollama pull llama3.2

# Test generation
docker-compose exec ollama ollama run llama3.2 "test"
```

### Worker not processing jobs
```bash
# Check worker logs
docker-compose logs -f worker

# Check Redis queue
docker-compose exec redis redis-cli
> KEYS bull:*
> LLEN bull:text-generation:wait

# Restart worker
docker-compose restart worker
```

### Next.js build errors
```bash
# Clear cache
rm -rf apps/web/.next
rm -rf node_modules/.cache

# Rebuild
pnpm build
```

### Prisma client out of sync
```bash
# Regenerate client
cd packages/database
npx prisma generate

# Rebuild apps
cd ../..
pnpm build
```

---

## 📈 Performance Optimization

### Database
```sql
-- Add indexes for common queries
CREATE INDEX idx_content_user_created ON "Content" ("userId", "createdAt" DESC);
CREATE INDEX idx_job_status ON "Job" ("status", "priority" DESC);

-- Analyze tables
ANALYZE "Content";
ANALYZE "Job";
```

### Redis
```bash
# Check memory usage
docker-compose exec redis redis-cli INFO memory

# Set maxmemory policy
# In docker-compose.yml:
# command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
```

### Next.js
```typescript
// Enable experimental features
// next.config.js
module.exports = {
  experimental: {
    serverActions: true,
    optimizePackageImports: ['@/components/ui'],
  },
  images: {
    domains: ['localhost'],
  },
}
```

---

## 🔒 Security Checklist

- [ ] Change default passwords (PostgreSQL, MinIO)
- [ ] Generate secure NEXTAUTH_SECRET (32+ chars)
- [ ] Enable HTTPS in production (nginx/Caddy)
- [ ] Set rate limiting on API routes
- [ ] Validate all inputs with Zod schemas
- [ ] Use prepared statements (Prisma does this)
- [ ] Set CORS properly
- [ ] Enable CSRF protection
- [ ] Sanitize file uploads
- [ ] Set secure session cookies (httpOnly, secure, sameSite)

---

## 📝 Git Workflow

```bash
# Feature branch
git checkout -b feature/my-feature

# Commit changes
git add .
git commit -m "feat: add my feature"

# Push and create PR
git push origin feature/my-feature

# After merge, update main
git checkout main
git pull origin main

# Clean up
git branch -d feature/my-feature
```

### Commit Message Convention
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Formatting
- `refactor:` Code restructuring
- `test:` Tests
- `chore:` Maintenance

---

## 💾 Backup & Restore

### Database Backup
```bash
# Backup
docker-compose exec postgres pg_dump -U contentgen contentgen > backup.sql

# Restore
docker-compose exec -T postgres psql -U contentgen contentgen < backup.sql
```

### MinIO Backup
```bash
# Install mc (MinIO client)
docker run --rm -v $(pwd):/data minio/mc alias set local http://localhost:9000 minioadmin minioadmin123

# Backup
docker run --rm -v $(pwd):/data minio/mc mirror local/contentgen /data/minio-backup

# Restore
docker run --rm -v $(pwd):/data minio/mc mirror /data/minio-backup local/contentgen
```

### Redis Backup
```bash
# Backup
docker-compose exec redis redis-cli SAVE
docker cp $(docker-compose ps -q redis):/data/dump.rdb ./redis-backup.rdb

# Restore
docker cp redis-backup.rdb $(docker-compose ps -q redis):/data/dump.rdb
docker-compose restart redis
```

---

## 🎓 Useful Links

- **Next.js**: https://nextjs.org/docs
- **Prisma**: https://www.prisma.io/docs
- **tRPC**: https://trpc.io/docs
- **BullMQ**: https://docs.bullmq.io
- **Ollama**: https://ollama.ai/library
- **ComfyUI**: https://github.com/comfyanonymous/ComfyUI
- **Expo**: https://docs.expo.dev

---

## 🎉 Quick Wins

### Day 1
- [ ] Setup monorepo
- [ ] Start Docker services
- [ ] Run database migrations
- [ ] Access Prisma Studio

### Week 1
- [ ] User authentication working
- [ ] Create first project
- [ ] Submit first job
- [ ] See job in database

### Month 1
- [ ] Text generation working
- [ ] Image generation working
- [ ] Mobile app connects
- [ ] Deploy to staging
