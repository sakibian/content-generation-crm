# AI Stack - Open Source Options

## Text Generation

### Option 1: Ollama (Recommended for MVP)
**Best for**: Local development, self-hosting, ease of use

```yaml
# docker-compose.yml
ollama:
  image: ollama/ollama:latest
  ports:
    - "11434:11434"
  volumes:
    - ollama_data:/root/.ollama
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

**Models**:
- `llama3.2:3b` - Fast, good quality (3GB VRAM)
- `llama3.1:8b` - Better quality (8GB VRAM)
- `mistral:7b` - Excellent for instructions (7GB VRAM)
- `codellama:7b` - Code generation
- `phi3:mini` - Very fast, small (2GB VRAM)

**API Example**:
```typescript
import Ollama from 'ollama';

const ollama = new Ollama({ host: 'http://localhost:11434' });

const response = await ollama.chat({
  model: 'llama3.2',
  messages: [{ role: 'user', content: 'Write a blog post about AI' }],
  stream: true,
});

for await (const part of response) {
  process.stdout.write(part.message.content);
}
```

### Option 2: Hugging Face Inference API
**Best for**: No GPU, cloud deployment, variety of models

```typescript
import { HfInference } from '@huggingface/inference';

const hf = new HfInference(process.env.HF_TOKEN);

const response = await hf.textGeneration({
  model: 'mistralai/Mistral-7B-Instruct-v0.2',
  inputs: 'Write a blog post about AI',
  parameters: {
    max_new_tokens: 500,
    temperature: 0.7,
  },
});
```

**Models**:
- `mistralai/Mistral-7B-Instruct-v0.2`
- `meta-llama/Llama-2-7b-chat-hf`
- `google/flan-t5-xxl`

**Pricing**: Free tier (rate limited), Pro $9/month

### Option 3: llama.cpp Server
**Best for**: CPU-only inference, maximum control

```bash
# Build and run
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make
./server -m models/llama-2-7b.Q4_K_M.gguf --host 0.0.0.0 --port 8080
```

---

## Image Generation

### Option 1: ComfyUI (Recommended)
**Best for**: Flexibility, workflows, advanced features

```yaml
# docker-compose.yml
comfyui:
  image: yanwk/comfyui-boot:latest
  ports:
    - "8188:8188"
  volumes:
    - comfyui_data:/home/runner
  environment:
    - CLI_ARGS=--listen 0.0.0.0
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

**Models to Download**:
- `stable-diffusion-v1-5` (4GB VRAM)
- `SDXL 1.0` (8GB+ VRAM, better quality)
- `RealVisXL` (photorealistic)
- `DreamShaper` (artistic)

**API Integration**:
```typescript
import WebSocket from 'ws';
import fetch from 'node-fetch';

const COMFYUI_URL = 'http://localhost:8188';

async function generateImage(prompt: string) {
  const workflow = {
    "3": {
      "inputs": { "text": prompt },
      "class_type": "CLIPTextEncode"
    },
    "4": {
      "inputs": { "text": "ugly, blurry" },
      "class_type": "CLIPTextEncode"
    },
    "5": {
      "inputs": {
        "seed": Math.floor(Math.random() * 1000000),
        "steps": 20,
        "cfg": 7.5,
        "sampler_name": "euler",
        "scheduler": "normal",
        "denoise": 1,
        "model": ["10", 0],
        "positive": ["3", 0],
        "negative": ["4", 0],
        "latent_image": ["11", 0]
      },
      "class_type": "KSampler"
    },
    // ... more nodes
  };

  const response = await fetch(`${COMFYUI_URL}/prompt`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ prompt: workflow })
  });

  const { prompt_id } = await response.json();
  
  // Poll for completion or use WebSocket
  return prompt_id;
}
```

### Option 2: Automatic1111 WebUI
**Best for**: Simplicity, UI for testing

```bash
# Docker
docker run -d \
  -p 7860:7860 \
  --gpus all \
  -v sd-data:/data \
  -v sd-output:/output \
  -e CLI_ARGS="--api --listen" \
  ghcr.io/abiosoft/automatic1111:latest
```

**API Example**:
```typescript
const response = await fetch('http://localhost:7860/sdapi/v1/txt2img', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    prompt: 'a beautiful landscape',
    negative_prompt: 'ugly, blurry',
    steps: 20,
    width: 512,
    height: 512,
    cfg_scale: 7.5,
    sampler_name: 'Euler a',
  })
});

const { images } = await response.json();
// images[0] is base64 encoded
```

### Option 3: Diffusers Library (Python)
**Best for**: Custom integration, Python stack

```python
from diffusers import StableDiffusionPipeline
import torch

pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

image = pipe(
    "a beautiful landscape",
    negative_prompt="ugly, blurry",
    num_inference_steps=20,
    guidance_scale=7.5
).images[0]

image.save("output.png")
```

---

## Audio Generation

### Text-to-Speech: Bark (Recommended)
**Best for**: Natural voices, multiple languages

```yaml
# docker-compose.yml
bark:
  image: ghcr.io/suno-ai/bark:latest
  ports:
    - "8000:8000"
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

**API Wrapper**:
```python
# bark_server.py
from bark import SAMPLE_RATE, generate_audio, preload_models
from scipy.io.wavfile import write as write_wav
from fastapi import FastAPI
import numpy as np

app = FastAPI()
preload_models()

@app.post("/generate")
async def generate(text: str, voice_preset: str = "v2/en_speaker_6"):
    audio_array = generate_audio(text, history_prompt=voice_preset)
    
    # Convert to bytes
    audio_int16 = (audio_array * 32767).astype(np.int16)
    
    return {
        "sample_rate": SAMPLE_RATE,
        "audio": audio_int16.tobytes().hex()
    }
```

**Client**:
```typescript
const response = await fetch('http://localhost:8000/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    text: "Hello, I am an AI voice assistant.",
    voice_preset: "v2/en_speaker_6"
  })
});

const { audio, sample_rate } = await response.json();
```

### Alternative: Coqui TTS
**Best for**: More voice options, fine-tuning

```bash
docker run -it -p 5002:5002 ghcr.io/coqui-ai/tts
```

### Speech-to-Text: Whisper
**Best for**: Transcription, multilingual

```python
import whisper

model = whisper.load_model("base")
result = model.transcribe("audio.mp3")
print(result["text"])
```

**API Server**:
```python
from fastapi import FastAPI, UploadFile
import whisper

app = FastAPI()
model = whisper.load_model("base")

@app.post("/transcribe")
async def transcribe(file: UploadFile):
    audio_bytes = await file.read()
    
    # Save temporarily
    with open("temp.wav", "wb") as f:
        f.write(audio_bytes)
    
    result = model.transcribe("temp.wav")
    return {"text": result["text"]}
```

---

## Video Generation

### Option 1: AnimateDiff (via ComfyUI)
**Best for**: Animation from images, short clips

**Workflow**: Install AnimateDiff custom nodes in ComfyUI

```json
{
  "nodes": [
    {
      "id": 1,
      "type": "AnimateDiffLoader",
      "inputs": { "model_name": "mm_sd_v15_v2.ckpt" }
    },
    {
      "id": 2,
      "type": "KSampler",
      "inputs": {
        "steps": 20,
        "cfg": 7.5,
        "batch_size": 16
      }
    }
  ]
}
```

### Option 2: Stable Video Diffusion
**Best for**: Image-to-video

```python
from diffusers import StableVideoDiffusionPipeline
import torch

pipe = StableVideoDiffusionPipeline.from_pretrained(
    "stabilityai/stable-video-diffusion-img2vid-xt",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

frames = pipe(
    image=input_image,
    num_frames=25,
    decode_chunk_size=8
).frames[0]
```

### Option 3: Text-to-Video (ModelScope)
**Best for**: Direct text-to-video

```python
from diffusers import DiffusionPipeline
import torch

pipe = DiffusionPipeline.from_pretrained(
    "damo-vilab/text-to-video-ms-1.7b",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

video_frames = pipe(
    "A astronaut riding a horse on mars",
    num_inference_steps=25,
    num_frames=16
).frames
```

---

## Embeddings & Vector Search

### Sentence Transformers (Embeddings)
```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = model.encode([
    "This is a sentence.",
    "This is another sentence."
])
```

**API Server**:
```python
from fastapi import FastAPI
from sentence_transformers import SentenceTransformer

app = FastAPI()
model = SentenceTransformer('all-MiniLM-L6-v2')

@app.post("/embed")
async def embed(texts: list[str]):
    embeddings = model.encode(texts)
    return {"embeddings": embeddings.tolist()}
```

### Qdrant (Vector Database)
```yaml
# docker-compose.yml
qdrant:
  image: qdrant/qdrant:latest
  ports:
    - "6333:6333"
  volumes:
    - qdrant_data:/qdrant/storage
```

**Usage**:
```typescript
import { QdrantClient } from '@qdrant/js-client-rest';

const client = new QdrantClient({ url: 'http://localhost:6333' });

// Create collection
await client.createCollection('content', {
  vectors: { size: 384, distance: 'Cosine' }
});

// Insert
await client.upsert('content', {
  points: [
    {
      id: 1,
      vector: [...], // 384-dim from sentence-transformers
      payload: { text: '...', type: 'blog_post' }
    }
  ]
});

// Search
const results = await client.search('content', {
  vector: [...],
  limit: 10
});
```

---

## GPU Requirements Summary

| Model Type | Minimum VRAM | Recommended VRAM | CPU Fallback |
|------------|--------------|------------------|--------------|
| Text (small) | 2GB | 4GB | ✅ (slow) |
| Text (large) | 6GB | 8GB+ | ✅ (very slow) |
| SD 1.5 | 4GB | 6GB | ❌ |
| SDXL | 8GB | 12GB+ | ❌ |
| Bark (TTS) | 4GB | 6GB | ✅ (slow) |
| Whisper | 2GB | 4GB | ✅ (ok) |
| AnimateDiff | 8GB | 12GB+ | ❌ |
| SVD | 10GB | 16GB+ | ❌ |

**MVP Recommendation**: GTX 1060 6GB or RTX 3060 12GB
**Production**: RTX 4090 24GB or A100 40GB (cloud)
