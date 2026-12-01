# Abishek M

I build voice agents and the products around them: the tools they call, the records they write, and the screens people use. Right now that means Tamil and Tanglish voice agents on LiveKit and Sarvam.

Until November 2026 I was an AI Engineer at cluBITS Solutions in Chennai, where I joined as an intern in January 2025. Most of what I built started as a business need from the founder, sometimes a drawing in his notebook. I turned it into a proof of concept, then into the product in the team's stack, tested it myself and took it through senior review to production.

**Open to AI Engineer, Voice AI and Forward Deployed roles anywhere in India or remote. Available immediately.**

## What I've built

- **Voice agents for a US dental-technology partner.** A front-desk agent tested with real patients at a US dental practice, booking and rescheduling through MCP tools and saving the outcome before the caller hangs up. An insurance-verification agent built into the partner's product that calls insurance representatives for the codes their RPA bot missed. A skill-coach agent behind a paid experience lab the partner sold to dental offices at $50 per call.
- **The MCP server behind them.** 11 SQL-backed tools on Azure, one deployment shared by two ElevenLabs workspaces, with a tool-call debugger, an outbound call queue and provider fallback.
- **Post-call analytics, reused three times.** First for calls a team made by hand, then interview and skill reports for hiring agents, then the skill coach after I moved it from ElevenLabs to Azure Voice Live (Twilio audio conversion, server-side VAD, barge-in under 100 ms).
- **A document translator** across Azure, DeepL, Google and a FastAPI service that keeps PDF, Word, Excel and PowerPoint layouts intact. Cut its quota query from a 15 s timeout to 119 ms. One enterprise client signed.
- **An applicant tracking system** built from the founder's hiring flows, with AI phone screens graded by an LLM judge that quotes the candidate's answers.

## Now

- [**voice-agent-architecture**](https://github.com/TentacioPro/voice-agent-architecture): NammaKural, a Tamil civic grievance voice agent. Tested under dropped links, jitter and burst loss; the caller's link recovers in 320–450 ms. Code, not the LLM, decides when a complaint is final.
- [**nammakural-studio**](https://github.com/TentacioPro/nammakural-studio): the voice-agent studio it grew out of, on LiveKit Agents.

## How I work

I direct Claude Code, Codex, Antigravity and Kiro from one tool-neutral instruction file and skills kept in git, so any agent can pick up the work. I started with [AgenticLoop](https://github.com/TentacioPro/AgenticLoop), a strict test-first loop, and as models got better trimmed it to a few Markdown files per project, each with a version and a SHA-256 content hash so a new session knows it is reading the current state.

**Stack:** Python, FastAPI, Node.js, React, SQL Server, Docker, Azure · ElevenLabs, LiveKit, Azure Voice Live, Sarvam, Twilio, MCP, LangGraph

[Portfolio](https://tentaciopro.github.io/portfoliov2/) · [LinkedIn](https://www.linkedin.com/in/abishek-maharajan/) · abishekmdev@gmail.com
