# Execution Order - Step-by-Step Implementation Guide

This document provides the **exact order** to implement the content generation platform, from zero to production.

---

## Phase 0: Foundation (Days 1-3)

### Day 1: Repository & Monorepo Setup

#### Step 1: Initialize Repository
```bash
# Create repository
mkdir content-gen-platform && cd content-gen-platform
git init

# Initialize pnpm workspace
pnpm init

# Create workspace structure
mkdir -p apps/{web,mobile,worker} packages/{database,shared,ui,config}
```

#### Step 2: Setup Turbo & Root Config
```bash
# Install Turbo
pnpm add -D turbo @turbo/gen

# Create turbo.json (see PROJECT_STRUCTURE.md)
# Create pnpm-workspace.yaml

# Create .gitignore
cat > .gitignore << 'EOF'
node_modules
.next
.expo
dist
build
.env*.local
.DS_Store
*.log
EOF
```

#### Step 3: Setup TypeScript Configs
```bash
# Root tsconfig.json
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
EOF

# Create package configs (see packages/config/)
```

#### Step 4: Setup Shared Packages
```bash
# Database package
cd packages/database
pnpm init
pnpm add prisma @prisma/client
pnpm add -D typescript @types/node

# Shared package
cd ../shared
pnpm init
pnpm add zod
pnpm add -D typescript

# UI package
cd ../ui
pnpm init
pnpm add react react-dom
pnpm add -D typescript @types/react
```

**Checkpoint**: Run `pnpm install` from root - should succeed without errors.

---

### Day 2: Database & Docker Infrastructure

#### Step 1: Create Prisma Schema
```bash
cd packages/database

# Initialize Prisma
npx prisma init

# Edit schema.prisma (see DATABASE_SCHEMA.md)
# Copy the full schema
```

#### Step 2: Setup Docker Compose
```bash
cd ../../

# Create docker-compose.yml (see DEPLOYMENT.md)
# Start with minimal services: postgres, redis, minio
```

#### Step 3: Start Infrastructure
```bash
# Create .env
cat > .env << 'EOF'
DATABASE_URL="postgresql://contentgen:dev_password@localhost:5432/contentgen"
REDIS_URL="redis://localhost:6379"
NEXTAUTH_SECRET="dev_secret_change_in_production_min_32_chars"
NEXTAUTH_URL="http://localhost:3000"

MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin123
EOF

# Start services
docker-compose up -d postgres redis minio

# Wait for services to be ready
sleep 10

# Run migrations
cd packages/database
npx prisma migrate dev --name init
npx prisma generate
```

**Checkpoint**: Run `npx prisma studio` - should open Prisma Studio with empty tables.

---

### Day 3: Next.js Web App Foundation

#### Step 1: Create Next.js App
```bash
cd apps/web
pnpm create next-app@latest . --typescript --tailwind --app --src-dir --import-alias "@/*"

# Install dependencies
pnpm add @prisma/client @tanstack/react-query zustand
pnpm add next-auth @auth/prisma-adapter
pnpm add @trpc/server @trpc/client @trpc/react-query @trpc/next
pnpm add zod
pnpm add -D @types/node
```

#### Step 2: Setup Basic File Structure
```bash
# Create core directories
mkdir -p src/{components,lib,hooks,stores,server,types}
mkdir -p src/server/routers
mkdir -p src/lib/{auth,db,api}
```

#### Step 3: Setup Prisma Client
```typescript
// src/lib/db/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma = globalForPrisma.prisma ?? new PrismaClient({
  log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
})

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

#### Step 4: Setup tRPC
```typescript
// src/server/context.ts
import { prisma } from '@/lib/db/prisma'

export async function createContext() {
  return {
    prisma,
  }
}

export type Context = Awaited<ReturnType<typeof createContext>>
```

```typescript
// src/server/routers/index.ts
import { initTRPC } from '@trpc/server'
import { type Context } from '../context'

const t = initTRPC.context<Context>().create()

export const router = t.router
export const publicProcedure = t.procedure

export const appRouter = router({
  health: publicProcedure.query(() => ({ status: 'ok' })),
})

export type AppRouter = typeof appRouter
```

```typescript
// src/app/api/trpc/[trpc]/route.ts
import { fetchRequestHandler } from '@trpc/server/adapters/fetch'
import { appRouter } from '@/server/routers'
import { createContext } from '@/server/context'

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: '/api/trpc',
    req,
    router: appRouter,
    createContext,
  })

export { handler as GET, handler as POST }
```

#### Step 5: Setup tRPC Client
```typescript
// src/lib/api/trpc.ts
import { httpBatchLink } from '@trpc/client'
import { createTRPCNext } from '@trpc/next'
import type { AppRouter } from '@/server/routers'

export const trpc = createTRPCNext<AppRouter>({
  config() {
    return {
      links: [
        httpBatchLink({
          url: '/api/trpc',
        }),
      ],
    }
  },
})
```

#### Step 6: Test Setup
```bash
# Start dev server
pnpm dev

# Should run on http://localhost:3000
```

**Checkpoint**: Visit `/api/trpc/health` - should return `{"result":{"data":{"status":"ok"}}}`

---

## Phase 1: Authentication (Days 4-5)

### Day 4: NextAuth Setup

#### Step 1: Install NextAuth
```bash
cd apps/web
pnpm add next-auth @auth/prisma-adapter bcryptjs
pnpm add -D @types/bcryptjs
```

#### Step 2: Configure NextAuth
```typescript
// src/lib/auth/nextauth.ts
import { NextAuthOptions } from 'next-auth'
import CredentialsProvider from 'next-auth/providers/credentials'
import { PrismaAdapter } from '@auth/prisma-adapter'
import { prisma } from '@/lib/db/prisma'
import bcrypt from 'bcryptjs'

export const authOptions: NextAuthOptions = {
  adapter: PrismaAdapter(prisma),
  session: { strategy: 'jwt' },
  pages: {
    signIn: '/login',
  },
  providers: [
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) {
          throw new Error('Invalid credentials')
        }

        const user = await prisma.user.findUnique({
          where: { email: credentials.email },
        })

        if (!user || !user.password) {
          throw new Error('Invalid credentials')
        }

        const isValid = await bcrypt.compare(credentials.password, user.password)

        if (!isValid) {
          throw new Error('Invalid credentials')
        }

        return {
          id: user.id,
          email: user.email,
          name: user.name,
        }
      },
    }),
  ],
  callbacks: {
    async session({ session, token }) {
      if (token) {
        session.user.id = token.id as string
      }
      return session
    },
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id
      }
      return token
    },
  },
}
```

```typescript
// src/app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth'
import { authOptions } from '@/lib/auth/nextauth'

const handler = NextAuth(authOptions)

export { handler as GET, handler as POST }
```

#### Step 3: Create Auth Router (tRPC)
```typescript
// src/server/routers/auth.ts
import { router, publicProcedure } from '.'
import { z } from 'zod'
import bcrypt from 'bcryptjs'

export const authRouter = router({
  register: publicProcedure
    .input(
      z.object({
        email: z.string().email(),
        password: z.string().min(8),
        name: z.string().optional(),
      })
    )
    .mutation(async ({ ctx, input }) => {
      const exists = await ctx.prisma.user.findUnique({
        where: { email: input.email },
      })

      if (exists) {
        throw new Error('User already exists')
      }

      const hashedPassword = await bcrypt.hash(input.password, 10)

      const user = await ctx.prisma.user.create({
        data: {
          email: input.email,
          password: hashedPassword,
          name: input.name,
        },
      })

      return { success: true, userId: user.id }
    }),
})
```

#### Step 4: Create Login/Register Pages
```typescript
// src/app/(auth)/login/page.tsx
'use client'

import { signIn } from 'next-auth/react'
import { useState } from 'react'
import { useRouter } from 'next/navigation'

export default function LoginPage() {
  const router = useRouter()
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState('')

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setError('')

    const result = await signIn('credentials', {
      email,
      password,
      redirect: false,
    })

    if (result?.error) {
      setError('Invalid credentials')
    } else {
      router.push('/dashboard')
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center">
      <form onSubmit={handleSubmit} className="w-full max-w-md space-y-4">
        <h1 className="text-2xl font-bold">Login</h1>
        
        {error && <p className="text-red-500">{error}</p>}
        
        <input
          type="email"
          placeholder="Email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          className="w-full px-4 py-2 border rounded"
        />
        
        <input
          type="password"
          placeholder="Password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          className="w-full px-4 py-2 border rounded"
        />
        
        <button type="submit" className="w-full bg-blue-500 text-white py-2 rounded">
          Login
        </button>
      </form>
    </div>
  )
}
```

**Checkpoint**: Register and login should work, redirect to dashboard.

---

### Day 5: Protected Routes & Session Management

#### Step 1: Create Auth Context/Provider
```typescript
// src/components/providers/session-provider.tsx
'use client'

import { SessionProvider } from 'next-auth/react'

export default function Providers({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>
}
```

```typescript
// src/app/layout.tsx - wrap children with Providers
import Providers from '@/components/providers/session-provider'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

#### Step 2: Create Protected Route Middleware
```typescript
// middleware.ts (root)
export { default } from 'next-auth/middleware'

export const config = {
  matcher: ['/dashboard/:path*', '/projects/:path*', '/generate/:path*'],
}
```

#### Step 3: Create Dashboard Layout
```typescript
// src/app/(dashboard)/layout.tsx
import { getServerSession } from 'next-auth'
import { redirect } from 'next/navigation'
import { authOptions } from '@/lib/auth/nextauth'

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const session = await getServerSession(authOptions)

  if (!session) {
    redirect('/login')
  }

  return (
    <div className="min-h-screen">
      <nav className="bg-gray-800 text-white p-4">
        <div className="container mx-auto flex justify-between">
          <h1>Content Gen Platform</h1>
          <span>{session.user?.email}</span>
        </div>
      </nav>
      <main className="container mx-auto p-4">{children}</main>
    </div>
  )
}
```

**Checkpoint**: Protected routes should redirect to login if not authenticated.

---

## Phase 2: Job Queue & Workers (Days 6-7)

### Day 6: BullMQ Setup

#### Step 1: Install BullMQ
```bash
# In apps/web and apps/worker
pnpm add bullmq ioredis
pnpm add -D @types/ioredis
```

#### Step 2: Setup Queue Client
```typescript
// apps/web/src/lib/queue/bullmq.ts
import { Queue } from 'bullmq'
import Redis from 'ioredis'

const connection = new Redis(process.env.REDIS_URL!)

export const textQueue = new Queue('text-generation', { connection })
export const imageQueue = new Queue('image-generation', { connection })

export type TextJobData = {
  userId: string
  projectId: string
  prompt: string
  model?: string
  maxTokens?: number
}

export type ImageJobData = {
  userId: string
  projectId: string
  prompt: string
  negativePrompt?: string
  width?: number
  height?: number
  steps?: number
}
```

#### Step 3: Create Job Router (tRPC)
```typescript
// apps/web/src/server/routers/jobs.ts
import { router, publicProcedure } from '.'
import { z } from 'zod'
import { textQueue } from '@/lib/queue/bullmq'

export const jobsRouter = router({
  submitTextJob: publicProcedure
    .input(
      z.object({
        projectId: z.string(),
        prompt: z.string(),
        model: z.string().optional(),
      })
    )
    .mutation(async ({ ctx, input }) => {
      // Create job record
      const job = await ctx.prisma.job.create({
        data: {
          userId: 'user-id', // Get from session
          projectId: input.projectId,
          type: 'TEXT_GENERATION',
          status: 'QUEUED',
          input: input,
        },
      })

      // Add to queue
      await textQueue.add('generate', {
        jobId: job.id,
        userId: 'user-id',
        projectId: input.projectId,
        prompt: input.prompt,
        model: input.model || 'llama3.2',
      })

      return { jobId: job.id }
    }),

  getJobStatus: publicProcedure
    .input(z.object({ jobId: z.string() }))
    .query(async ({ ctx, input }) => {
      return await ctx.prisma.job.findUnique({
        where: { id: input.jobId },
      })
    }),
})
```

**Checkpoint**: Can submit jobs, they appear in database with QUEUED status.

---

### Day 7: Worker Implementation

#### Step 1: Create Worker Package
```bash
cd apps/worker
pnpm init
pnpm add bullmq ioredis @prisma/client
pnpm add -D typescript @types/node tsx
```

#### Step 2: Create Base Worker
```typescript
// apps/worker/src/workers/base.worker.ts
import { Worker, Job } from 'bullmq'
import { PrismaClient } from '@prisma/client'
import Redis from 'ioredis'

export abstract class BaseWorker<T = any> {
  protected worker: Worker
  protected prisma: PrismaClient

  constructor(queueName: string) {
    this.prisma = new PrismaClient()
    const connection = new Redis(process.env.REDIS_URL!)

    this.worker = new Worker(
      queueName,
      async (job: Job<T>) => {
        return await this.process(job)
      },
      { connection }
    )

    this.worker.on('completed', (job) => {
      console.log(`Job ${job.id} completed`)
    })

    this.worker.on('failed', (job, err) => {
      console.error(`Job ${job?.id} failed:`, err)
    })
  }

  protected abstract process(job: Job<T>): Promise<any>

  protected async updateJobStatus(
    jobId: string,
    status: string,
    data?: any
  ) {
    await this.prisma.job.update({
      where: { id: jobId },
      data: {
        status: status as any,
        ...data,
      },
    })
  }
}
```

#### Step 3: Create Text Worker (Placeholder)
```typescript
// apps/worker/src/workers/text.worker.ts
import { Job } from 'bullmq'
import { BaseWorker } from './base.worker'

type TextJobData = {
  jobId: string
  userId: string
  projectId: string
  prompt: string
  model: string
}

export class TextWorker extends BaseWorker<TextJobData> {
  constructor() {
    super('text-generation')
  }

  protected async process(job: Job<TextJobData>): Promise<void> {
    const { jobId, prompt } = job.data

    await this.updateJobStatus(jobId, 'PROCESSING', {
      startedAt: new Date(),
    })

    try {
      // TODO: Integrate with Ollama
      const result = `Generated text for: ${prompt}`

      await this.prisma.content.create({
        data: {
          jobId,
          userId: job.data.userId,
          projectId: job.data.projectId,
          type: 'TEXT',
          title: 'Generated Text',
          metadata: { prompt },
        },
      })

      await this.updateJobStatus(jobId, 'COMPLETED', {
        completedAt: new Date(),
        output: { result },
      })
    } catch (error) {
      await this.updateJobStatus(jobId, 'FAILED', {
        error: (error as Error).message,
      })
      throw error
    }
  }
}
```

#### Step 4: Create Worker Entry Point
```typescript
// apps/worker/src/index.ts
import { TextWorker } from './workers/text.worker'

console.log('Starting workers...')

const textWorker = new TextWorker()

process.on('SIGTERM', () => {
  console.log('Shutting down workers...')
  process.exit(0)
})
```

#### Step 5: Start Worker
```bash
# Add to package.json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}

# Run worker
pnpm dev
```

**Checkpoint**: Submit text job → worker picks it up → status changes to PROCESSING → COMPLETED

---

## Phase 3: Text Generation with Ollama (Days 8-10)

### Day 8: Ollama Integration

#### Step 1: Start Ollama Service
```bash
# Add to docker-compose.yml (see DEPLOYMENT.md)
docker-compose up -d ollama

# Pull model
docker-compose exec ollama ollama pull llama3.2
```

#### Step 2: Create Ollama Client
```typescript
// apps/worker/src/services/ollama.ts
import Ollama from 'ollama'

export class OllamaService {
  private client: Ollama

  constructor() {
    this.client = new Ollama({
      host: process.env.OLLAMA_URL || 'http://localhost:11434',
    })
  }

  async generate(prompt: string, model: string = 'llama3.2'): Promise<string> {
    const response = await this.client.generate({
      model,
      prompt,
      stream: false,
    })

    return response.response
  }

  async chat(messages: Array<{ role: string; content: string }>, model: string = 'llama3.2') {
    const response = await this.client.chat({
      model,
      messages,
      stream: false,
    })

    return response.message.content
  }
}
```

#### Step 3: Update Text Worker
```typescript
// apps/worker/src/workers/text.worker.ts
import { OllamaService } from '../services/ollama'

export class TextWorker extends BaseWorker<TextJobData> {
  private ollama: OllamaService

  constructor() {
    super('text-generation')
    this.ollama = new OllamaService()
  }

  protected async process(job: Job<TextJobData>): Promise<void> {
    const { jobId, prompt, model } = job.data

    await this.updateJobStatus(jobId, 'PROCESSING', {
      startedAt: new Date(),
    })

    try {
      const result = await this.ollama.generate(prompt, model)

      await this.prisma.content.create({
        data: {
          jobId,
          userId: job.data.userId,
          projectId: job.data.projectId,
          type: 'TEXT',
          title: prompt.slice(0, 50),
          metadata: {
            prompt,
            model,
            length: result.length,
          },
        },
      })

      await this.updateJobStatus(jobId, 'COMPLETED', {
        completedAt: new Date(),
        output: { text: result },
      })
    } catch (error) {
      await this.updateJobStatus(jobId, 'FAILED', {
        error: (error as Error).message,
      })
      throw error
    }
  }
}
```

**Checkpoint**: Submit text job → Ollama generates text → saved to database

---

### Days 9-10: Text Generation UI & Templates

Create UI components for text generation, implement templates, add real-time progress updates.

(Continue with remaining phases following same pattern...)

---

## Quick Reference: Critical Path

**Must complete in order:**
1. ✅ Monorepo setup
2. ✅ Database + Docker
3. ✅ Next.js + tRPC
4. ✅ Authentication
5. ✅ Job queue + workers
6. ✅ Ollama integration
7. Text generation UI
8. ComfyUI setup
9. Image generation worker
10. Image generation UI

**Can parallelize:**
- Mobile app (after auth is done)
- Advanced UI features
- Monitoring setup
- Documentation

**MVP Completion Criteria:**
- [ ] User can register/login
- [ ] User can create projects
- [ ] User can generate text (3+ templates)
- [ ] User can generate images
- [ ] Content saved and viewable
- [ ] Mobile app can authenticate and view content
- [ ] Docker Compose deployment works
