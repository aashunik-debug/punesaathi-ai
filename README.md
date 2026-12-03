# punesaathi-ai
# PuneSaathi AI — Multilingual, Multimodal Public Transit Co-Pilot for Pune

**Event:** Build with Gemini: Pune Metro Edition (Pre DevFest Pune 2026)  
**Track:** Track 01 — Urban Mobility  
**Status:** Stage 1 Idea & Architecture Plan (Prototype & Google Cloud Run deployment to be built live on 5 December 2026)

## Problem
Newcomers, students, and daily commuters in Pune & PCMC struggle to combine disconnected transit systems—Pune Metro (Purple, Aqua, Pink Lines), Marathi-labeled PMPML feeder buses, Suburban Local trains, and last-mile autos—with no way to compare trade-offs, check missed-connection fallbacks, or get multilingual exit-gate guidance.

## Planned Solution (Built with Gemini)
- **4-Mode Multi-Modal Comparison:** Cheapest, Fastest, Least Walking, and Luggage-Friendly routes with leg-by-leg fare (₹), duration, crowd alerts, and fair metered auto ranges.
- **Immediate + Next Fallback Scheduler:** Shows both the immediate departure and the next option if missed, recalculating downstream arrival impact.
- **Multilingual AI Commute Copilot (Marathi, Hindi, English, Hinglish):** Context-aware Q&A grounded in the user's active route and Civil Court / station exit gates.
- **Multimodal Vision Bus-Board Scanner:** Snap a Marathi PMPML bus board or station sign for an instant BOARD / SKIP verdict and drop stop.
- **Interactive Route Map + Low-Signal Offline Summary Card:** Color-coded transit map plus a downloadable text card for underground metro stretches.

## System Architecture

```mermaid
flowchart LR
    A[User UI: EN / HI / MR<br/>Origin, Dest, Photo, Chat] --> B[Python Transit Engine<br/>Curated Pune JSON + Fallback Math]
    B --> C[Gemini 2.5 Flash API<br/>4-Mode Ranker • Copilot • Vision]
    C --> D[Google Cloud Run Web App<br/>4 Cards • Map • Chat • Offline Card]
