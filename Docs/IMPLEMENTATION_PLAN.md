# Full-Stack Content Generation System - Implementation Plan

## Overview
Open-source web/mobile content generation platform using Next.js (web) and Expo (mobile) with AI-powered text, image, audio, and video generation capabilities.

---

## Tech Stack Summary

### Frontend
- **Web**: Next.js 14+ (App Router, React Server Components, TypeScript)
- **Mobile**: Expo (React Native, TypeScript, EAS)
- **Shared UI**: TailwindCSS, Radix UI (web), React Native Paper (mobile)
- **State**: Zustand + React Query (TanStack Query)

### Backend
- **API**: Next.js API Routes + tRPC (type-safe API)
- **Workers**: BullMQ + Redis (job queue)
- **Auth**: NextAuth.js (OAuth + credentials)
- **Database**: PostgreSQL + Prisma ORM
- **Storage**: S3-compatible (MinIO for self-host, AWS S3/R2 for cloud)

### AI Stack (Open Source)
- **Text**: Ollama (local) / Hugging Face Inference API (Llama 3, Mistral, etc.)
- **Image**: Stable Diffusion via ComfyUI API or Automatic1111 API
- **Audio**: Bark (text-to-speech), Whisper (speech-to-text)
- **Video**: Stable Video Diffusion, AnimateDiff (via ComfyUI)
- **Embeddings**: sentence-transformers (all-MiniLM-L6-v2)
- **Vector DB**: Qdrant (lightweight, open-source)

### Infrastructure
- **Container**: Docker + Docker Compose
- **Orchestration**: Kubernetes (optional, for scale)
- **CI/CD**: GitHub Actions
- **Monitoring**: Grafana + Prometheus (self-host) or Sentry

---
