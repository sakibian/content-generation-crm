# Deployment Guide

## Deployment Options

### Option 1: Docker Compose (Self-Hosted) - Recommended for MVP

**Best for**: Small teams, self-hosting, development

**Requirements**:
- VPS with 8GB+ RAM
- GPU (optional, can use CPU or cloud GPU APIs)
- Docker + Docker Compose
- Domain name (optional, for production)

#### Complete Docker Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: contentgen
      POSTGRES_USER: contentgen
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U contentgen"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis (Cache + Queue)
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # MinIO (S3-compatible storage)
  minio:
    image: minio/minio:latest
    restart: unless-stopped
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    volumes:
      - minio_data:/data
    ports:
      - "9000:9000"
      - "9001:9001"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

  # Qdrant (Vector DB)
  qdrant:
    image: qdrant/qdrant:latest
    restart: unless-stopped
    volumes:
      - qdrant_data:/qdrant/storage
    ports:
      - "6333:6333"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Ollama (Text Generation)
  ollama:
    image: ollama/ollama:latest
    restart: unless-stopped
    volumes:
      - ollama_data:/root/.ollama
    ports:
      - "11434:11434"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  # ComfyUI (Image/Video Generation)
  comfyui:
    image: yanwk/comfyui-boot:latest
    restart: unless-stopped
    environment:
      CLI_ARGS: "--listen 0.0.0.0"
    volumes:
      - comfyui_data:/home/runner
    ports:
      - "8188:8188"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  # Next.js Web App
  web:
    build:
      context: ./apps/web
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://contentgen:${DB_PASSWORD}@postgres:5432/contentgen
      REDIS_URL: redis://redis:6379
      NEXTAUTH_URL: ${NEXTAUTH_URL}
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: ${MINIO_ROOT_USER}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
      OLLAMA_URL: http://ollama:11434
      COMFYUI_URL: http://comfyui:8188
    ports:
      - "3000:3000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      minio:
        condition: service_healthy

  # BullMQ Workers
  worker:
    build:
      context: ./apps/worker
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://contentgen:${DB_PASSWORD}@postgres:5432/contentgen
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: ${MINIO_ROOT_USER}
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
      OLLAMA_URL: http://ollama:11434
      COMFYUI_URL: http://comfyui:8188
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    deploy:
      replicas: 2

  # Nginx (Reverse Proxy)
  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - web

volumes:
  postgres_data:
  redis_data:
  minio_data:
  qdrant_data:
  ollama_data:
  comfyui_data:
```

#### Environment Variables (.env)

```bash
# Database
DB_PASSWORD=your_secure_password_here

# Auth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret_32_chars_minimum

# MinIO
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin123

# OAuth (Optional)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# API Keys (if using cloud services)
HF_TOKEN=
OPENAI_API_KEY=
```

#### Deployment Steps

```bash
# 1. Clone repository
git clone <your-repo>
cd content-gen-platform

# 2. Setup environment
cp .env.example .env
# Edit .env with your values

# 3. Build and start services
docker-compose up -d

# 4. Wait for services to be healthy
docker-compose ps

# 5. Run database migrations
docker-compose exec web npx prisma migrate deploy

# 6. Seed database
docker-compose exec web npx prisma db seed

# 7. Pull AI models
docker-compose exec ollama ollama pull llama3.2

# 8. Access application
# Web: http://localhost:3000
# MinIO Console: http://localhost:9001
```

---

### Option 2: Kubernetes (Production Scale)

**Best for**: Large scale, high availability, auto-scaling

#### Kubernetes Manifests

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: contentgen

---
# k8s/postgres.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: contentgen
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: contentgen
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        env:
        - name: POSTGRES_DB
          value: contentgen
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 20Gi
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: contentgen
spec:
  ports:
  - port: 5432
  selector:
    app: postgres

---
# k8s/web-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: contentgen
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: your-registry/contentgen-web:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: database-url
        - name: REDIS_URL
          value: redis://redis:6379
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: contentgen
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 3000
  selector:
    app: web
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: contentgen
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

#### Deploy to Kubernetes

```bash
# Create namespace
kubectl apply -f k8s/namespace.yaml

# Create secrets
kubectl create secret generic db-secret \
  --from-literal=username=contentgen \
  --from-literal=password=your-password \
  -n contentgen

kubectl create secret generic app-secret \
  --from-literal=database-url=postgresql://... \
  --from-literal=nextauth-secret=... \
  -n contentgen

# Deploy all resources
kubectl apply -f k8s/

# Check status
kubectl get pods -n contentgen
kubectl get svc -n contentgen

# Run migrations
kubectl exec -it deployment/web -n contentgen -- npx prisma migrate deploy
```

---

### Option 3: Serverless / Cloud Native

**Best for**: Pay-per-use, low maintenance, global scale

#### Vercel (Web App)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd apps/web
vercel

# Production deployment
vercel --prod
```

**vercel.json**:
```json
{
  "buildCommand": "pnpm build",
  "outputDirectory": ".next",
  "framework": "nextjs",
  "env": {
    "DATABASE_URL": "@database-url",
    "REDIS_URL": "@redis-url",
    "NEXTAUTH_SECRET": "@nextauth-secret"
  }
}
```

#### AWS Architecture

```
┌─────────────────────────────────────────────┐
│              CloudFront (CDN)               │
└─────────────────┬───────────────────────────┘
                  │
         ┌────────┴────────┐
         │                 │
    ┌────▼─────┐      ┌───▼────┐
    │ S3 Static│      │  ALB   │
    │  Assets  │      └───┬────┘
    └──────────┘          │
                     ┌────▼────┐
                     │   ECS   │
                     │ Fargate │
                     │ (Web)   │
                     └────┬────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   ┌────▼────┐      ┌────▼────┐      ┌────▼────┐
   │   RDS   │      │ElastiCache│    │   S3    │
   │PostgreSQL│     │  (Redis)  │    │(Content)│
   └─────────┘      └───────────┘    └─────────┘
                          │
                    ┌─────▼─────┐
                    │    SQS    │
                    │  (Queue)  │
                    └─────┬─────┘
                          │
                    ┌─────▼─────┐
                    │  Lambda   │
                    │ (Workers) │
                    └───────────┘
```

**CDK/Terraform Example** (simplified):
```typescript
// AWS CDK
import * as cdk from 'aws-cdk-lib';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as rds from 'aws-cdk-lib/aws-rds';

const vpc = new ec2.Vpc(this, 'VPC');

const cluster = new ecs.Cluster(this, 'Cluster', { vpc });

const db = new rds.DatabaseInstance(this, 'Database', {
  engine: rds.DatabaseInstanceEngine.postgres({ version: rds.PostgresEngineVersion.VER_16 }),
  vpc,
  instanceType: ec2.InstanceType.of(ec2.InstanceClass.T4G, ec2.InstanceSize.MICRO),
});

const taskDefinition = new ecs.FargateTaskDefinition(this, 'TaskDef');

taskDefinition.addContainer('web', {
  image: ecs.ContainerImage.fromRegistry('your-registry/web:latest'),
  memoryLimitMiB: 512,
  environment: {
    DATABASE_URL: db.endpoint.socketAddress,
  },
});
```

---

### Option 4: Hybrid (Cloud + Self-Hosted GPU)

**Best for**: Cost optimization, GPU control

**Architecture**:
- **Web/API**: Vercel or AWS Fargate
- **Database**: AWS RDS or PlanetScale
- **Storage**: AWS S3 or Cloudflare R2
- **GPU Workers**: Self-hosted server or RunPod/Vast.ai

**Cloudflare Worker (API Proxy)**:
```typescript
// Forward GPU jobs to self-hosted server
export default {
  async fetch(request: Request, env: Env) {
    const url = new URL(request.url);
    
    if (url.pathname === '/api/generate-image') {
      // Forward to self-hosted GPU server
      return fetch('https://your-gpu-server.com/generate', {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${env.GPU_API_KEY}`,
        },
        body: await request.text(),
      });
    }
    
    return new Response('Not Found', { status: 404 });
  },
};
```

---

## CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: pnpm install
        
      - name: Run tests
        run: pnpm test
        
      - name: Build
        run: pnpm build
        
      - name: Build Docker images
        run: |
          docker build -t ${{ secrets.REGISTRY }}/web:${{ github.sha }} apps/web
          docker build -t ${{ secrets.REGISTRY }}/worker:${{ github.sha }} apps/worker
          
      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login -u ${{ secrets.REGISTRY_USERNAME }} --password-stdin
          docker push ${{ secrets.REGISTRY }}/web:${{ github.sha }}
          docker push ${{ secrets.REGISTRY }}/worker:${{ github.sha }}
          
      - name: Deploy to production
        run: |
          kubectl set image deployment/web web=${{ secrets.REGISTRY }}/web:${{ github.sha }} -n contentgen
          kubectl set image deployment/worker worker=${{ secrets.REGISTRY }}/worker:${{ github.sha }} -n contentgen
```

---

## Monitoring Setup

### Grafana + Prometheus

```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
```

### Application Metrics (in Next.js)

```typescript
// lib/metrics.ts
import client from 'prom-client';

const register = new client.Registry();

export const httpRequestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  registers: [register],
});

export const jobProcessingDuration = new client.Histogram({
  name: 'job_processing_duration_seconds',
  help: 'Duration of job processing',
  labelNames: ['job_type', 'status'],
  registers: [register],
});

export { register };
```

```typescript
// app/api/metrics/route.ts
import { register } from '@/lib/metrics';

export async function GET() {
  return new Response(await register.metrics(), {
    headers: { 'Content-Type': register.contentType },
  });
}
```

---

## Cost Estimates

### Self-Hosted (VPS)
- **Hetzner CPX31** (8GB RAM, 4 vCPU): €15/month
- **GPU Server** (RTX 3060): €50-100/month (Vast.ai, RunPod)
- **Total**: ~€65-115/month (~$70-125/month)

### Cloud (AWS)
- **Fargate** (2 vCPU, 4GB): $30/month
- **RDS** (db.t4g.micro): $15/month
- **S3**: $5/month (100GB)
- **SageMaker** (GPU on-demand): $1.50/hour when used
- **Total**: ~$50 base + usage costs

### Hybrid
- **Vercel Pro**: $20/month
- **PlanetScale** (Hobby): Free
- **Cloudflare R2**: $5/month
- **Self-hosted GPU**: $50/month
- **Total**: ~$75/month
