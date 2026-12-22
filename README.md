# Hi, I'm George Iniotakis

Building **real-time Computer-Use Agent (CUA) runtimes**, **observation-bound execution harnesses**, and **semantic UI + microVM sandboxes**.

---

## Featured Open Source

| Repository | Focus | Core Primitives |
|---|---|---|
| **[`skygate`](https://github.com/ginio15/skygate)** | Observation-bound streaming control plane, hybrid `@ref` + vision grounding fusion, and dual Action/Guidance runtime for real-time Computer-Use Agents | NVIDIA NOCA-style OCC drift guard, Vercel `agent-desktop`/`agent-browser` ETag `@ref` fusion, Skydive-style SVG Guidance Mode overlays, `<5 µs` human preemption, speculative NDJSON tail-cancellation, `stdio` MCP server, 36-scenario benchmark (`~8–11 µs/decision`) |
| **[`cua-architecture-atlas`](https://github.com/ginio15/cua-architecture-atlas)** | Systems Architecture Atlas & Comparative Field Guide to Modern Computer-Use Agents (2026) | Deep-dive specs & Mermaid diagrams across OpenAI Skydive, OpenAI Responses `computer_use`, `Freefall`/`Spacedive`, Vercel `agent-desktop`/`agent-browser`/`@vercel/sandbox`, NVIDIA `NOCA`, `trycua`, `UI-TARS-2`, `Holo1.5`, `OpenCUA`, and OSWorld 2.0 |

---

## Current Engineering Focus

- **Continuous Streaming CUA Control Planes:** Moving beyond slow turn-based screenshot loops toward continuous live video/audio perception, speculative multi-action bursts (*Eidolon*-style), and deterministic fail-fast tail cancellation.
- **Observation-Bound Safety & Optimistic Concurrency Control (OCC):** Decoupling VLM action proposals from OS input authority—validating SHA-256 UI state digests, active window/origin continuity, and pixel displacement budgets before committing clicks or keystrokes.
- **Hybrid Semantic `@ref` + Visual Grounding:** Fusing native OS accessibility trees (macOS AX, Windows UIA, Linux AT-SPI) and Chromium CDP snapshots with vision-language action models (`UI-TARS`, `Holo1.5`, OpenAI `computer_call`) for deterministic targeting with canvas fallbacks.
- **Dual-Mode Action vs. Guidance UX & Human Preemption:** Automatically downgrading destructive or uncertain actions into visual spotlight tutor overlays while guaranteeing sub-10µs preemption on double-`Esc`, physical cursor motion, or voice barge-in.
- **Isolated Agent Sandboxes & Replayable Traces:** Running autonomous browser/desktop loops inside Firecracker microVMs (`@vercel/sandbox`) and isolated containers with SHA-256 hash-chained `TraceLedger` replay in CI.

---

## Agentic & Computer-Use Stack

| Layer | Technologies & Ecosystems |
|---|---|
| **Streaming & Multimodal CUA** | OpenAI Responses `computer_use` & Skydive-style streaming patterns, Gemini Live, ByteDance `UI-TARS-1.5`/`UI-TARS-2`, H Company `Holo1.5`, `OpenCUA`, `Qwen3-VL` |
| **UI Grounding & OS Drivers** | Native Accessibility APIs (macOS AX, Windows UIA, Linux AT-SPI), Chrome DevTools Protocol (CDP), `vercel-labs/agent-desktop`, `vercel-labs/agent-browser`, `trycua/cua`, `OmniParser` |
| **Execution Safety & Control** | [`skygate`](https://github.com/ginio15/skygate), NVIDIA `NOCA` OCC patterns, ETag-scoped `@ref` locking, dual Action/Guidance HUDs, SHA-256 trajectory replay |
| **Sandboxes & Isolation** | `@vercel/sandbox` (Firecracker microVMs), Xvnc / noVNC / Chrome for Testing, Docker, isolated target controllers |
| **Protocols & Tooling** | Model Context Protocol (`MCP` over `stdio`), NDJSON speculative action streams, GitHub Actions CI eval gates |
| **Systems & Runtime** | Python 3.10–3.14, Pydantic v2, TypeScript, Next.js, FastAPI, WebSockets / WebRTC, `uv`, `ruff`, strict `mypy` |
| **Benchmarks & Evals** | OSWorld / OSWorld 2.0, Windows Agent Arena, ScreenSpot-Pro, WebVoyager, `skygate` 36-scenario streaming safety benchmark |
