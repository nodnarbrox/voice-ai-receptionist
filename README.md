# Real-Time Voice AI Receptionist

A browser + phone voice agent that answers in real time: **speech-to-text → streaming LLM → natural voice out**, low-latency, with caller memory and industry personas.

> **The problem it solves:** local businesses miss calls and lose leads. This answers every call, captures the lead, and can quote/book — without the per-minute pricing of a SaaS receptionist.

## Pipeline
```
Caller audio ─▶ Deepgram (live STT) ─▶ streaming LLM (multi-model fallback)
                                              │
                                              ▼
              ElevenLabs TTS  ◀── incremental, per-sentence (low latency)
                    │
                    ▼
              caller audio out
              + hidden intent markers → lead capture
              + tool calls → ROI calc / booking
```

## What it does
- **Incremental TTS** — synthesizes each sentence as the LLM streams it, so the caller hears a response start almost immediately instead of waiting for the full completion.
- **Caller memory** — remembers who called and what about, across calls.
- **Personas** — 6 industry voices/scripts; the same engine serves different verticals.
- **Tool calls** — the agent can run an ROI calculator or capture a booking mid-conversation via inline markers.
- **Two front-ends** — a web voice demo and a real phone line (self-hosted Asterisk / Twilio).

## Stack
Cloudflare Pages · Python WebSocket server · Deepgram (STT) · ElevenLabs (TTS) · OpenRouter (LLM) · AudioWorklet (PCM16 @ 16kHz) · Stripe · Asterisk / Twilio for telephony

## Why it's interesting technically
- **Latency is the whole game** in voice — the incremental per-sentence TTS + streaming LLM is what makes it feel human instead of walkie-talkie.
- **PCM16 @ 16kHz via AudioWorklet** — raw audio pipeline in the browser, not a black-box widget.
- **Fallback chain** across models so a single provider blip doesn't drop the call.

*Companion: a self-hosted Asterisk missed-call → AI text-back system (see the writeup in the article/ folder).*
