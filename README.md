# Hi, I'm George Iniotakis

Building **real-time Computer-Use Agent (CUA) runtimes**, **observation-bound execution harnesses**, and **semantic UI + microVM sandboxes**.

---

## Featured Open Source

> **[1-Click Live Browser Playgrounds → SkyGate `v0.9.0`](https://ginio15.github.io/skygate/) ([Red-Team Arena](https://ginio15.github.io/skygate/redteam.html) · [PyPI](https://pypi.org/project/skygate/) · [GitHub Marketplace](https://github.com/marketplace/actions/skygate-computer-use-safety-replay-gate)) · [SkySandbox `v0.3.0`](https://ginio15.github.io/skysandbox/) · [2026 CUA Atlas Explorer](https://ginio15.github.io/cua-architecture-atlas/)** — Test observation-bound safety gating, Skydive Guidance HUDs, transactional Firecracker microVM rollback, and the 2026 CUA architecture matrix with zero install (`pip install skygate` / `uvx skygate redteam`, native macOS click-through `skygate hud`, `uvx skygate quickstart`, 12-vector CUA Red-Team Arena).

| Repository | Stack | Core Primitives |
|---|---|---|
| **[`skygate`](https://github.com/ginio15/skygate)** ([`v0.9.0` on PyPI](https://pypi.org/project/skygate/)) | Python 3.10–3.14, Pydantic v2, MCP | 4-OS accessibility & input coverage (Chromium CDP, macOS JXA AX, native Linux AT-SPI2 / Wayland `skygate.linux_atspi`, Windows UIAutomation & Win32 `SendInput` `skygate.windows_uia`), OpenAI Responses API `computer_call` middleware (`SkyGateResponsesMiddleware` with fail-closed execution & `acknowledged_safety_checks`), indirect prompt-injection & Unicode spoofing AX firewall (`PromptShield`), observation-bound OCC (`NVIDIA/NOCA`-style), 128-bit perceptual ROI `dHash`, `agent-desktop` v2.7 recursive tree fusion, Skydive-style SVG Guidance HUDs, `<5 µs` human preemption, speculative NDJSON tail-cancellation, WebRTC SCTP data-channel sideband bridge (`skygate.webrtc_bridge`), 60fps binary ROI sideband (`skygate.roi_sideband`), split conformal risk calibration (`skygate.calibration`), reusable GitHub Action (`uses: ginio15/skygate@v0.9.0` & `skygate audit`), HTML5 trace inspector, `stdio` MCP server, `uvx skygate quickstart`, `72/72` scenario benchmark (`~7.5 µs/decision`) |
| **[`skysandbox`](https://github.com/ginio15/skysandbox)** (`v0.3.0`) | TypeScript, Node 22+, `@vercel/sandbox`, MCP | Zero-dependency microVM orchestrator + `stdio` JSON-RPC 2.0 MCP server for Firecracker `@vercel/sandbox` CUAs: `vercel-labs/agent-desktop` v2.7 recursive `RefMap` ETag validation, automatic pre-destructive microVM snapshot checkpointing & 1-call `rollback()`, SHA-256 checkpoint ledger, `--stdin` secret redaction, OpenAI Responses `computer_call` pixel-to-`@ref` promotion, and [interactive MicroVM playground](https://ginio15.github.io/skysandbox/) |
| **[`cua-architecture-atlas`](https://github.com/ginio15/cua-architecture-atlas)** | Interactive Explorer, Docs & Mermaid | [Live 2026 CUA Architecture Matrix Explorer](https://ginio15.github.io/cua-architecture-atlas/) + 7-part Systems Architecture Atlas dissecting OpenAI Skydive, OpenAI Responses `computer_use`, `Freefall`/`Spacedive`, Vercel `agent-desktop`/`agent-browser`/`@vercel/sandbox`, NVIDIA `NOCA`, `trycua`, `UI-TARS-2`, `Holo1.5`, `OpenCUA`, OSWorld 2.0, perceptual ROI hashing, and microVM rollback |

### Upstream Contributions

- **[MERGED] [`xlang-ai/OSWorld#996`](https://github.com/xlang-ai/OSWorld/pull/996) (carried from [`#991`](https://github.com/xlang-ai/OSWorld/pull/991)):** Co-authored commit [`e7a2d6cf`](https://github.com/xlang-ai/OSWorld/commit/e7a2d6cf03728004f1d883550bdc31d94d7b8a7c) on `xlang-ai/OSWorld:main` adding opt-in Ubuntu guest update-popup dismissal on startup/reset to eliminate modal flakiness during CUA benchmark runs.
- **[OPEN] [`xlang-ai/OSWorld#1003`](https://github.com/xlang-ai/OSWorld/pull/1003):** Hardens `check_libre_locale` against missing/malformed guest `registrymodifications.xcu` submissions (scoring `0.0` while preserving local cache I/O errors, with full regression suite).

---

## Current Engineering Focus

- **Continuous Streaming CUA Control Planes:** Moving beyond slow turn-based screenshot loops toward continuous live video/audio perception, speculative multi-action bursts (*Eidolon* `arXiv:2612.21689`), and deterministic fail-fast tail cancellation.
- **Observation-Bound Safety & Optimistic Concurrency Control (OCC):** Decoupling VLM action proposals from OS input authority—validating SHA-256 UI state digests, active window/origin continuity, pixel displacement budgets, and 128-bit perceptual ROI hashes before committing clicks or keystrokes.
- **Hybrid Semantic `@ref` + Visual Grounding:** Fusing native OS accessibility trees (macOS AX, Windows UIA, Linux AT-SPI) and Chromium CDP snapshots with vision-language action models (`UI-TARS-2`, `Holo1.5`, OpenAI `computer_call`) for deterministic targeting with perceptual canvas fallbacks.
- **Dual-Mode Action vs. Guidance UX & Human Preemption:** Automatically downgrading destructive or uncertain actions into interactive SVG spotlight tutor overlays while guaranteeing sub-10 µs preemption on double-`Esc`, physical cursor motion, or voice barge-in.
- **Transactional Firecracker MicroVM Sandboxes:** Running autonomous browser/desktop loops inside `@vercel/sandbox` microVMs with automatic pre-destructive snapshotting, 1-call rollback, and SHA-256 hash-chained `TraceLedger` replay in CI (`uses: ginio15/skygate@v0.9.0`).

---

## Agentic & Computer-Use Stack

| Layer | Technologies & Ecosystems |
|---|---|
| **Streaming & Multimodal CUA** | OpenAI Responses `computer_use` & Skydive-style streaming patterns, Gemini Live, ByteDance `UI-TARS-1.5`/`UI-TARS-2`, H Company `Holo1.5`, `OpenCUA`, `Qwen3-VL` |
| **UI Grounding & OS Drivers** | Native Accessibility APIs (macOS AX / JXA, Windows UIA, Linux AT-SPI), Chrome DevTools Protocol (CDP), `vercel-labs/agent-desktop` v2.7, `vercel-labs/agent-browser`, `trycua/cua`, `OmniParser` |
| **Execution Safety & Control** | [`skygate`](https://github.com/ginio15/skygate), [`skysandbox`](https://github.com/ginio15/skysandbox), NVIDIA `NOCA` OCC patterns, 128-bit perceptual ROI `dHash`, dual Action/Guidance HUDs, SHA-256 trajectory replay |
| **Sandboxes & Isolation** | `@vercel/sandbox` (Firecracker microVMs w/ snapshot/rollback), Xvnc / noVNC / Chrome for Testing, Docker, isolated target controllers |
| **Protocols & Tooling** | Model Context Protocol (`MCP` over `stdio`), NDJSON speculative action streams, WebRTC SCTP sidebands, GitHub Actions CI eval gates |
| **Systems & Runtime** | Python 3.10–3.14, TypeScript (strict / native Node 22+ ESM), Pydantic v2, Next.js, FastAPI, WebSockets / WebRTC, `uv`, `ruff`, `mypy` |
| **Benchmarks & Evals** | OSWorld / OSWorld 2.0, Windows Agent Arena, ScreenSpot-Pro, WebVoyager, `skygate` 72-scenario safety benchmark (`72/72`), `skysandbox` 24-scenario microVM benchmark |
