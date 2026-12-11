# Abishek M

Applied AI engineer in Chennai. I build real-time voice agents that listen in Tamil, Tanglish and English, and the systems around them: the tools they call, the records they write, and the screens people use.

**Open to AI Engineer, Voice AI and Forward Deployed roles anywhere in India or remote. Available now.**

[abishek.pro](https://abishek.pro/?utm_source=github&utm_medium=readme&utm_campaign=job_search) · [LinkedIn](https://www.linkedin.com/in/abishek-maharajan/) · abishekmdev@gmail.com

## Now

- [**voice-agent-architecture**](https://github.com/TentacioPro/voice-agent-architecture): NammaKural, a Tamil civic grievance voice agent on LiveKit and Sarvam. The model listens and drafts; code decides when a complaint is final, after two confirmations of the same draft. Tested under dropped links, jitter and burst loss: the caller's link recovers in 320–450 ms. Scaler × Wispr Flow finalist.
- [**NammaKural**](https://github.com/TentacioPro/NammaKural): the Tanglish-first civic agent, with a landmark-to-ward resolver and a filing bridge for Tamil Nadu civic portals.
- [**nammakural-studio**](https://github.com/TentacioPro/nammakural-studio): the voice-agent studio it grew out of: agents, evals, a publish gate and post-call reports.
- [**tailorloop**](https://github.com/TentacioPro/tailorloop): a voice notebook for tailors on Sarvam. Spoken measurements become confirmed order cards. The extractor eval passes 23/23 orders and 261/261 fields. A real speech-to-text slip ("naalaikku" heard as "4") became a date check before save.
- [**SafeSupport**](https://github.com/TentacioPro/SafeSupport): a support-triage agent over real customer conversations: intent, retrieval-grounded drafts, and escalation, with an evaluation harness. Rejected 24,253 of 106,860 brand replies as mid-thread fragments, and gated labels behind human sign-off.
- [**Persistent-Agent**](https://github.com/TentacioPro/Persistent-Agent): a local-first personal assistant with goals, reviewed learning, and a spec for verifiable model delegation.

## What I shipped at work (cluBITS Solutions, Jan 2025 to Nov 2026)

I joined as an intern and left as AI Engineer. Most of it started as a business need from the founder. I turned it into a proof of concept, then built it in the team's stack and took it through senior review to production.

- **Voice agents for dental clinics:** a front desk that books, reschedules and cancels appointments and saves the outcome before the call ends, tested with real patients; an insurance-verification caller that replaces manual follow-ups; and a coaching agent that scores practice calls.
- **One MCP tool server behind them:** 11 tools on Azure, with a tool-call debugger, an outbound call queue and provider fallback. Moved the coach to Azure Voice Live so callers can interrupt naturally; playback stops in under 100 ms.
- **Document translation:** PDF, Word, Excel and PowerPoint translated with layouts intact, and cost limits per team. Cut the slowest query from 15 s to 119 ms, and migrated 45 stored procedures with 0 diffs.
- **Hiring:** an applicant tracking system built from the founder's hiring flows, with AI phone screens graded by an LLM judge that quotes the candidate's own words.

## How I work

I direct Claude Code, Codex, Antigravity and Kiro from one tool-neutral instruction file, with skills kept in git, so any agent can pick up the work. I started with [AgenticLoop](https://github.com/TentacioPro/AgenticLoop), a strict test-first loop. As models got better, I trimmed it to a few Markdown files per project, each with a version and a SHA-256 hash, so a new session knows it's reading the current state. Every claim gets the command that proved it.

Private tooling behind it: a learning tracker that adds a study topic only when a real project decision needs it; a local-only Markdown second brain (plain files, frontmatter, grep and git); reel-finder, which finds a half-remembered post from a WhatsApp export (180 commits, where plain keyword search beat the hybrid on hard queries); and a career-ops workbench extending open-source career-ops.

**Stack:** Python, FastAPI, LangGraph, Node.js, React, SQL Server, Docker, Azure · LiveKit, Sarvam, ElevenLabs, Azure Voice Live, Twilio, MCP

## Hackathons

Scaler × Wispr Flow Build for Bharat 2026 (finalist, NammaKural) · Google PromptWars Chennai 2026 · LabLab × Qubic 2025 (subscription protocol on a bare-metal C++ chain, in 48 hours) · LabLab × IBM watsonx Orchestrate 2025 (HR-onboarding agent, 5-person team across three regions) · Google Agentic AI Day 2025

## Elsewhere

**Writing:** [When "sari" is not yes](https://abishek.pro/writing/when-sari-is-not-yes/?utm_source=github&utm_medium=readme&utm_campaign=job_search), on why a Tamil voice agent shouldn't treat a casual "okay" as yes.

**Paper:** [Detection of Sybil Attacks in VANET using a Transformer–CNN hybrid](https://ieeexplore.ieee.org/document/11011841), IEEE ICDSAAI 2025.
