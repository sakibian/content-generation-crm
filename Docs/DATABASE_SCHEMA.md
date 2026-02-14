# Database Schema (Prisma)

## Core Schema

```prisma
// schema.prisma

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

// ============================================
// User Management
// ============================================

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  emailVerified DateTime?
  image         String?
  password      String?   // Hashed, optional (OAuth users)
  
  // Usage tracking
  quota         Int       @default(100) // Credits per month
  usedQuota     Int       @default(0)
  
  // Timestamps
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  // Relations
  accounts      Account[]
  sessions      Session[]
  projects      Project[]
  jobs          Job[]
  
  @@index([email])
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime
  
  @@unique([identifier, token])
}

// ============================================
// Content Management
// ============================================

model Project {
  id          String   @id @default(cuid())
  name        String
  description String?
  userId      String
  
  // Settings
  isPublic    Boolean  @default(false)
  tags        String[] // Array of tags
  
  // Timestamps
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relations
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  contents    Content[]
  
  @@index([userId])
  @@index([createdAt])
}

model Content {
  id          String      @id @default(cuid())
  projectId   String
  userId      String
  
  // Content details
  type        ContentType // TEXT, IMAGE, AUDIO, VIDEO
  title       String
  description String?
  
  // Storage
  url         String?     // S3/MinIO URL
  thumbnail   String?     // Thumbnail URL (for image/video)
  size        Int?        // File size in bytes
  duration    Int?        // Duration in seconds (audio/video)
  
  // Generation metadata (JSON)
  metadata    Json?       // Prompt, parameters, model used, etc.
  
  // Embeddings for search
  embedding   Float[]?    @db.Real
  
  // Status
  isFavorite  Boolean     @default(false)
  tags        String[]
  
  // Timestamps
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt
  
  // Relations
  project     Project     @relation(fields: [projectId], references: [id], onDelete: Cascade)
  job         Job?        @relation(fields: [jobId], references: [id])
  jobId       String?
  
  @@index([projectId])
  @@index([userId])
  @@index([type])
  @@index([createdAt])
}

enum ContentType {
  TEXT
  IMAGE
  AUDIO
  VIDEO
}

// ============================================
// Job Queue
// ============================================

model Job {
  id          String     @id @default(cuid())
  userId      String
  projectId   String?
  
  // Job details
  type        JobType    // TEXT_GENERATION, IMAGE_GENERATION, etc.
  status      JobStatus  @default(QUEUED)
  priority    Int        @default(0)
  
  // Input/Output
  input       Json       // Generation parameters (prompt, settings, etc.)
  output      Json?      // Result data
  
  // Progress
  progress    Int        @default(0) // 0-100
  error       String?    // Error message if failed
  
  // Performance
  startedAt   DateTime?
  completedAt DateTime?
  retries     Int        @default(0)
  
  // Cost tracking
  cost        Float      @default(0) // Credits consumed
  
  // Timestamps
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt
  
  // Relations
  user        User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  contents    Content[]
  
  @@index([userId])
  @@index([status])
  @@index([type])
  @@index([createdAt])
}

enum JobType {
  TEXT_GENERATION
  IMAGE_GENERATION
  AUDIO_GENERATION
  VIDEO_GENERATION
  IMAGE_UPSCALE
  AUDIO_TRANSCRIPTION
}

enum JobStatus {
  QUEUED
  PROCESSING
  COMPLETED
  FAILED
  CANCELLED
}

// ============================================
// Templates
// ============================================

model Template {
  id          String       @id @default(cuid())
  name        String
  description String?
  type        ContentType
  
  // Template content
  prompt      String       @db.Text // Template with variables {{variable}}
  parameters  Json         // Default parameters
  
  // Metadata
  category    String?      // Blog, Social, Marketing, etc.
  tags        String[]
  isPublic    Boolean      @default(true)
  
  // Usage stats
  usageCount  Int          @default(0)
  
  // Timestamps
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt
  
  @@index([type])
  @@index([category])
}

// ============================================
// Analytics
// ============================================

model Usage {
  id          String      @id @default(cuid())
  userId      String
  
  // Usage details
  type        ContentType
  credits     Int         // Credits used
  duration    Int?        // Processing time in seconds
  
  // Timestamps
  createdAt   DateTime    @default(now())
  
  @@index([userId])
  @@index([createdAt])
}

// ============================================
// System
// ============================================

model SystemConfig {
  id          String   @id @default(cuid())
  key         String   @unique
  value       Json
  
  updatedAt   DateTime @updatedAt
}
```

---

## Example Queries

### Create User and Project
```typescript
const user = await prisma.user.create({
  data: {
    email: 'user@example.com',
    name: 'John Doe',
    projects: {
      create: {
        name: 'My First Project',
        description: 'AI generated content',
      }
    }
  },
  include: { projects: true }
});
```

### Submit Job
```typescript
const job = await prisma.job.create({
  data: {
    userId: user.id,
    projectId: project.id,
    type: 'TEXT_GENERATION',
    input: {
      prompt: 'Write a blog post about AI',
      model: 'llama3.2',
      maxTokens: 500,
    }
  }
});
```

### Update Job Status
```typescript
await prisma.job.update({
  where: { id: jobId },
  data: {
    status: 'PROCESSING',
    startedAt: new Date(),
    progress: 50,
  }
});
```

### Save Generated Content
```typescript
const content = await prisma.content.create({
  data: {
    projectId: project.id,
    userId: user.id,
    jobId: job.id,
    type: 'TEXT',
    title: 'AI Generated Blog Post',
    url: 's3://bucket/content/abc123.txt',
    metadata: {
      prompt: 'Write a blog post about AI',
      model: 'llama3.2',
      tokens: 450,
    },
    embedding: embeddings, // For semantic search
  }
});
```

### Get User's Recent Content
```typescript
const recentContent = await prisma.content.findMany({
  where: { userId: user.id },
  orderBy: { createdAt: 'desc' },
  take: 20,
  include: {
    project: true,
    job: { select: { status: true, progress: true } }
  }
});
```

### Analytics Query
```typescript
const stats = await prisma.usage.groupBy({
  by: ['type'],
  where: {
    userId: user.id,
    createdAt: {
      gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) // Last 30 days
    }
  },
  _sum: { credits: true },
  _count: { id: true }
});
```

---

## Migration Commands

```bash
# Create migration
npx prisma migrate dev --name init

# Apply migrations
npx prisma migrate deploy

# Generate Prisma Client
npx prisma generate

# Seed database
npx prisma db seed

# Studio (GUI)
npx prisma studio
```

---

## Seed Data Example

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
import bcrypt from 'bcryptjs';

const prisma = new PrismaClient();

async function main() {
  // Create demo user
  const hashedPassword = await bcrypt.hash('demo123', 10);
  
  const user = await prisma.user.upsert({
    where: { email: 'demo@example.com' },
    update: {},
    create: {
      email: 'demo@example.com',
      name: 'Demo User',
      password: hashedPassword,
      quota: 1000,
    },
  });

  // Create templates
  const templates = [
    {
      name: 'Blog Post',
      description: 'Write a comprehensive blog post',
      type: 'TEXT',
      category: 'Blog',
      prompt: 'Write a {{word_count}} word blog post about {{topic}}. Include an introduction, main points, and conclusion.',
      parameters: {
        model: 'llama3.2',
        temperature: 0.7,
        maxTokens: 1000,
      },
      tags: ['blog', 'article', 'writing'],
    },
    {
      name: 'Social Media Post',
      description: 'Engaging social media content',
      type: 'TEXT',
      category: 'Social',
      prompt: 'Write a {{platform}} post about {{topic}}. Make it engaging and include relevant hashtags.',
      parameters: {
        model: 'llama3.2',
        temperature: 0.8,
        maxTokens: 200,
      },
      tags: ['social', 'twitter', 'linkedin'],
    },
    {
      name: 'Product Image',
      description: 'Professional product photography',
      type: 'IMAGE',
      category: 'Product',
      prompt: 'professional product photography of {{product}}, white background, studio lighting, high quality, 4k',
      parameters: {
        model: 'sd-v1-5',
        width: 512,
        height: 512,
        steps: 25,
        cfg: 7.5,
      },
      tags: ['product', 'ecommerce', 'photography'],
    },
  ];

  for (const template of templates) {
    await prisma.template.upsert({
      where: { id: template.name.toLowerCase().replace(/\s+/g, '-') },
      update: {},
      create: {
        ...template,
        id: template.name.toLowerCase().replace(/\s+/g, '-'),
      },
    });
  }

  console.log('Seed data created successfully');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

---

## Indexing Strategy

### Composite Indexes
```prisma
model Content {
  // ... fields
  
  @@index([userId, createdAt])      // User's content timeline
  @@index([projectId, type])         // Project's content by type
  @@index([type, isFavorite])        // Featured content
}

model Job {
  // ... fields
  
  @@index([userId, status])          // User's active jobs
  @@index([status, priority])        // Job queue ordering
}
```

### Full-Text Search (PostgreSQL)
```sql
-- Add full-text search index
CREATE INDEX content_search_idx ON "Content" 
USING GIN (to_tsvector('english', title || ' ' || COALESCE(description, '')));
```

```typescript
// Query with full-text search
const results = await prisma.$queryRaw`
  SELECT * FROM "Content"
  WHERE to_tsvector('english', title || ' ' || COALESCE(description, ''))
  @@ plainto_tsquery('english', ${searchQuery})
  ORDER BY ts_rank(
    to_tsvector('english', title || ' ' || COALESCE(description, '')),
    plainto_tsquery('english', ${searchQuery})
  ) DESC
  LIMIT 20
`;
```
