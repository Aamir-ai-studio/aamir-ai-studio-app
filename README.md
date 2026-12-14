# AAMIR AI STUDIO

Welcome to AAMIR AI STUDIO! A personal AI creative studio designed for Android.

- AI Image Generation (FLUX.1-schnell, free)
- AI Video Generation (Wan 2.2, free)
- Creative Tools
- User-Friendly Interface
- Dark Blue and Gold Theme, Mobile-Friendly Layout

Developer: Aamir Rasheed — Dream • Work • Succeed

## Architecture (free route)
- `frontend/` — studio website. Host free on GitHub Pages.
- `hf-space/` — GPU backend. Host free on Hugging Face Spaces (ZeroGPU).
- GitHub stores code only; models run on Hugging Face GPU, connected by API.
- Never put API keys/tokens in public GitHub code.

## Setup
1. Hugging Face: create account → New Space → SDK: Gradio → Hardware: ZeroGPU.
   Upload the 3 files from `hf-space/` (app.py, requirements.txt, README.md).
2. GitHub: create repo `aamir-ai-studio`, upload this project,
   Settings → Pages → deploy from branch (frontend folder / root).
3. Open the studio, paste your Space URL + HF token, generate.

## Limits
Free ZeroGPU quota is about 5 GPU-minutes/day: a few short clips daily, queues possible.
Later upgrade path: add Seedance 2.5 API (paid) behind a small backend.
