# Awesome Browser Use [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](./README.md) | **简体中文**

> 系统精选 **Browser-Use Agent（AI 浏览器智能体）**、Web 自动化框架、浏览器 MCP 与 Agent CLI 驱动、超轻量无头与反检测浏览器基建、网页知识抽取引擎及权威 Web Agent 评测基准。

*最后更新：2026 年 12 月*

---

## 目录

- [2026 五层技术栈全景](#2026-五层技术栈全景)
- [AI 浏览器 Agent 框架](#ai-浏览器-agent-框架)
- [浏览器 MCP 服务器与 Agent CLI](#浏览器-mcp-服务器与-agent-cli)
- [页内 Agent、浏览器插件与原生集成](#页内-agent浏览器插件与原生集成)
- [开源权重 Web Agent 模型](#开源权重-web-agent-模型)
- [无头、云端与反检测浏览器基建](#无头云端与反检测浏览器基建)
- [面向 Agent 的网页抓取与知识基建](#面向-agent-的网页抓取与知识基建)
- [底层浏览器自动化引擎](#底层浏览器自动化引擎)
- [Web Agent 评测基准与数据集](#web-agent-评测基准与数据集)
- [相关 Awesome 系列仓库](#相关-awesome-系列仓库)

---

## 2026 五层技术栈全景

| 架构层级 | 代表项目 | 核心职责 |
| :--- | :--- | :--- |
| **Agent 规划与执行循环** | `browser-use`、`Stagehand`、`Skyvern`、`Midscene`、`MolmoWeb 2` | 将自然语言目标翻译为 DOM / 视觉交互操作，并具备失败自愈与重试能力 |
| **编程 Agent 桥接（MCP / CLI）** | `chrome-devtools-mcp`、`agent-browser`、`playwright-mcp`、`playwright-cli` | 向 CLI / IDE 编程助手暴露实时页面检查、Console/网络日志与确定性动作原语 |
| **页内 / 插件态原生 Agent** | `page-agent`、`nanobrowser`、`Skills in Gemini in Chrome` | 直接跑在用户已登录的真实浏览器会话内，彻底绕开无头环境反复登录的痛点 |
| **运行时与反检测基建** | `Lightpanda`、`Steel Browser`、`Browserless`、`Camoucat`、`Patchright` | 低内存无头执行、沙盒隔离、会话持久化与抗风控反检测能力 |
| **网页转 Markdown / 知识抽取** | `Firecrawl`、`Crawl4AI`、`Crawlee`、`Jina Reader` | 把复杂动态网页实时清洗为干净的结构化 Markdown / JSON 喂给 RAG 与 Agent |

---

## AI 浏览器 Agent 框架

- [**browser-use**](https://github.com/browser-use/browser-use) — 旗舰级开源 AI 浏览器智能体与反检测浏览器基础设施（`~123k ★`）。配套可视化界面：[**browser-use/web-ui**](https://github.com/browser-use/web-ui)（`~16.7k ★`）。
- [**Stagehand (Browserbase)**](https://github.com/browserbase/stagehand) — 生产级 TypeScript/Python SDK，将确定性 Playwright 代码与自然语言 `act()`、`extract()`、`observe()` 原语无缝融合（`~26.3k ★`）。
- [**Skyvern**](https://github.com/Skyvern-AI/skyvern) — 融合视觉与大模型的浏览器工作流引擎，面对复杂企业后台改版仍具备极强鲁棒性（`~23.7k ★`）。
- [**Midscene.js**](https://github.com/web-infra-dev/midscene) — 基于多模态模型的自然语言 UI 自动化与 E2E 测试框架，横跨 Web、Android 与 iOS（`~16k ★`）。
- [**LaVague**](https://github.com/lavague-ai/LaVague) — 开源 Large Action Model（LAM）模块化 Web Agent 开发框架（`~6.4k ★`）。
- [**HyperAgent**](https://github.com/hyperbrowserai/HyperAgent) — 基于 Playwright 与 Hyperbrowser 的 AI 原生浏览器自动化框架（`~1.6k ★`）。

---

## 浏览器 MCP 服务器与 Agent CLI

- [**Chrome DevTools MCP**](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Chrome 官方 DevTools MCP 服务器，为编程 Agent 提供深度 DOM 检查、性能追踪、控制台与网络抓包能力（`~63.7k ★`）。
- [**Vercel Agent Browser**](https://github.com/vercel-labs/agent-browser) — Vercel Labs 专为 AI 编程与自主 Agent 打造的极简浏览器自动化 CLI（`~56.3k ★`）。
- [**Microsoft Playwright MCP**](https://github.com/microsoft/playwright-mcp) — 微软官方 Playwright MCP 服务器，通过轻量化无障碍快照而非沉重截屏驱动浏览器（`~41.1k ★`）。
- [**Microsoft Playwright CLI**](https://github.com/microsoft/playwright-cli) — 简洁高效的 Playwright 命令行工具，支持常用动作、选择器检查、截屏与脚本录制（`~16k ★`）。
- [**BrowserTools MCP**](https://github.com/AgentDeskAI/browser-tools-mcp) — 让 Cursor 等 MCP 兼容 IDE 实时监听浏览器控制台、网络与 DOM 日志（`~7.3k ★`）。
- [**ExecuteAutomation MCP Playwright**](https://github.com/executeautomation/mcp-playwright) — 社区高星 Playwright MCP 服务器，支持在 Claude Desktop、Cursor、Cline 中驱动浏览器与 API（`~5.7k ★`）。
- [**Browserbase MCP Server**](https://github.com/browserbase/mcp-server-browserbase) — 将大模型直连至 Browserbase 云端浏览器会话与 Stagehand（`~3.4k ★`）。

---

## 页内 Agent、浏览器插件与原生集成

- [**Alibaba Page Agent**](https://github.com/alibaba/page-agent) — 阿里巴巴开源的轻量级纯 JavaScript 页内 GUI Agent，直接在网页中用自然语言操控界面（`~29.8k ★`）。
- [**Nanobrowser**](https://github.com/nanobrowser/nanobrowser) — 开源多 Agent Chrome 插件，直接复用你已登录的真实浏览器完成日常自动化任务（`~14.6k ★`）。
- [**Skills in Gemini in Chrome**](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — 谷歌在 Chrome 原生集成的可复用浏览器 Agent Skills 体系（2026-12）。[官方公告](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)

---

## 开源权重 Web Agent 模型

- [**MolmoWeb 2 (AllenAI)**](https://github.com/allenai/molmoweb) — AllenAI 推出的开源权重、开源数据多模态 Web Agent 模型家族，专为端到端网页导航与视觉定位训练。[论文](https://allenai.org/papers/molmoweb2) · [Hugging Face 合集](https://huggingface.co/collections/allenai/molmoweb2) · [在线演示](https://molmoweb.allen.ai/)

---

## 无头、云端与反检测浏览器基建

- [**Lightpanda**](https://github.com/lightpanda-io/browser) — 用 Zig 从零重写、专为 AI Agent 与自动化设计的超快无头浏览器（兼容 CDP，内存仅占 Chrome 极小比例，`~43.3k ★`）。
- [**Camoucat（原 Camoufox）**](https://github.com/daijro/camoucat) — 基于 Firefox 内核、在 C++ 层做指纹伪装的开源反检测浏览器（`~14.7k ★`）。
- [**Browserless**](https://github.com/browserless/browserless) — 可自托管的 Docker 无头浏览器集群，支持 Puppeteer、Playwright 与 AI Agent 高并发调度（`~14k ★`）。
- [**Steel Browser**](https://github.com/steel-dev/steel-browser) — 开箱即用的开源 AI Agent 浏览器 API 与沙盒容器（`~8.1k ★`）。
- [**Patchright**](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) — 修复常见 CDP 自动化特征泄漏的反检测版 Playwright 分支（`~5.4k ★`）。
- [**Kernel Images**](https://github.com/kernel/kernel-images) — 面向 Web Agent 与实时自动化的开源浏览器即服务（BaaS）容器镜像（`~1.2k ★`）。
- [**Cloudflare Playwright**](https://github.com/cloudflare/playwright) — 运行在 Cloudflare Browser Rendering 边缘网络上的 Playwright 适配分支。

---

## 面向 Agent 的网页抓取与知识基建

- [**Firecrawl**](https://github.com/firecrawl/firecrawl) — 头部开源网页抓取与知识基建，将任意网站转化为大模型友好的 Markdown 与结构化数据（`~220k ★`）。
- [**Crawl4AI**](https://github.com/unclecode/crawl4ai) — 面向大模型的开源异步浏览器渲染爬虫与结构化抽取引擎（`~89k ★`）。
- [**Crawlee (Apify)**](https://github.com/apify/crawlee) — 功能完备的 Node.js / TypeScript 网页抓取与无头浏览器编排库（`~26.8k ★`）。
- [**Jina Reader**](https://github.com/jina-ai/reader) — 只需在网址前加上 `https://r.jina.ai/` 即可将任意网页转换为干净 LLM 文本的开源利器（`~12.3k ★`）。

---

## 底层浏览器自动化引擎

- [**Microsoft Playwright**](https://github.com/microsoft/playwright) — 跨浏览器自动化事实标准（Chromium / Firefox / WebKit），内置自动等待、Trace 与 ARIA 快照（`~102k ★`）。
- [**Puppeteer**](https://github.com/puppeteer/puppeteer) — Google 官方 Chrome / Firefox JavaScript & TypeScript 自动化引擎，支持 DevTools 与 WebDriver BiDi（`~96k ★`）。

---

## Web Agent 评测基准与数据集

- [**WebArena**](https://github.com/web-arena-x/webarena) — 包含自托管电商、论坛、GitLab、CMS、地图的真实 Web 沙盒基准，用于端到端评测自主网页智能体（`~1.7k ★`）。
- [**Mind2Web**](https://github.com/OSU-NLP-Group/Mind2Web) — NeurIPS 经典真实网站通用 Web Agent 基准与大规模交互数据集（`~1k ★`）。

---

## 相关 Awesome 系列仓库

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive/blob/main/README_CN.md) — OpenAI Skydive 与实时语音+视频流桌面操控开源平替全景。
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models/blob/main/README_CN.md) — Decision 决策大模型（System 1 快脑层）、开源路由引擎与结构化表格预测模型。
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI/blob/main/README_CN.md) — 超低延迟端侧 TTS、声音克隆、实时语音 Agent、流式 ASR 与全模态音频模型。
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use/blob/main/README_CN.md) — 桌面与移动端 Computer-Use Agent、GUI 定位模型、OS 沙盒与 OSWorld 榜单。

---

## 许可协议

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的最大范围内，**Sleep2AGI** 放弃对本整理清单的一切著作权及相关权利（CC0-1.0 公共领域贡献）。
