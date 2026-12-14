# site2video — case study

**Turns any website URL into a 15-second video ad.** Live since October 2026 at [site2video.com.br](https://site2video.com.br) (Portuguese and English).

> The product source code is private. This repository documents the problem, the architecture and the main technical decisions.

## Problem

Small businesses need short videos for Instagram, TikTok and ads, but don't have time or budget to produce them. Their website already has the content — headline, offer, benefits — it just isn't in video format.

## How it works

```mermaid
flowchart LR
    U[User pastes URL] --> Q[Job queue]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    subgraph Worker [Docker worker on Linux VPS]
      P[Playwright<br/>text + real screenshots] --> S[Script generation<br/>Gemini]
      S --> V[Validator<br/>sanitize]
      V -->|valid| R[Remotion + FFmpeg<br/>headless Chromium]
      S -.->|failure or >30 s| H[Non-AI heuristic]
      H --> R
    end
    W1 --> Worker
    W2 --> Worker
    R --> R2[(Cloudflare R2)]
    R2 --> D[4:5 preview with watermark<br/>paid: 4:5 + 1:1 + 9:16]
```

1. **Capture** — Playwright opens the URL, extracts the text and takes real screenshots (hiding cookie banners, handling mobile layout).
2. **Script** — Gemini writes a 6-scene script **using only excerpts that exist on the page**. It tries a primary model and falls back to a lighter one.
3. **Validation** — a validator rejects any sentence that does not come from the site. If the LLM fails or takes longer than 30 seconds, a non-AI heuristic builds the script and the video is still generated.
4. **Render** — Remotion composes the scenes on headless Chromium (GL in `angle` mode) and FFmpeg encodes the MP4.
5. **Delivery** — files go to Cloudflare R2. The free preview is 4:5 with a watermark; paid orders get 4:5 immediately, then 1:1 and 9:16.

## Key decisions

| Decision | Why |
| --- | --- |
| LLM only *selects* text, never writes it | An ad must not promise what the client's site doesn't say. Hallucination is a business risk, not just a quality issue. |
| Validator + heuristic fallback | The product works even when the LLM is down, slow or wrong. AI improves the output; it is never a single point of failure. |
| Real screenshots instead of generated images | Authentic look of the client's own brand, zero image-generation cost. |
| Self-hosted render workers (Docker on VPS) | Video rendering is CPU-heavy and long-running; a fixed-cost VPS is cheaper and more predictable than per-request serverless at this stage. |
| Cloudflare R2 for delivery | No egress fees for video downloads. |

## Stack

Playwright · Gemini API · Remotion · FFmpeg · Docker · Linux VPS · Cloudflare R2 · Supabase · Google Analytics 4

## Built with

Spec-driven development with AI coding agents (Claude Code) — see [ai-dev-harness](https://github.com/chriaalonso/ai-dev-harness).
