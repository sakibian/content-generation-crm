# MVP Path - 4 Week Sprint

## MVP Scope
Build a minimal viable product focusing on **text and image generation only** with basic user management.

---

## Week 1: Foundation + Auth

### Day 1-2: Setup
- [ ] Initialize Next.js app with TypeScript
- [ ] Setup PostgreSQL + Prisma
- [ ] Docker Compose (PostgreSQL, Redis, MinIO)
- [ ] Basic folder structure

### Day 3-4: Authentication
- [ ] NextAuth.js with email/password
- [ ] User registration + login pages
- [ ] Protected dashboard route
- [ ] Session management

### Day 5-7: Database + API Foundation
- [ ] Prisma schema: User, Project, Content, Job
- [ ] tRPC setup with basic procedures
- [ ] Simple project CRUD
- [ ] File upload to MinIO

**Milestone**: User can register, login, create projects, upload files

---

## Week 2: Job Queue + Text Generation

### Day 1-2: Job Infrastructure
- [ ] BullMQ setup with Redis
- [ ] Job queue for text generation
- [ ] Worker skeleton
- [ ] Job status API

### Day 3-5: Ollama + Text Worker
- [ ] Ollama in Docker (pull llama3.2:3b for speed)
- [ ] Text generation worker
- [ ] Simple prompt templates (3-5 templates)
- [ ] Store results in database + MinIO

### Day 6-7: Text Generation UI
- [ ] Text generation form (web only)
- [ ] Template selector
- [ ] Submit job + polling for status
- [ ] Display results
- [ ] Save to project

**Milestone**: User can generate text from templates, see results

---

## Week 3: Image Generation

### Day 1-3: Stable Diffusion Setup
- [ ] ComfyUI in Docker with SD 1.5
- [ ] Test basic workflow (text-to-image)
- [ ] Image worker skeleton
- [ ] Job queue for images

### Day 4-5: Image Worker
- [ ] ComfyUI API integration
- [ ] Image generation worker
- [ ] Parameter handling (prompt, size, steps, cfg)
- [ ] Save images to MinIO

### Day 6-7: Image UI
- [ ] Image generation form
- [ ] Parameter controls
- [ ] Image preview
- [ ] Gallery view for project images
- [ ] Download images

**Milestone**: User can generate images, view gallery

---

## Week 4: Polish + Mobile Basic

### Day 1-2: Mobile App Foundation
- [ ] Expo app with Expo Router
- [ ] Authentication screens
- [ ] API integration (tRPC client)

### Day 3-4: Mobile Features
- [ ] Text generation screen (simplified)
- [ ] Image generation screen (simplified)
- [ ] View generated content
- [ ] Basic navigation

### Day 5-7: Testing + Documentation
- [ ] End-to-end testing (Playwright for web)
- [ ] API testing
- [ ] User documentation
- [ ] Deployment guide (Docker Compose)
- [ ] Demo data seeding

**Milestone**: Working MVP with web + mobile apps

---

## MVP Feature Checklist

### ✅ Must Have
- [x] User registration/login
- [x] Text generation (3+ templates)
- [x] Image generation (basic parameters)
- [x] Project management
- [x] Content library (text + images)
- [x] Web app (full features)
- [x] Mobile app (basic viewing + generation)
- [x] Docker Compose deployment

### ❌ Not in MVP (Post-MVP)
- Audio generation
- Video generation
- Real-time collaboration
- Semantic search
- Advanced workflows
- Social features
- Payment/subscription
- Advanced mobile features

---

## Tech Stack for MVP

### Frontend
- Next.js 14 (App Router)
- TailwindCSS + shadcn/ui
- React Query
- Zustand

### Mobile
- Expo SDK 50+
- React Native Paper
- Expo Router

### Backend
- Next.js API Routes
- tRPC
- Prisma + PostgreSQL
- BullMQ + Redis
- MinIO

### AI
- Ollama (Llama 3.2 3B - fast inference)
- ComfyUI + SD 1.5 (smaller model for speed)

### Infrastructure
- Docker + Docker Compose
- GitHub Actions (CI)

---

## Success Metrics for MVP

1. **User can complete full flow**: Register → Create project → Generate text → Generate image → View library
2. **Performance**: Text generation < 30s, Image generation < 2min (on reasonable hardware)
3. **Stability**: No crashes during normal usage
4. **Mobile**: Can authenticate and generate content
5. **Documentation**: Clear setup guide for developers

---

## Post-MVP Roadmap

### Phase 2 (Weeks 5-8)
- Audio generation (Bark)
- Video generation (AnimateDiff)
- Advanced image parameters
- Mobile feature parity
- User settings and preferences

### Phase 3 (Weeks 9-12)
- Semantic search (Qdrant + embeddings)
- Project collaboration
- Workflow automation
- Admin dashboard
- Usage analytics

### Phase 4 (Weeks 13-16)
- API rate limiting and quotas
- Subscription/payment (Stripe)
- Advanced templates
- Plugin system
- Public API

---

## Quick Start Commands (MVP)

```bash
# Clone and setup
git clone <repo>
cd content-gen-platform
pnpm install

# Start infrastructure
docker-compose up -d

# Setup database
cd apps/web
pnpm prisma migrate dev
pnpm prisma db seed

# Start dev servers
pnpm dev:web    # Next.js on :3000
pnpm dev:mobile # Expo on :8081
pnpm dev:worker # BullMQ workers

# Open
# Web: http://localhost:3000
# Mobile: Expo Go app
```

---

## Estimated Costs (Self-Hosted MVP)

### Development
- **Hardware**: GPU for SD (GTX 1060 6GB minimum) or CPU-only (slow)
- **Time**: 1 developer × 4 weeks

### Production (Small Scale)
- **VPS**: $20-50/month (4-8GB RAM, no GPU)
- **GPU Server**: $0.50-1.00/hr on-demand (RunPod, Vast.ai) or $100-200/month dedicated
- **Storage**: $5-10/month (100GB)
- **Total**: ~$50-250/month depending on GPU strategy

### Cloud Alternative (AWS/GCP)
- **Compute**: ECS/Cloud Run for API (~$30/month)
- **GPU**: SageMaker/Vertex AI on-demand (~$1-3/hr when used)
- **Database**: RDS PostgreSQL (~$15-30/month)
- **Storage**: S3 (~$5-10/month)
- **Total**: ~$50 base + GPU usage costs
