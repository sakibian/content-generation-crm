# System Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer                              │
│  ┌──────────────────┐         ┌──────────────────┐          │
│  │  Next.js Web App │         │   Expo Mobile    │          │
│  │  (React/TS)      │         │   (React Native) │          │
│  └──────────────────┘         └──────────────────┘          │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴────────┐
                    │   tRPC API     │
                    └───────┬────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Application Layer                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Next.js API Routes + tRPC Server             │   │
│  │  - Auth (NextAuth.js)                                │   │
│  │  - Content CRUD                                      │   │
│  │  - Generation Job Dispatch                           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐
│  PostgreSQL  │    │    Redis    │    │   S3/MinIO  │
│  (Prisma)    │    │  (Cache +   │    │  (Storage)  │
│              │    │   Queue)    │    │             │
└──────────────┘    └──────┬──────┘    └─────────────┘
                           │
                    ┌──────▼──────┐
                    │   BullMQ    │
                    │  (Workers)  │
                    └──────┬──────┘
                           │
┌─────────────────────────────────────────────────────────────┐
│                    AI Worker Layer                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  Text    │  │  Image   │  │  Audio   │  │  Video   │    │
│  │  Worker  │  │  Worker  │  │  Worker  │  │  Worker  │    │
│  │          │  │          │  │          │  │          │    │
│  │ Ollama/  │  │ ComfyUI/ │  │  Bark/   │  │ ComfyUI/ │    │
│  │   HF     │  │   SD     │  │ Whisper  │  │   SVD    │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Core Modules

### 1. Authentication & User Management
- User registration/login (email + OAuth: Google, GitHub)
- JWT tokens + refresh tokens
- User profiles, quotas, rate limiting

### 2. Project Management
- Projects contain multiple content items
- Folder/tag organization
- Collaboration (shared projects)

### 3. Content Generation Engine
- **Text**: Blog posts, social media, scripts, code
- **Image**: Art, logos, illustrations, product shots
- **Audio**: Voice-overs, podcasts, sound effects
- **Video**: Short clips, animations, b-roll

### 4. Generation Pipeline
- Job submission → Queue → Worker processing → Storage → Notification
- Progress tracking (WebSocket/SSE)
- Result caching and versioning

### 5. Asset Management
- Upload/download assets
- Metadata (tags, description, generation params)
- Search (vector embeddings for semantic search)

### 6. Admin Dashboard
- User management
- System monitoring
- Usage analytics
- Cost tracking
