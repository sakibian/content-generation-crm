# Content Generation Platform

> Open-source full-stack AI content generation system with Next.js (web) and Expo (mobile)

Generate text, images, audio, and video using open-source AI models. Self-hosted or cloud deployment options.

---

## ✨ Features

### 🎨 Content Generation
- **Text**: Blog posts, social media, scripts, code (Ollama/Llama 3/Mistral)
- **Images**: Art, logos, product shots (Stable Diffusion via ComfyUI)
- **Audio**: Text-to-speech, voice-overs (Bark)
- **Video**: Short clips, animations (AnimateDiff/Stable Video Diffusion)

### 🚀 Platform Features
- Multi-platform (web + mobile)
- Project-based organization
- Real-time generation progress
- Content library with semantic search
- Template system
- Collaborative projects (planned)
- Usage analytics

---

## 🛠️ Tech Stack

### Frontend
- **Web**: Next.js 14 (App Router, React Server Components, TypeScript)
- **Mobile**: Expo (React Native, Expo Router)
- **UI**: TailwindCSS, Radix UI (web), React Native Paper (mobile)
- **State**: Zustand + TanStack Query

### Backend
- **API**: Next.js API Routes + tRPC (type-safe)
- **Database**: PostgreSQL + Prisma ORM
- **Queue**: BullMQ + Redis
- **Auth**: NextAuth.js
- **Storage**: S3-compatible (MinIO/S3/R2)

### AI Stack (Open Source)
- **Text**: Ollama (Llama 3, Mistral)
- **Image**: ComfyUI + Stable Diffusion
- **Audio**: Bark (TTS), Whisper (STT)
- **Video**: AnimateDiff, Stable Video Diffusion
- **Search**: Qdrant + sentence-transformers

---

## 📚 Documentation

Comprehensive guides in the `Docs/` folder:

| Document | Description |
|----------|-------------|
| **[README.md](./Docs/README.md)** | 📖 Documentation index and navigation |
| **[IMPLEMENTATION_PLAN.md](./Docs/IMPLEMENTATION_PLAN.md)** | 🎯 Overview and tech stack |
| **[ARCHITECTURE.md](./Docs/ARCHITECTURE.md)** | 🏗️ System architecture and design |
| **[PHASES.md](./Docs/PHASES.md)** | 📅 12-week implementation plan |
| **[MVP_PATH.md](./Docs/MVP_PATH.md)** | 🚀 4-week MVP path |
| **[EXECUTION_ORDER.md](./Docs/EXECUTION_ORDER.md)** | 📋 Step-by-step implementation guide |
| **[DATABASE_SCHEMA.md](./Docs/DATABASE_SCHEMA.md)** | 🗄️ Complete database schema |
| **[AI_STACK_DETAILS.md](./Docs/AI_STACK_DETAILS.md)** | 🤖 AI models and integration details |
| **[DEPLOYMENT.md](./Docs/DEPLOYMENT.md)** | 🌐 Deployment options and guides |
| **[PROJECT_STRUCTURE.md](./Docs/PROJECT_STRUCTURE.md)** | 📁 File organization and structure |
| **[QUICK_REFERENCE.md](./Docs/QUICK_REFERENCE.md)** | ⚡ Commands and code snippets |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- pnpm 8+
- Docker & Docker Compose
- (Optional) GPU for local AI inference

### Setup (5 minutes)

```bash
# 1. Clone repository
git clone <your-repo-url>
cd content-gen-platform

# 2. Install dependencies
pnpm install

# 3. Setup environment
cp .env.example .env
# Edit .env with your values

# 4. Start infrastructure
docker-compose up -d

# 5. Setup database
cd packages/database
npx prisma migrate dev
npx prisma db seed

# 6. Start development servers
cd ../..
pnpm dev
```

### Access Points
- **Web App**: http://localhost:3000
- **Mobile App**: Expo Go (scan QR code)
- **Prisma Studio**: http://localhost:5555
- **MinIO Console**: http://localhost:9001

---

## 📖 Getting Started

### For Developers
1. **First Time**: Read [Docs/README.md](./Docs/README.md) for overview
2. **Build MVP**: Follow [Docs/MVP_PATH.md](./Docs/MVP_PATH.md) (4 weeks)
3. **Step-by-Step**: Use [Docs/EXECUTION_ORDER.md](./Docs/EXECUTION_ORDER.md)

### For Project Managers
1. **Timeline**: See [Docs/PHASES.md](./Docs/PHASES.md) (12 weeks)
2. **MVP vs Full**: Compare in [Docs/MVP_PATH.md](./Docs/MVP_PATH.md)
3. **Costs**: Check [Docs/DEPLOYMENT.md](./Docs/DEPLOYMENT.md)

### For DevOps
1. **Deployment**: Choose strategy in [Docs/DEPLOYMENT.md](./Docs/DEPLOYMENT.md)
2. **Architecture**: Understand system in [Docs/ARCHITECTURE.md](./Docs/ARCHITECTURE.md)
3. **GPU Requirements**: See [Docs/AI_STACK_DETAILS.md](./Docs/AI_STACK_DETAILS.md)

---

## 🎯 Implementation Paths

### Path A: MVP (4 Weeks) - Recommended
Build a working product with text and image generation:
- **Week 1**: Foundation + Authentication
- **Week 2**: Job Queue + Text Generation
- **Week 3**: Image Generation
- **Week 4**: Polish + Basic Mobile App

**Deliverable**: Working web + mobile app with text/image generation

👉 **Follow**: [Docs/MVP_PATH.md](./Docs/MVP_PATH.md)

---

### Path B: Full Implementation (12 Weeks)
Complete platform with all features:
- **Weeks 1-2**: Foundation + Auth
- **Weeks 3-6**: Text + Image Generation
- **Weeks 7-8**: Audio + Video Generation  
- **Weeks 9-10**: Advanced Features (search, collaboration)
- **Weeks 11-12**: Production Readiness

**Deliverable**: Production-ready platform with all content types

👉 **Follow**: [Docs/PHASES.md](./Docs/PHASES.md)

---

## 🏗️ Project Structure

```
content-gen-platform/
├── apps/
│   ├── web/              # Next.js web application
│   ├── mobile/           # Expo mobile app
│   └── worker/           # BullMQ background workers
├── packages/
│   ├── database/         # Prisma schema & client
│   ├── shared/           # Shared types & utilities
│   ├── ui/               # Shared UI components
│   └── config/           # Shared configs
├── Docs/                 # Complete documentation
├── docker/               # Docker configurations
├── k8s/                  # Kubernetes manifests (optional)
└── scripts/              # Build & deployment scripts
```

See [Docs/PROJECT_STRUCTURE.md](./Docs/PROJECT_STRUCTURE.md) for details.

---

## 💡 Key Features

### For Users
- 🎨 Generate content with AI (text, images, audio, video)
- 📁 Organize in projects
- 📚 Browse content library
- 🔍 Semantic search across content
- 📱 Access from web or mobile
- 🎯 Use templates for common tasks

### For Developers
- 🔒 Type-safe API (tRPC)
- 🎨 Modern stack (Next.js 14, Expo)
- 🏗️ Monorepo architecture (Turborepo)
- 🔄 Real-time updates (WebSocket)
- 🧪 Easy testing
- 📦 Docker deployment

### For DevOps
- 🐳 Docker Compose ready
- ☸️ Kubernetes manifests included
- 📊 Monitoring built-in
- 🔄 CI/CD templates
- 💰 Cost-effective (self-hosted or cloud)

---

## 🚢 Deployment Options

### Option 1: Docker Compose (Easiest)
Self-hosted on a VPS, all-in-one deployment.
- **Cost**: ~$50-150/month
- **Setup**: 15 minutes
- **Best for**: Small teams, MVP, self-hosting

### Option 2: Kubernetes (Production)
Scalable, high-availability deployment.
- **Cost**: ~$100-500/month (cloud)
- **Setup**: 2-4 hours
- **Best for**: Production, scaling, enterprise

### Option 3: Serverless/Cloud
Web on Vercel, workers on cloud functions.
- **Cost**: ~$50 base + usage
- **Setup**: 1 hour
- **Best for**: Pay-per-use, global scale

### Option 4: Hybrid
Web on cloud, GPU workers self-hosted.
- **Cost**: ~$75/month
- **Setup**: 2 hours
- **Best for**: Cost optimization

See [Docs/DEPLOYMENT.md](./Docs/DEPLOYMENT.md) for detailed guides.

---

## 🤖 AI Models

### Text Generation
- **Llama 3.2** (3B) - Fast, efficient
- **Llama 3.1** (8B) - Better quality
- **Mistral** (7B) - Excellent for instructions
- **Phi-3** (mini) - Very fast, small

### Image Generation
- **SD 1.5** - Fast, 4GB VRAM
- **SDXL** - Better quality, 8GB+ VRAM
- **RealVisXL** - Photorealistic
- **DreamShaper** - Artistic

### Audio & Video
- **Bark** - Natural text-to-speech
- **Whisper** - Speech-to-text
- **AnimateDiff** - Animation
- **Stable Video Diffusion** - Image to video

See [Docs/AI_STACK_DETAILS.md](./Docs/AI_STACK_DETAILS.md) for integration details.

---

## 📊 System Requirements

### Development (Minimum)
- 8GB RAM
- 4 CPU cores
- 50GB storage
- (Optional) GTX 1060 6GB or equivalent

### Production (Recommended)
- 16GB+ RAM
- 8+ CPU cores
- 100GB+ storage
- RTX 3060 12GB or cloud GPU

### Cloud Alternative
- No GPU needed
- Use cloud APIs (Replicate, Hugging Face)
- Higher cost per generation

---

## 🔧 Common Commands

```bash
# Development
pnpm dev                  # Start all services
pnpm dev:web             # Start web app only
pnpm dev:mobile          # Start mobile app only
pnpm dev:worker          # Start workers only

# Database
pnpm db:migrate          # Run migrations
pnpm db:studio           # Open Prisma Studio
pnpm db:seed             # Seed database

# Docker
docker-compose up -d     # Start infrastructure
docker-compose logs -f   # View logs
docker-compose down      # Stop all services

# Build & Deploy
pnpm build               # Build all apps
pnpm test                # Run tests
pnpm lint                # Lint code
```

See [Docs/QUICK_REFERENCE.md](./Docs/QUICK_REFERENCE.md) for more.

---

## 🛣️ Roadmap

### MVP (v0.1) - 4 Weeks ✅
- [x] Text generation
- [x] Image generation
- [x] Project management
- [x] Basic mobile app
- [x] Docker deployment

### v0.2 - 8 Weeks
- [ ] Audio generation
- [ ] Video generation
- [ ] Advanced templates
- [ ] Semantic search

### v0.3 - 12 Weeks
- [ ] Collaboration features
- [ ] Workflow automation
- [ ] Admin dashboard
- [ ] Production deployment

### v1.0 - Future
- [ ] API marketplace
- [ ] Payment integration
- [ ] Plugin system
- [ ] Multi-language support

---

## 💰 Cost Estimates

### Self-Hosted
- **VPS** (8GB RAM): $15-30/month
- **GPU Server**: $50-150/month
- **Storage**: $5-10/month
- **Total**: ~$70-190/month

### Cloud (AWS/GCP)
- **Compute**: $30-50/month
- **Database**: $15-30/month
- **GPU** (on-demand): $1-3/hour
- **Storage**: $5-10/month
- **Total**: ~$50 base + GPU usage

### Hybrid (Recommended)
- **Vercel** (web): $20/month
- **Self-hosted GPU**: $50/month
- **Database** (PlanetScale): Free-$10/month
- **Storage** (R2): $5/month
- **Total**: ~$75-85/month

---

## 🤝 Contributing

This is a reference implementation plan. Feel free to:
- Fork and customize
- Add new AI models
- Extend functionality
- Share improvements

---

## 📄 License

MIT License - Use for any purpose

---

## 🙏 Acknowledgments

Built with:
- [Next.js](https://nextjs.org/)
- [Expo](https://expo.dev/)
- [Prisma](https://www.prisma.io/)
- [tRPC](https://trpc.io/)
- [Ollama](https://ollama.ai/)
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- [Bark](https://github.com/suno-ai/bark)

And many other amazing open-source projects.

---

## 📞 Support

- **Documentation**: See `Docs/` folder
- **Issues**: Check the relevant doc section first
- **Questions**: Consult [Docs/QUICK_REFERENCE.md](./Docs/QUICK_REFERENCE.md)

---

## ⭐ Star This Repo

If this implementation plan helps you, give it a star! ⭐

---

**Ready to build?** Start with [Docs/README.md](./Docs/README.md) → [Docs/MVP_PATH.md](./Docs/MVP_PATH.md) → [Docs/EXECUTION_ORDER.md](./Docs/EXECUTION_ORDER.md)

**Happy building! 🚀**
