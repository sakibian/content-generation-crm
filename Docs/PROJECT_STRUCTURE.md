# Project Structure

## Monorepo Layout

```
content-gen-platform/
├── apps/
│   ├── web/                    # Next.js web application
│   ├── mobile/                 # Expo mobile application
│   ├── worker/                 # BullMQ workers
│   └── api/                    # Standalone API (optional)
├── packages/
│   ├── database/               # Prisma schema & client
│   ├── shared/                 # Shared types & utilities
│   ├── ui/                     # Shared UI components
│   └── config/                 # Shared configs (TS, ESLint, etc.)
├── docker/
│   ├── Dockerfile.web
│   ├── Dockerfile.worker
│   └── docker-compose.yml
├── k8s/                        # Kubernetes manifests
├── Docs/                       # Documentation
├── scripts/                    # Build & deployment scripts
├── .github/
│   └── workflows/              # CI/CD pipelines
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
└── README.md
```

---

## apps/web/ (Next.js)

```
apps/web/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth routes group
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── (dashboard)/        # Protected routes group
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx        # Dashboard home
│   │   │   ├── projects/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/
│   │   │   ├── generate/
│   │   │   │   ├── text/
│   │   │   │   ├── image/
│   │   │   │   ├── audio/
│   │   │   │   └── video/
│   │   │   ├── library/
│   │   │   └── settings/
│   │   ├── api/                # API routes
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   ├── trpc/
│   │   │   │   └── [trpc]/
│   │   │   ├── webhooks/
│   │   │   └── health/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/             # React components
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── projects/
│   │   │   ├── generation/
│   │   │   └── content/
│   │   └── layouts/
│   ├── lib/                    # Utilities
│   │   ├── api/
│   │   │   ├── trpc.ts         # tRPC client
│   │   │   └── client.ts
│   │   ├── auth/
│   │   │   └── nextauth.ts
│   │   ├── db/
│   │   │   └── prisma.ts
│   │   ├── storage/
│   │   │   └── s3.ts
│   │   ├── queue/
│   │   │   └── bullmq.ts
│   │   └── utils.ts
│   ├── server/                 # Server-side code
│   │   ├── routers/            # tRPC routers
│   │   │   ├── auth.ts
│   │   │   ├── projects.ts
│   │   │   ├── content.ts
│   │   │   ├── jobs.ts
│   │   │   └── index.ts
│   │   └── context.ts
│   ├── hooks/                  # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useProjects.ts
│   │   ├── useJobStatus.ts
│   │   └── useWebSocket.ts
│   ├── stores/                 # Zustand stores
│   │   ├── authStore.ts
│   │   ├── uiStore.ts
│   │   └── generationStore.ts
│   ├── types/
│   │   └── index.ts
│   └── styles/
│       └── globals.css
├── public/
│   ├── images/
│   └── fonts/
├── prisma/                     # If not using shared package
│   ├── schema.prisma
│   └── seed.ts
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── Dockerfile
└── package.json
```

---

## apps/mobile/ (Expo)

```
apps/mobile/
├── src/
│   ├── app/                    # Expo Router
│   │   ├── (auth)/
│   │   │   ├── login.tsx
│   │   │   └── register.tsx
│   │   ├── (tabs)/             # Bottom tabs
│   │   │   ├── _layout.tsx
│   │   │   ├── index.tsx       # Home
│   │   │   ├── projects.tsx
│   │   │   ├── generate.tsx
│   │   │   └── profile.tsx
│   │   ├── project/
│   │   │   └── [id].tsx
│   │   ├── _layout.tsx
│   │   └── index.tsx
│   ├── components/
│   │   ├── ui/                 # React Native Paper components
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── projects/
│   │   │   ├── generation/
│   │   │   └── content/
│   │   └── layouts/
│   ├── lib/
│   │   ├── api/
│   │   │   └── trpc.ts         # tRPC client
│   │   ├── auth/
│   │   │   └── storage.ts      # Secure token storage
│   │   ├── storage/
│   │   │   └── async-storage.ts
│   │   └── utils.ts
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useProjects.ts
│   │   └── useNetworkStatus.ts
│   ├── stores/
│   │   ├── authStore.ts
│   │   └── offlineStore.ts
│   ├── types/
│   │   └── index.ts
│   └── theme/
│       └── index.ts
├── assets/
│   ├── images/
│   ├── fonts/
│   └── icons/
├── app.json
├── babel.config.js
├── tsconfig.json
└── package.json
```

---

## apps/worker/ (BullMQ Workers)

```
apps/worker/
├── src/
│   ├── index.ts                # Worker entry point
│   ├── queues/                 # Queue definitions
│   │   ├── text.queue.ts
│   │   ├── image.queue.ts
│   │   ├── audio.queue.ts
│   │   └── video.queue.ts
│   ├── workers/                # Worker implementations
│   │   ├── base.worker.ts      # Base worker class
│   │   ├── text/
│   │   │   ├── text.worker.ts
│   │   │   └── templates/
│   │   ├── image/
│   │   │   ├── image.worker.ts
│   │   │   ├── comfyui.client.ts
│   │   │   └── workflows/
│   │   ├── audio/
│   │   │   ├── audio.worker.ts
│   │   │   └── bark.client.ts
│   │   └── video/
│   │       ├── video.worker.ts
│   │       └── ffmpeg.ts
│   ├── services/               # External service clients
│   │   ├── ollama.ts
│   │   ├── comfyui.ts
│   │   ├── bark.ts
│   │   └── whisper.ts
│   ├── lib/
│   │   ├── db/
│   │   │   └── prisma.ts
│   │   ├── storage/
│   │   │   └── s3.ts
│   │   ├── queue/
│   │   │   └── bullmq.ts
│   │   └── logger.ts
│   ├── types/
│   │   └── jobs.ts
│   └── utils/
│       ├── progress.ts
│       └── retry.ts
├── Dockerfile
├── tsconfig.json
└── package.json
```

---

## packages/database/

```
packages/database/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── src/
│   ├── client.ts               # Prisma client singleton
│   ├── types.ts                # Generated types
│   └── index.ts
├── tsconfig.json
└── package.json
```

---

## packages/shared/

```
packages/shared/
├── src/
│   ├── types/                  # Shared TypeScript types
│   │   ├── user.ts
│   │   ├── project.ts
│   │   ├── content.ts
│   │   ├── job.ts
│   │   └── index.ts
│   ├── schemas/                # Zod validation schemas
│   │   ├── auth.schema.ts
│   │   ├── project.schema.ts
│   │   ├── content.schema.ts
│   │   └── index.ts
│   ├── constants/
│   │   ├── content-types.ts
│   │   ├── job-status.ts
│   │   └── index.ts
│   ├── utils/
│   │   ├── date.ts
│   │   ├── string.ts
│   │   └── validation.ts
│   └── index.ts
├── tsconfig.json
└── package.json
```

---

## packages/ui/ (Shared Components)

```
packages/ui/
├── src/
│   ├── components/
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   ├── modal.tsx
│   │   └── index.ts
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   ├── useMediaQuery.ts
│   │   └── index.ts
│   ├── utils/
│   │   └── cn.ts
│   └── index.ts
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## packages/config/

```
packages/config/
├── eslint/
│   ├── next.js
│   ├── react-native.js
│   └── node.js
├── typescript/
│   ├── base.json
│   ├── nextjs.json
│   └── react-native.json
└── tailwind/
    └── base.js
```

---

## Root Configuration Files

### pnpm-workspace.yaml
```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### turbo.json
```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "outputs": []
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": []
    }
  }
}
```

### Root package.json
```json
{
  "name": "content-gen-platform",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "dev:web": "turbo run dev --filter=web",
    "dev:mobile": "turbo run dev --filter=mobile",
    "dev:worker": "turbo run dev --filter=worker",
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "turbo run lint",
    "format": "prettier --write \"**/*.{ts,tsx,md}\"",
    "db:migrate": "pnpm --filter=database prisma migrate dev",
    "db:push": "pnpm --filter=database prisma db push",
    "db:seed": "pnpm --filter=database prisma db seed",
    "db:studio": "pnpm --filter=database prisma studio"
  },
  "devDependencies": {
    "@turbo/gen": "^1.11.0",
    "turbo": "^1.11.0",
    "prettier": "^3.1.0",
    "typescript": "^5.3.0"
  },
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=8.0.0"
  },
  "packageManager": "pnpm@8.15.0"
}
```

---

## File Naming Conventions

### General Rules
- **Components**: PascalCase (e.g., `UserProfile.tsx`, `ProjectCard.tsx`)
- **Utilities**: camelCase (e.g., `formatDate.ts`, `apiClient.ts`)
- **Types**: PascalCase (e.g., `User.ts`, `Project.ts`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `API_ENDPOINTS.ts`)
- **Hooks**: camelCase with `use` prefix (e.g., `useAuth.ts`)
- **Stores**: camelCase with `Store` suffix (e.g., `authStore.ts`)

### Next.js Specific
- **Pages**: lowercase with dash (e.g., `user-profile.tsx`)
- **Route groups**: `(groupName)/`
- **Dynamic routes**: `[param]/`
- **API routes**: `route.ts`
- **Layouts**: `layout.tsx`
- **Loading states**: `loading.tsx`
- **Error boundaries**: `error.tsx`

### React Native Specific
- **Screens**: PascalCase (e.g., `HomeScreen.tsx`, `LoginScreen.tsx`)
- **Navigation**: lowercase (e.g., `(tabs)`, `(auth)`)

---

## Import Aliases (tsconfig.json)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/types/*": ["./src/types/*"],
      "@/server/*": ["./src/server/*"],
      "@shared/*": ["../../packages/shared/src/*"],
      "@database/*": ["../../packages/database/src/*"],
      "@ui/*": ["../../packages/ui/src/*"]
    }
  }
}
```

---

## Key Files by Purpose

### Authentication
- `apps/web/src/lib/auth/nextauth.ts` - NextAuth configuration
- `apps/web/src/server/routers/auth.ts` - Auth tRPC router
- `apps/mobile/src/lib/auth/storage.ts` - Mobile token storage

### Database
- `packages/database/prisma/schema.prisma` - Schema definition
- `packages/database/src/client.ts` - Prisma client
- `apps/web/src/lib/db/prisma.ts` - Web app DB connection

### API
- `apps/web/src/server/routers/index.ts` - tRPC root router
- `apps/web/src/app/api/trpc/[trpc]/route.ts` - tRPC endpoint
- `apps/web/src/lib/api/trpc.ts` - tRPC client setup

### Job Queue
- `apps/web/src/lib/queue/bullmq.ts` - Queue client
- `apps/worker/src/queues/*.queue.ts` - Queue definitions
- `apps/worker/src/workers/*.worker.ts` - Worker implementations

### Storage
- `apps/web/src/lib/storage/s3.ts` - S3 client
- `apps/worker/src/lib/storage/s3.ts` - Worker S3 client

### AI Services
- `apps/worker/src/services/ollama.ts` - Ollama client
- `apps/worker/src/services/comfyui.ts` - ComfyUI client
- `apps/worker/src/services/bark.ts` - Bark TTS client

---

## Development Workflow

```bash
# Install dependencies
pnpm install

# Start all dev servers
pnpm dev

# Start specific app
pnpm dev:web
pnpm dev:mobile
pnpm dev:worker

# Database operations
pnpm db:migrate      # Run migrations
pnpm db:push         # Push schema changes
pnpm db:seed         # Seed database
pnpm db:studio       # Open Prisma Studio

# Build for production
pnpm build

# Run tests
pnpm test

# Lint and format
pnpm lint
pnpm format
```
