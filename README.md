# Awesome Browser Use [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](./README_CN.md)

> A curated list of **Browser-Use Agents**, AI web automation frameworks, MCP & CLI browser drivers, ultra-fast headless & stealth browsers, web data/extraction infra, and web agent benchmarks.

*Last updated: December 2026*

---

## Contents

- [Architecture & Tooling Landscape (2026)](#architecture--tooling-landscape-2026)
- [AI Browser Agent Frameworks](#ai-browser-agent-frameworks)
- [Browser MCP Servers & Agent CLIs](#browser-mcp-servers--agent-clis)
- [In-Browser Extensions & Native Browser Agents](#in-browser-extensions--native-browser-agents)
- [Open-Weight Web Agent Models](#open-weight-web-agent-models)
- [Headless, Cloud & Stealth Browser Infrastructure](#headless-cloud--stealth-browser-infrastructure)
- [Web Extraction & Knowledge Infrastructure for Agents](#web-extraction--knowledge-infrastructure-for-agents)
- [Core Browser Automation Engines](#core-browser-automation-engines)
- [Web Agent Benchmarks & Datasets](#web-agent-benchmarks--datasets)
- [Related Awesome Lists](#related-awesome-lists)

---

## Architecture & Tooling Landscape (2026)

| Layer | Representative Projects | Primary Role |
| --- | --- | --- |
| **Agent Loop & Planner** | `browser-use`, `Stagehand`, `Skyvern`, `Midscene`, `MolmoWeb 2` | Translates natural-language goals into DOM / visual actions with self-healing retries |
| **Coding-Agent Bridge (MCP / CLI)** | `chrome-devtools-mcp`, `agent-browser`, `playwright-mcp`, `playwright-cli` | Exposes live browser inspection, console/network logs & deterministic actions to CLI/IDE agents |
| **In-Page & Extension Agents** | `page-agent`, `nanobrowser`, `Gemini in Chrome Skills` | Runs inside the user's authenticated browser session without headless login friction |
| **Runtime & Stealth Infra** | `Lightpanda`, `Steel Browser`, `Browserless`, `Camoucat`, `Patchright` | Low-memory headless execution, sandboxing, session persistence & anti-bot resilience |
| **Web-to-Markdown / Knowledge** | `Firecrawl`, `Crawl4AI`, `Crawlee` | Converts messy dynamic web apps into clean structured markdown/JSON for RAG & agents |

---

## AI Browser Agent Frameworks

- [**browser-use**](https://github.com/browser-use/browser-use) — Flagship open-source browser agent & stealth browser infrastructure for AI agents (`~123k ★`). Companion UI: [**browser-use/web-ui**](https://github.com/browser-use/web-ui) (`~16.7k ★`).
- [**Stagehand (Browserbase)**](https://github.com/browserbase/stagehand) — Production TypeScript/Python SDK combining deterministic Playwright code with natural-language `act()`, `extract()`, and `observe()` primitives (`~26.3k ★`).
- [**Skyvern**](https://github.com/Skyvern-AI/skyvern) — Vision + LLM workflow automation engine resilient to layout changes across complex enterprise web portals (`~23.7k ★`).
- [**Midscene.js**](https://github.com/web-infra-dev/midscene) — Natural-language UI automation & E2E testing framework powered by multimodal models across Web, Android, and iOS (`~16k ★`).
- [**LaVague**](https://github.com/lavague-ai/LaVague) — Open-source Large Action Model (LAM) framework for building modular AI web agents (`~6.4k ★`).
- [**HyperAgent**](https://github.com/hyperbrowserai/HyperAgent) — AI-native browser automation framework backed by Playwright & Hyperbrowser (`~1.6k ★`).

---

## Browser MCP Servers & Agent CLIs

- [**Chrome DevTools MCP**](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Official Chrome DevTools MCP server giving coding agents deep DOM, performance trace, console, and network debugging (`~63.7k ★`).
- [**Vercel Agent Browser**](https://github.com/vercel-labs/agent-browser) — Purpose-built browser automation CLI optimized for AI coding & autonomous agents (`~56.3k ★`).
- [**Microsoft Playwright MCP**](https://github.com/microsoft/playwright-mcp) — Official Playwright MCP server driving browsers via structured accessibility snapshots instead of heavy screenshots (`~41.1k ★`).
- [**Microsoft Playwright CLI**](https://github.com/microsoft/playwright-cli) — Concise CLI for Playwright actions, selector inspection, screenshots, and code generation (`~16k ★`).
- [**BrowserTools MCP**](https://github.com/AgentDeskAI/browser-tools-mcp) — Monitors browser console, network, and DOM logs directly from MCP-compatible IDEs (`~7.3k ★`).
- [**ExecuteAutomation MCP Playwright**](https://github.com/executeautomation/mcp-playwright) — Community Playwright MCP server for browser and API automation across Claude Desktop, Cursor, and Cline (`~5.7k ★`).
- [**Browserbase MCP Server**](https://github.com/browserbase/mcp-server-browserbase) — Connects LLMs directly to cloud Browserbase sessions and Stagehand (`~3.4k ★`).

---

## In-Browser Extensions & Native Browser Agents

- [**Alibaba Page Agent**](https://github.com/alibaba/page-agent) — Lightweight JavaScript in-page GUI agent controlling web interfaces directly via natural language (`~29.8k ★`).
- [**Nanobrowser**](https://github.com/nanobrowser/nanobrowser) — Open-source multi-agent Chrome extension operating inside your real, logged-in browser (`~14.6k ★`).
- [**Skills in Gemini in Chrome**](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — Google's native browser-integrated reusable agent skills framework inside Chrome (Dec 2026). [Announcement](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)

---

## Open-Weight Web Agent Models

- [**MolmoWeb 2 (AllenAI)**](https://github.com/allenai/molmoweb) — Open-weight, open-data multimodal web agent model family trained for end-to-end browser navigation and visual grounding. [Paper](https://allenai.org/papers/molmoweb2) · [Hugging Face Collection](https://huggingface.co/collections/allenai/molmoweb2) · [Demo](https://molmoweb.allen.ai/)

---

## Headless, Cloud & Stealth Browser Infrastructure

- [**Lightpanda**](https://github.com/lightpanda-io/browser) — Ultra-fast headless browser written from scratch in Zig specifically for AI agents and web automation (CDP-compatible, fraction of Chrome's RAM) (`~43.3k ★`).
- [**Camoucat (formerly Camoufox)**](https://github.com/daijro/camoucat) — Open-source anti-detect Firefox build with C++-level fingerprint rotation (`~14.7k ★`).
- [**Browserless**](https://github.com/browserless/browserless) — Self-hosted Docker fleet for headless Chrome/Playwright/Puppeteer sessions with concurrency management (`~14k ★`).
- [**Steel Browser**](https://github.com/steel-dev/steel-browser) — Batteries-included open-source Browser API & sandbox designed specifically for AI agents (`~8.1k ★`).
- [**Patchright**](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) — Undetected drop-in Playwright fork patching common CDP automation leaks (`~5.4k ★`).
- [**Kernel Images**](https://github.com/kernel/kernel-images) — Open-source Browsers-as-a-Service container images for web agents and live automations (`~1.2k ★`).
- [**Cloudflare Playwright**](https://github.com/cloudflare/playwright) — Playwright integration running on Cloudflare Browser Rendering at the edge.

---

## Web Extraction & Knowledge Infrastructure for Agents

- [**Firecrawl**](https://github.com/firecrawl/firecrawl) — High-scale web crawling, scraping, and LLM-ready markdown/structured extraction API for AI agents (`~220k ★`).
- [**Crawl4AI**](https://github.com/unclecode/crawl4ai) — Open-source LLM-friendly async web crawler & structured extractor with browser rendering (`~89k ★`).
- [**Crawlee (Apify)**](https://github.com/apify/crawlee) — Full-featured Node.js/TypeScript web scraping & headless browser orchestration library (`~26.8k ★`).
- [**Jina Reader**](https://github.com/jina-ai/reader) — Converts any URL into clean LLM-friendly markdown with a simple `https://r.jina.ai/` prefix (`~12.3k ★`).

---

## Core Browser Automation Engines

- [**Microsoft Playwright**](https://github.com/microsoft/playwright) — Cross-browser automation standard (Chromium, Firefox, WebKit) with auto-waiting, tracing, and ARIA snapshots (`~102k ★`).
- [**Puppeteer**](https://github.com/puppeteer/puppeteer) — Official Google JavaScript/TypeScript API for automating Chrome & Firefox over DevTools / WebDriver BiDi (`~96k ★`).

---

## Web Agent Benchmarks & Datasets

- [**WebArena**](https://github.com/web-arena-x/webarena) — Self-hosted realistic web environment (e-commerce, forums, GitLab, CMS, maps) for evaluating autonomous web agents (`~1.7k ★`).
- [**Mind2Web**](https://github.com/OSU-NLP-Group/Mind2Web) — NeurIPS benchmark & dataset for generalist web agents across real-world websites (`~1k ★`).

---

## Related Awesome Lists

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) — OpenAI Skydive & open-source real-time voice + video-streaming desktop agents.
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models) — System One / Decision Models, single-pass calibrated APIs, open-weight routers & tabular predictors.
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI) — Ultra-low-latency TTS, voice cloning, real-time voice agents, streaming ASR & omni audio models.
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use) — Desktop & mobile CUAs, GUI grounding models, OS harnesses, sandboxes & OSWorld benchmarks.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, **Sleep2AGI** and contributors have waived all copyright and related rights to this work.
