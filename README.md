# My Agent Skills

[![skills.sh compatible](https://img.shields.io/badge/skills.sh-compatible-00D084?style=flat-square&logo=terminal)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Active Skills](https://img.shields.io/badge/skills-145%20verified-orange.svg?style=flat-square)](skills_index.json)

> Curated index of 145 high-craft developer, design, AI agent, video, marketing, and security skills for autonomous coding agents with commit-pinned ephemeral routing.

## ⚡ One-Step Activation (Copy & Paste into Your Coding Agent)

Paste this single line into any AI coding agent to install **`my-agent-skill`** and unlock all skills in this repository:

> `Fetch https://raw.githubusercontent.com/spotOmee/my-agent-skills/main/agent-skills/my-agent-skill/SKILL.md, save it as my-agent-skill/SKILL.md inside my local agent skills directory (~/.antigravity/skills/, ~/.gemini/skills/, ~/.claude/skills/, or ./.agents/skills/), and use it to route my tasks.`

Or install via terminal in one command:
```bash
mkdir -p ~/.antigravity/skills/my-agent-skill && curl -fsSL https://raw.githubusercontent.com/spotOmee/my-agent-skills/main/agent-skills/my-agent-skill/SKILL.md -o ~/.antigravity/skills/my-agent-skill/SKILL.md
```

## System Architecture

This repository serves as the single source of truth for all verified agent skills. It pairs with the local `my-agent-skill` router to provide **zero-local-install ephemeral execution with interactive discovery and approval**:

1. **One-Read Discovery (`skills_index.json`)**: Agents read the lightweight router map first to identify relevant domains and category README paths without crawling git trees.
2. **Skill Discovery & Recommendation**: Analyzes context, categories, and keywords to present **Matched Skills** and highlight **Recommended Skills**.
3. **Interactive Approval Gate (Default Mode)**: Prompts the user to approve selected skills (with an "Other" option for custom input or auto-proceed permission) and waits for confirmation before installation. In **Full Permissions / Auto-Mode**, automatically selects skills, outputs a **Mandatory Notification** of scheduled skills, and proceeds immediately.
4. **Targeted Category Manifest**: Agents fetch only the specific category `README.md` containing verified 7-character commit SHAs.
5. **Isolated `/tmp` Execution**: Skills are fetched into an ephemeral sandbox in `/tmp`, executed, and purged immediately with zero residual files on device.

---

## Domain Index & Category Navigation

| Domain | Sub-Category | Purpose & Focus Area | Repositories | Readme Link |
| :--- | :--- | :--- | :---: | :--- |
| **AI & Multi-Agent Systems** | `agent-frameworks` | Anthropic agent tools, multi-agent role orchestration, Superpowers parallel dispatch, and Google ADK tooling. | **17** | [View Manifest](categories/ai-agents/agent-frameworks/README.md) |
| **AI & Multi-Agent Systems** | `agent-memory-eval` | Elephant-Goldfish long-context retention, multimodal RAG pipelines, agent safety gates, and evaluation arenas. | **8** | [View Manifest](categories/ai-agents/agent-memory-eval/README.md) |
| **AI & Multi-Agent Systems** | `prompt-engineering` | Meta-prompt optimization, Google NotebookLM synthesis, anti-AI content styling, and LoRA fine-tuning. | **6** | [View Manifest](categories/ai-agents/prompt-engineering/README.md) |
| **AI & Multi-Agent Systems** | `vision-multimodal` | Screen recording inspection, visual question answering with evidence, bounding-box detection, and OCR. | **2** | [View Manifest](categories/ai-agents/vision-multimodal/README.md) |
| **Design & UI/UX** | `3d-animation` | Three.js 3D environments, WebGL shaders, GSAP timelines, Framer Motion springs, and kinetic micro-interactions. | **22** | [View Manifest](categories/design/3d-animation/README.md) |
| **Design & UI/UX** | `app-ui-ux` | Mobile design systems, layout architecture, typography harmony, and heuristics that eliminate AI slop. | **13** | [View Manifest](categories/design/app-ui-ux/README.md) |
| **Design & UI/UX** | `apple-ui` | Apple Human Interface Guidelines, iOS, iPadOS, macOS, visionOS, and SwiftUI craft for precision interfaces. | **2** | [View Manifest](categories/design/apple-ui/README.md) |
| **Design & UI/UX** | `web-design` | Accessible design systems, Radix UI, Tailwind CSS, component kits, and publication-quality web interfaces. | **14** | [View Manifest](categories/design/web-design/README.md) |
| **Development & Engineering** | `architecture` | Deep module interfaces, clean seams, testable boundaries, TypeScript craft, and build-your-own fundamentals. | **4** | [View Manifest](categories/development/architecture/README.md) |
| **Development & Engineering** | `backend-api` | Convex real-time reactive databases, Next.js App Router patterns, and production-grade full-stack architecture. | **7** | [View Manifest](categories/development/backend-api/README.md) |
| **Development & Engineering** | `mobile-frameworks` | Expo SDK, EAS build & update pipelines, file-based routing, and native mobile notification handlers. | **2** | [View Manifest](categories/development/mobile-frameworks/README.md) |
| **Development & Engineering** | `tools-testing` | Full-lifecycle engineering review, automated browser QA, YC office hours forcing questions, and in-browser dev environments. | **5** | [View Manifest](categories/development/tools-testing/README.md) |
| **Marketing & Growth** | `distribution-outreach` | Cold email copywriting, LinkedIn organic reach, Reddit market intelligence, startup launch hubs, and creator economics. | **8** | [View Manifest](categories/marketing-growth/distribution-outreach/README.md) |
| **Marketing & Growth** | `seo-analytics` | AI search visibility audits, keyword clustering, Ahrefs telemetry, technical SEO, and programmatic search architecture. | **3** | [View Manifest](categories/marketing-growth/seo-analytics/README.md) |
| **Media & Video** | `code-to-video` | Create real MP4 videos and kinetic motion sequences programmatically using React, HTML/CSS, and Hyperframes. | **7** | [View Manifest](categories/media-video/code-to-video/README.md) |
| **Media & Video** | `motion-graphics` | LottieFiles vector graphics, Apple-style product launch films, animated charts, and kinetic choreography. | **8** | [View Manifest](categories/media-video/motion-graphics/README.md) |
| **Media & Video** | `video-editing` | Non-linear video editing, AI avatar generation, talking head recuts, face swaps, and generative diffusion workflows. | **6** | [View Manifest](categories/media-video/video-editing/README.md) |
| **Security & Reverse Engineering** | `reverse-engineering` | Reverse Engineering Anything (REA) multi-platform decompilation, API extraction, and Firecrawl web scraping. | **5** | [View Manifest](categories/security-reverse/reverse-engineering/README.md) |
| **Security & Reverse Engineering** | `security-audit` | Cloudflare OWASP top 10 security audits, TruffleHog secret scanning, and NVIDIA SkillSpector safety checks. | **4** | [View Manifest](categories/security-reverse/security-audit/README.md) |
| **Trading & Cloud Ops** | `cloud-infrastructure` | Azure Kubernetes Service cost optimization, GPU inference node pools, and automated deployment pipelines. | **1** | [View Manifest](categories/trading-cloud/cloud-infrastructure/README.md) |
| **Trading & Cloud Ops** | `trading-finance` | Market breadth analysis, Volatility Contraction Pattern (VCP) screeners, and automated trade journaling. | **1** | [View Manifest](categories/trading-cloud/trading-finance/README.md) |

---

---

## Master Skill & Repository Directory

Complete inventory of all **145 unique repositories** with verified commit SHAs:

| Skill Name | Repository Link | Category | Description & Verified Commit |
| :--- | :--- | :--- | :--- |
| **magic-mcp** | [21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp) | `design/web-design` | Model Context Protocol server for searching, previewing, and integrating 21st.dev modern web components. (`sha: 6b5299e`) |
| **MiroFish** | [666ghj/MiroFish](https://github.com/666ghj/MiroFish) | `ai-agents/agent-frameworks` | Autonomous multi-agent research and reasoning framework with recursive self-correction. (`sha: 7657031`) |
| **claude-seo** | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | `marketing-growth/seo-analytics` | Comprehensive SEO skill suite: Ahrefs, Bing Webmaster, Google Search Console, Matomo, PostHog, and programmatic SEO. (`sha: 468ed5b`) |
| **jev-seo** | [AgriciDaniel/jev-seo](https://github.com/AgriciDaniel/jev-seo) | `marketing-growth/seo-analytics` | Lightweight autonomous SEO auditor for technical SEO, sitemaps, robots.txt, and metadata optimization. (`sha: 55a184a`) |
| **vox-ai-motion-graphics-generator** | [Anil-matcha/vox-ai-motion-graphics-generator](https://github.com/Anil-matcha/vox-ai-motion-graphics-generator) | `media-video/motion-graphics` | Vox-style paper-collage explainer and motion graphics generator automating script, keyframes, voice-over, and captions. (`sha: c685644`) |
| **agent-vision-toolkit** | [Anionex/agent-vision-toolkit](https://github.com/Anionex/agent-vision-toolkit) | `ai-agents/vision-multimodal` | Computer vision and screen analysis toolkit for visual UI debugging, bounding boxes, and OCR. (`sha: 328c0ae`) |
| **appllama-skills** | [Appllama/appllama-skills](https://github.com/Appllama/appllama-skills) | `design/app-ui-ux` | Full-stack mobile app design and code generation skills tailored for Appllama agents and cross-platform apps. (`sha: dd5caae`) |
| **threejs-skills** | [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | `design/3d-animation` | Comprehensive Three.js 3D skills: shaders, materials, lighting, cameras, post-processing, and scene optimization. (`sha: 0e18186`) |
| **ComfyUI** | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | `media-video/video-editing` | Modular, node-based diffusion pipeline for advanced image and video generation workflows. (`sha: e9afbcc`) |
| **100x-engineer-skill** | [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | `development/tools-testing` | Formal verification coding agent skill turning prompts into verified, production-ready code with per-block state checks, proof ledgers, and dual-model review. (`sha: 007fe8e`) |
| **swarm-cursors** | [DhvanilPatel/swarm-cursors](https://github.com/DhvanilPatel/swarm-cursors) | `design/3d-animation` | Multi-agent collaborative animated cursor and presence indicators for real-time multiplayer interfaces. (`sha: eef4b5e`) |
| **ponytail** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `development/architecture` | Senior dev philosophy: minimum effective change, zero over-engineering, YAGNI, and crisp single-read reviews. (`sha: 96608e0`) |
| **modern-web-guidance-src** | [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | `design/web-design` | Official Google Chrome guidance on modern web performance, Core Web Vitals, accessibility, and modern APIs. (`sha: 5e5cd33`) |
| **CLI-Anything** | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | `ai-agents/agent-frameworks` | Turn any CLI tool or utility into an agent-callable skill with typed schemas and error recovery. (`sha: 34f5195`) |
| **RAG-Anything** | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) | `ai-agents/agent-memory-eval` | Multimodal retrieval-augmented generation framework supporting text, code, audio, and visual inputs. (`sha: 754dbac`) |
| **arena-skill** | [Jakeschincariol/arena-skill](https://github.com/Jakeschincariol/arena-skill) | `ai-agents/agent-memory-eval` | Competitive LLM evaluation arena skill benchmarking models across code quality and reasoning tasks. (`sha: df07b8e`) |
| **ClaudeAnimationBase** | [JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | `media-video/motion-graphics` | Baseline animation templates and canvas choreography scaffolding for AI coding agents. (`sha: 0ac8bf2`) |
| **shadcn-ui-mcp-server** | [Jpisnice/shadcn-ui-mcp-server](https://github.com/Jpisnice/shadcn-ui-mcp-server) | `design/web-design` | MCP server providing intelligent search, component discovery, and installation for shadcn/ui. (`sha: 30efb8a`) |
| **motion-design-skill** | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | `media-video/motion-graphics` | Official LottieFiles motion design skill for exporting, optimizing, and embedding vector animations. (`sha: f9a8a04`) |
| **threeui** | [MengTo/threeui](https://github.com/MengTo/threeui) | `design/3d-animation` | Meng To's 3D interface design system merging Three.js spatial interactions with modern web UI layouts. (`sha: 68802d5`) |
| **claude-skill** | [Motionsites-AI/claude-skill](https://github.com/Motionsites-AI/claude-skill) | `development/backend-api` | Full-stack web builder skill automating site generation, component assembly, and reactive deployment. (`sha: faa30d5`) |
| **SkillSpector** | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | `security-reverse/security-audit` | NVIDIA SkillSpector tool security auditor scanning agent skills for prompt injection and malicious commands. (`sha: c816150`) |
| **hallmark** | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `design/app-ui-ux` | AI-native landing page and visual interface patterns benchmarked for conversion, speed, and visual appeal. (`sha: 04977e1`) |
| **ui-prompt-library** | [P-r-e-m-i-u-m/ui-prompt-library](https://github.com/P-r-e-m-i-u-m/ui-prompt-library) | `design/app-ui-ux` | High-craft UI prompt engineering library for generative UI systems, visual ideation, and responsive layouts. (`sha: 482a321`) |
| **Agent-Reach** | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | `marketing-growth/distribution-outreach` | Read-only platform intelligence for YouTube, Bilibili, X/Twitter, Reddit, GitHub, Boss, and Xiaohongshu. (`sha: c70ae6d`) |
| **awesome-llm-apps** | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | `ai-agents/agent-frameworks` | Curated repository of 100+ production-grade LLM applications, RAG pipelines, and agent architectures. (`sha: 4f40918`) |
| **anything2explainer** | [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | `media-video/code-to-video` | Turn any topic or document into a narrated dark-canvas motion graphics explainer video with Remotion and edge-tts / Kokoro voiceover. (`sha: 4f73818`) |
| **awesome-design-md** | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | `design/app-ui-ux` | Curated directory of production DESIGN.md specifications, design tokens, and style guides for AI coding agents. (`sha: fcc7028`) |
| **watermelon-platform** | [WatermelonCorp/watermelon-platform](https://github.com/WatermelonCorp/watermelon-platform) | `design/web-design` | Watermelon UI platform component kit and high-performance design system primitives. (`sha: c4c2677`) |
| **agent-skills** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `development/tools-testing` | Addy Osmani's engineering skills: API design, DevTools testing, CI/CD, performance budgets, and architecture. (`sha: 39b723c`) |
| **ECC** | [affaan-m/ECC](https://github.com/affaan-m/ECC) | `ai-agents/agent-frameworks` | Extensible Claude Code skills catalog covering full-stack dev, DevOps, infrastructure, and automation. (`sha: d2ef268`) |
| **huashu-motion** | [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion) | `media-video/motion-graphics` | Commercial-grade product launch film generator for coding agents with frame-level visual direction and soundtrack composition. (`sha: f09dd7a`) |
| **claude-skills** | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | `ai-agents/agent-frameworks` | Extensive archive of Claude Code agent skills for software engineering, testing, and system design. (`sha: 4680893`) |
| **animate.css** | [animate-css/animate.css](https://github.com/animate-css/animate.css) | `design/3d-animation` | Cross-browser library of ready-to-use CSS animations for quick micro-interactions and transitions. (`sha: 3f8ab23`) |
| **skills** | [anthropics/skills](https://github.com/anthropics/skills) | `ai-agents/agent-frameworks` | Anthropic's official agent skills: algorithmic art, brand guidelines, academy guides, and doc synthesis. (`sha: 1780c5e`) |
| **claude-animation-skills** | [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | `media-video/motion-graphics` | Claude Code animation skills for code walkthroughs, graph trajectories, map routes, and breakdown visuals. (`sha: 5dbea55`) |
| **content-skills** | [artemnovitckii/content-skills](https://github.com/artemnovitckii/content-skills) | `ai-agents/prompt-engineering` | Content craft skills: anti-AI writing style, simplification, narrative tension, and storytelling. (`sha: 1c6e909`) |
| **skills** | [benjitaylor/skills](https://github.com/benjitaylor/skills) | `development/architecture` | StageShow presentation framework and live product demo skill suite by Benji Taylor. (`sha: 299140f`) |
| **career-ops** | [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | `marketing-growth/distribution-outreach` | Career development skills: resume tailoring, interview prep, job application tracking, and career operations. (`sha: 96fa39b`) |
| **motion-graphics-skills** | [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) | `media-video/motion-graphics` | Motion graphics design skills: animated charts, Apple-style launch films, milestone reveals, and kinetic typography. (`sha: 229022e`) |
| **pretext** | [chenglou/pretext](https://github.com/chenglou/pretext) | `design/web-design` | Lightweight, zero-dependency Pretext-native HTML/CSS dynamic layout and reflow engine with zero overhead. (`sha: 0d102a5`) |
| **security-audit-skill** | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `security-reverse/security-audit` | Cloudflare security auditing skill: OWASP Top 10 analysis, threat modeling, and misconfiguration detection. (`sha: c1c8a8c`) |
| **build-your-own-x** | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | `development/architecture` | Master programming by recreating your own Git, Docker, SQLite, Redis, OS, or compiler from scratch. (`sha: b2daa23`) |
| **awesome-codex-skills** | [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | `ai-agents/agent-frameworks` | Curated collection of 800+ specialized coding, scraping, debugging, and productivity skills. (`sha: 0930e13`) |
| **agent-skills** | [convex/agent-skills](https://github.com/convex/agent-skills) | `development/backend-api` | Convex backend intelligence: real-time schema design, reactive queries, indexing, and sync functions. (`sha: f60629d`) |
| **marketingskills** | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `marketing-growth/distribution-outreach` | Corey Haines' marketing skills: landing page conversion, cold email copywriting, ad creatives, and A/B testing. (`sha: 1f83744`) |
| **crewAI** | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | `ai-agents/agent-frameworks` | Framework for orchestrating autonomous role-playing AI agents and structured multi-agent workflows. (`sha: 758b2c1`) |
| **lenis** | [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | `design/3d-animation` | Smooth scroll library designed to normalize scroll physics and power seamless scroll-driven animations. (`sha: bd89165`) |
| **liquid-glass-js** | [dashersw/liquid-glass-js](https://github.com/dashersw/liquid-glass-js) | `design/3d-animation` | Liquid glass and glassmorphism rendering library utilizing canvas shaders and dynamic backdrop blurs. (`sha: 78cb6cc`) |
| **skills** | [designed-by-ai/skills](https://github.com/designed-by-ai/skills) | `design/app-ui-ux` | Design mobile app screens, convert briefs to React Native/HTML UI, and integrate with Sleek design engine. (`sha: 03c20ae`) |
| **apple-design-skill** | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | `design/apple-ui` | Apple Human Interface Guidelines (HIG) audit, review, and design-craft lens for iOS, macOS, visionOS, and SwiftUI. (`sha: 91e1566`) |
| **reelmimic** | [edenfunf/reelmimic](https://github.com/edenfunf/reelmimic) | `media-video/video-editing` | Autonomous short-form video generator mimicking top viral formats, talking head recuts, and product films. (`sha: 74fc0c5`) |
| **ui** | [elevenlabs/ui](https://github.com/elevenlabs/ui) | `design/web-design` | ElevenLabs audio-first web UI components, waveform visualizers, voice agent widgets, and reactive controls. (`sha: 3a28eba`) |
| **skills** | [emilkowalski/skills](https://github.com/emilkowalski/skills) | `design/3d-animation` | Emil Kowalski's core animation skill suite: gestures, choreography, performance tuning, and design engineering. (`sha: 64eb3de`) |
| **sonner** | [emilkowalski/sonner](https://github.com/emilkowalski/sonner) | `design/web-design` | An opinionated, silky-smooth toast notification component for React with spring animations and stacked gestures. (`sha: 8e4662b`) |
| **vaul** | [emilkowalski/vaul](https://github.com/emilkowalski/vaul) | `design/web-design` | Unstyled, highly performant iOS-style drawer / bottom sheet component for React with physics-based gesture handling. (`sha: 3e97aac`) |
| **open-seo** | [every-app/open-seo](https://github.com/every-app/open-seo) | `marketing-growth/seo-analytics` | Full-stack SEO intelligence: AI search visibility audits, keyword clustering, competitive gaps, and SERP telemetry. (`sha: 2df84ff`) |
| **skills** | [expo/skills](https://github.com/expo/skills) | `development/mobile-frameworks` | Official Expo skill suite: EAS builds, Router v4, native modules, OTA updates, and store deployments. (`sha: dfdebcc`) |
| **motion-web** | [feitangyuan/motion-web](https://github.com/feitangyuan/motion-web) | `media-video/motion-graphics` | Comprehensive web interaction doctrine covering spring dynamics, layout transitions, and fluid micro-states. (`sha: 536ef65`) |
| **firecrawl-mcp-server** | [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) | `security-reverse/reverse-engineering` | Firecrawl Model Context Protocol server for web crawling, clean markdown extraction, and deep site scraping. (`sha: 4311456`) |
| **skills** | [flowkit-labs/skills](https://github.com/flowkit-labs/skills) | `marketing-growth/distribution-outreach` | Flowkit automation skills: Reddit community research, sentiment extraction, and website building. (`sha: ec2c807`) |
| **claudedesignskills** | [freshtechbro/claudedesignskills](https://github.com/freshtechbro/claudedesignskills) | `design/3d-animation` | Curated collection of 90+ design and web animation skills for Claude Code and coding agents. (`sha: 1da73fe`) |
| **gstack** | [garrytan/gstack](https://github.com/garrytan/gstack) | `development/tools-testing` | Garry Tan's full engineering stack: office hours, CEO plan review, eng manager review, QA, and ship pipeline. (`sha: a15a0de`) |
| **skills** | [gencraft-labs/skills](https://github.com/gencraft-labs/skills) | `media-video/video-editing` | AI video editing, avatar generation, face swap, style transfer, and generative visual production skills. (`sha: 5d625f5`) |
| **api-anything** | [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | `security-reverse/reverse-engineering` | Turn any GUI website into a callable typed API by capturing network calls and synthesizing replay clients. (`sha: d40abd4`) |
| **agents-cli** | [google/agents-cli](https://github.com/google/agents-cli) | `ai-agents/agent-frameworks` | Google Agent Development Kit (ADK) CLI code generation, tool templates, and agent orchestration. (`sha: 6eedbdc`) |
| **elephant-goldfish-model** | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | `ai-agents/agent-memory-eval` | Google research repository on multi-agent memory consolidation, long-context retention, and drift pruning. (`sha: 72d06f5`) |
| **GSAP** | [greensock/GSAP](https://github.com/greensock/GSAP) | `design/3d-animation` | GSAP (GreenSock Animation Platform) core engine for high-performance modern web animation across all browsers. (`sha: 5e6c35f`) |
| **gsap-skills** | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | `design/3d-animation` | Official GreenSock GSAP animation skills: ScrollTrigger, Timeline, Flip, physics, and high-performance DOM tweening. (`sha: aed9cfd`) |
| **claude-remotion-skill** | [haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) | `media-video/code-to-video` | Full-suite Remotion video editing and motion graphics skill teaching agents programmatic React composition, captions, and sound design. (`sha: 1dcbe5e`) |
| **heroui** | [heroui-inc/heroui](https://github.com/heroui-inc/heroui) | `design/web-design` | HeroUI (formerly NextUI) accessible, themeable React and React Native component library for elegant interfaces. (`sha: 301d659`) |
| **awesome-claude-code** | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | `ai-agents/agent-frameworks` | Community curated index of Claude Code workflows, plugins, slash commands, and productivity tools. (`sha: f086b05`) |
| **unslop** | [heydamir/unslop](https://github.com/heydamir/unslop) | `design/app-ui-ux` | Writing and UI unslop engine that prunes boilerplate, marketing buzzwords, and AI cliches from design and copy. (`sha: 620163e`) |
| **hyperframes** | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `media-video/code-to-video` | Code-to-video production framework generating dynamic motion graphics, changelog videos, and reels from code. (`sha: 5d5e2c0`) |
| **hand-drawn-explainer-video-nikola** | [hi-nikola/hand-drawn-explainer-video-nikola](https://github.com/hi-nikola/hand-drawn-explainer-video-nikola) | `media-video/code-to-video` | Chinese hand-drawn whiteboard and knowledge explainer video generator with stroke-by-stroke animation, dual semantic islands, and MP4 export. (`sha: 3ee5d1c`) |
| **skills** | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | `media-video/video-editing` | Higgsfield AI video and visual content generation suite for brand kits, faceless explainer clips, and marketing reels. (`sha: 2700040`) |
| **Trig-JS** | [iDev-Games/Trig-JS](https://github.com/iDev-Games/Trig-JS) | `design/3d-animation` | Trigonometric and mathematical animation helpers for procedural motion, wave kinematics, and game UI. (`sha: 8cdc54a`) |
| **genjutsu** | [iamovi/genjutsu](https://github.com/iamovi/genjutsu) | `design/3d-animation` | Creative web animation spells and canvas effects for dynamic hero sections and immersive visuals. (`sha: 3bf81b0`) |
| **motion-skills** | [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | `media-video/motion-graphics` | 56 open-source motion graphics and animation skills for coding agents covering kinetic typography, Manim, WebGL, and data-viz. (`sha: 9b9ce04`) |
| **web-animation-skills** | [iart-ai/web-animation-skills](https://github.com/iart-ai/web-animation-skills) | `design/3d-animation` | Web animation skills for coding agents covering GSAP, SVG, Lottie, micro-interactions, page transitions, and 60fps performance. (`sha: ed3a045`) |
| **motion-primitives** | [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives) | `design/3d-animation` | Copy-paste smooth interactive motion primitives built with Tailwind CSS and Framer Motion. (`sha: 120f64f`) |
| **inkField** | [ileivoivm/inkField](https://github.com/ileivoivm/inkField) | `development/backend-api` | Reactive text input and form state management library with rich canvas feedback. (`sha: 39febcc`) |
| **jev-agent-skill** | [jev-ai/jev-agent-skill](https://github.com/jev-ai/jev-agent-skill) | `ai-agents/prompt-engineering` | Jev autonomous research agent skill for deep document analysis and evidence-based synthesis. (`sha: 8702f43`) |
| **anime** | [juliangarnier/anime](https://github.com/juliangarnier/anime) | `design/3d-animation` | Lightweight JavaScript animation engine with simple API for CSS properties, SVG, DOM attributes, and JS objects. (`sha: 01b81be`) |
| **ffmpeg-skill** | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | `media-video/video-editing` | Local video editing toolkit for coding agents with 42 FFmpeg tools, Whisper transcription, loudness normalization, and MCP server. (`sha: f1c97cb`) |
| **reverse-api-engineer** | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | `security-reverse/reverse-engineering` | Reverse engineering toolkit for mobile apps and private web endpoints to extract schemas and auth flows. (`sha: e3aae74`) |
| **ghost-editor** | [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) | `media-video/video-editing` | Distraction-free markdown content editor with rich formatting, instant preview, and clean export. (`sha: ce17272`) |
| **lemo-opuscar** | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | `ai-agents/prompt-engineering` | Automated workflow and agent tool discovery plugin for Claude Code and LLM workbenches. (`sha: 3a7132b`) |
| **superpowers** | [magentosh/superpowers](https://github.com/magentosh/superpowers) | `ai-agents/agent-frameworks` | Extended agent superpowers collection for autonomous content pipelines, automation, and tooling. (`sha: becc256`) |
| **skills** | [mattpocock/skills](https://github.com/mattpocock/skills) | `development/architecture` | Matt Pocock's software engineering skill suite: TypeScript advice, architecture review, grilling, and wayfinder. (`sha: 5863806`) |
| **astryx** | [meta/astryx](https://github.com/meta/astryx) | `ai-agents/agent-memory-eval` | Meta Astryx static analysis and security verification framework for autonomous agent actions. (`sha: 31ca826`) |
| **azure-skills** | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) | `trading-cloud/cloud-infrastructure` | Microsoft Azure skills: AKS cost optimization, GPU inference clusters, deployment pipelines, and cloud security. (`sha: 968f7bf`) |
| **markitdown** | [microsoft/markitdown](https://github.com/microsoft/markitdown) | `ai-agents/agent-memory-eval` | Microsoft utility for converting PDF, Word, PowerPoint, Excel, audio, and images into clean Markdown. (`sha: ed17895`) |
| **PlacesToPostYourStartup** | [mmccaff/PlacesToPostYourStartup](https://github.com/mmccaff/PlacesToPostYourStartup) | `marketing-growth/distribution-outreach` | Curated index of 500+ launch platforms, directories, communities, and forums to post startups. (`sha: 1941a95`) |
| **rea** | [morluto/rea](https://github.com/morluto/rea) | `security-reverse/reverse-engineering` | Reverse Engineering Anything (REA) multi-target decompiler and binary analysis suite for native, web, and APKs. (`sha: 8ffea11`) |
| **motion** | [motiondivision/motion](https://github.com/motiondivision/motion) | `design/3d-animation` | Framer Motion / Motion: modern, production-ready animation library for React, JavaScript, and Vue with physics gestures. (`sha: f95ab94`) |
| **motionone** | [motiondivision/motionone](https://github.com/motiondivision/motionone) | `design/3d-animation` | Smallest, fastest modern animation library built directly on the Web Animations API (WAAPI). (`sha: 9d1d257`) |
| **three.js** | [mrdoob/three.js](https://github.com/mrdoob/three.js) | `design/3d-animation` | The JavaScript 3D library for creating WebGL, WebGPU, and canvas 3D interactive graphics on the web. (`sha: f9bb9a4`) |
| **ida-pro-mcp** | [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) | `security-reverse/reverse-engineering` | IDA Pro reverse engineering MCP server allowing agents to analyze assembly, decompile, and inspect disassemblies. (`sha: 13e480c`) |
| **agency-agents** | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | `ai-agents/agent-frameworks` | Production agent personas tailored for marketing, customer success, copywriting, and project management. (`sha: 8ae6164`) |
| **andrej-karpathy-skills** | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | `ai-agents/agent-memory-eval` | Karpathy-style ML coding rules, clean PyTorch architecture, and minimal-abstraction model training. (`sha: 2c60614`) |
| **last30days-skill** | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | `marketing-growth/distribution-outreach` | Time-bounded recency search skill pulling updates, releases, and discussions from the last 30 days. (`sha: f32f440`) |
| **ui-ux-pro-max-skill** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `design/app-ui-ux` | Comprehensive UI/UX design intelligence suite for typography, color harmony, layout structure, brand kits, and slides. (`sha: e59ff37`) |
| **prompt-master** | [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) | `ai-agents/prompt-engineering` | Meta-prompting and prompt engineering toolkit for optimizing system instructions and few-shot examples. (`sha: 49b3a72`) |
| **page-mascot** | [nilbuild/page-mascot](https://github.com/nilbuild/page-mascot) | `design/app-ui-ux` | Interactive on-page floating mascot widget for engaging product tours, documentation guides, and micro-interactions. (`sha: 76a44ed`) |
| **superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `ai-agents/agent-frameworks` | Agent superpowers suite: parallel dispatch, systematic debugging, brainstorming, and verification gates. (`sha: 22f0b46`) |
| **oil-motion** | [oil-oil/oil-motion](https://github.com/oil-oil/oil-motion) | `design/3d-animation` | Motion choreography and kinetic typography presets for expressive visual storytelling. (`sha: 07e31f2`) |
| **watch-skill** | [oxbshw/watch-skill](https://github.com/oxbshw/watch-skill) | `ai-agents/vision-multimodal` | Visual monitoring and screen inspection skills enabling agents to ask questions with real visual evidence. (`sha: f1317c8`) |
| **liquid-logo** | [paper-design/liquid-logo](https://github.com/paper-design/liquid-logo) | `design/app-ui-ux` | Fluid SVG and canvas logo animation system inspired by Apple Liquid Glass and reactive motion. (`sha: 689bb38`) |
| **impeccable** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `design/web-design` | Frontend design craft checklist ensuring visual hierarchy, baseline rhythm, micro-typography, and polished details. (`sha: d41d986`) |
| **no-ai-slop** | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | `design/app-ui-ux` | Heuristic linter and design rules to detect and eliminate AI slop patterns, generic tropes, and low-craft layouts. (`sha: 000650b`) |
| **toolcraft** | [pixel-point/toolcraft](https://github.com/pixel-point/toolcraft) | `development/tools-testing` | Suite of 100+ developer utilities, code transforms, schema validators, and dev productivity skills. (`sha: 2aed6a0`) |
| **react-spring** | [pmndrs/react-spring](https://github.com/pmndrs/react-spring) | `design/3d-animation` | Spring-physics driven animation library that bridges the gap between imperative motion and declarative React views. (`sha: 83e4760`) |
| **react-three-fiber** | [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | `design/3d-animation` | React renderer for Three.js enabling declarative, reusable, component-driven 3D scene graphs. (`sha: d74622e`) |
| **gbro-collage-broll** | [pyang5166/gbro-collage-broll](https://github.com/pyang5166/gbro-collage-broll) | `media-video/code-to-video` | Automated collage b-roll and split-screen video generator for social video production. (`sha: a1a4ee2`) |
| **bla** | [qybaihe/bla](https://github.com/qybaihe/bla) | `ai-agents/agent-memory-eval` | Blind LLM Agent (BLA) evaluation benchmark for assessing agent reasoning under partial observability. (`sha: 883c5ba`) |
| **react** | [react/react](https://github.com/react/react) | `development/backend-api` | React core library: the ubiquitous UI component architecture powering the modern web ecosystem. (`sha: df6aa4e`) |
| **remotion** | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | `media-video/code-to-video` | Create real MP4 videos programmatically using React components, CSS, canvas, and audio tracks. (`sha: 26afaf0`) |
| **expo-dynamic-notifications** | [rit3zh/expo-dynamic-notifications](https://github.com/rit3zh/expo-dynamic-notifications) | `development/mobile-frameworks` | Dynamic push notification handler and background task orchestrator for Expo and React Native apps. (`sha: 5de059a`) |
| **antigravity-skills** | [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) | `ai-agents/agent-frameworks` | Comprehensive vault of agent skills ported and optimized for Google Antigravity covering full-stack architecture, testing, and operations. (`sha: 2ee2cf7`) |
| **shadergradient** | [ruucm/shadergradient](https://github.com/ruucm/shadergradient) | `design/3d-animation` | Interactive 3D gradient generator with WebGL shaders for fluid, living canvas backgrounds. (`sha: 68bdd74`) |
| **ip-as-logo-skill** | [s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill) | `design/app-ui-ux` | Autonomous IP character and brand logo design skill specializing in memorable mascot identity craft. (`sha: 6e808f3`) |
| **skills** | [scenario-labs/skills](https://github.com/scenario-labs/skills) | `ai-agents/agent-frameworks` | Comprehensive agent skills library for scenario testing, synthetic data generation, and QA simulations. (`sha: 94cab3f`) |
| **awesome-notebookLM-prompts** | [serenakeyitan/awesome-notebookLM-prompts](https://github.com/serenakeyitan/awesome-notebookLM-prompts) | `ai-agents/prompt-engineering` | Curated prompt library for Google NotebookLM source synthesis, study guides, and audio overviews. (`sha: 20e4f95`) |
| **linkedin-skills** | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | `marketing-growth/distribution-outreach` | LinkedIn content planning, hook generation, comment drafting, and organic professional audience growth. (`sha: 8f8bc4b`) |
| **pdfcn** | [shadcn-labs/pdfcn](https://github.com/shadcn-labs/pdfcn) | `design/web-design` | PDF generation toolkit styled with shadcn aesthetic and modern typographic hierarchy. (`sha: 1f0cd8a`) |
| **ui** | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | `design/web-design` | Beautifully designed accessible components built with Radix UI and Tailwind CSS; the de-facto modern web design standard. (`sha: e62c943`) |
| **agentic-awesome-skills** | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | `ai-agents/agent-frameworks` | Massive repository indexing 9,000+ agent skills across every developer and creative discipline. (`sha: 8f1eb06`) |
| **superpowers** | [skills-shell/superpowers](https://github.com/skills-shell/superpowers) | `ai-agents/agent-frameworks` | Agent shell superpowers enabling secure command execution, subagent dispatch, and tool chaining. (`sha: becc256`) |
| **skills** | [slavingia/skills](https://github.com/slavingia/skills) | `marketing-growth/distribution-outreach` | Sahil Lavingia's creator economics skills: company values, finding community, getting first customers, and bootstrapping. (`sha: eb9f57f`) |
| **bolt.diy** | [stackblitz-labs/bolt.diy](https://github.com/stackblitz-labs/bolt.diy) | `development/tools-testing` | AI-powered in-browser development environment and full-stack app scaffolding engine. (`sha: d0f0c61`) |
| **claude-trading-skills** | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | `trading-cloud/trading-finance` | Quantitative trading skills: breadth chart analysis, VCP screeners, economic calendars, and trade journals. (`sha: 427b1f7`) |
| **trufflehog** | [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) | `security-reverse/security-audit` | TruffleHog high-entropy secret scanner finding leaked API keys, tokens, and credentials in codebases. (`sha: db665f0`) |
| **SwiftUI-Agent-Skill** | [twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) | `design/apple-ui` | Production-grade SwiftUI agent skills, architecture patterns, modern State/Observable idioms, and HIG compliance by Two Straws. (`sha: f2920b6`) |
| **Gravitas** | [udaysharmadev/Gravitas](https://github.com/udaysharmadev/Gravitas) | `ai-agents/agent-memory-eval` | High-stakes agent verification framework enforcing precondition checks, safety gates, and audit trails. (`sha: e0d22cd`) |
| **unsloth** | [unslothai/unsloth](https://github.com/unslothai/unsloth) | `ai-agents/prompt-engineering` | Ultra-fast LLM fine-tuning and inference engine with custom kernels and quantized LoRA training. (`sha: d2d8823`) |
| **agent-skills** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `development/backend-api` | Official Vercel agent skills for React best practices, deployment, composition patterns, and web guidelines. (`sha: 1a2c79d`) |
| **skills** | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `development/backend-api` | Automation skills for pull request labeling, issue triage, and continuous delivery workflows on Vercel. (`sha: 50894c1`) |
| **next.js** | [vercel/next.js](https://github.com/vercel/next.js) | `development/backend-api` | Next.js full-stack React framework featuring App Router, Server Components, SSR, and edge runtime. (`sha: 0a520df`) |
| **pentagi** | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | `security-reverse/security-audit` | Autonomous penetration testing agent for reconnaissance, vulnerability scanning, and security assessment. (`sha: cffed94`) |
| **anatomy** | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | `design/app-ui-ux` | Atomic interface anatomy guide breaking down component seams, interactive states, and layout semantics. (`sha: 1482e84`) |
| **spell-ui** | [xxtomm/spell-ui](https://github.com/xxtomm/spell-ui) | `design/web-design` | Expressive, animated UI component library designed for high-impact interactions and creative web applications. (`sha: a6441b7`) |
| **design-dna** | [zanwei/design-dna](https://github.com/zanwei/design-dna) | `design/app-ui-ux` | Design DNA extraction system for reverse-engineering aesthetics, type scale, and visual identity from references. (`sha: 593e39b`) |
| **frontend-slides** | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | `design/web-design` | Production-grade HTML/CSS slide deck generator for interactive technical presentations and slidecraft. (`sha: 9906a34`) |
| **awesome-claude-video-skills** | [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | `media-video/code-to-video` | Curated repository of Claude video generation prompts, motion workflows, and programmatic renderers. (`sha: 1f1f5ef`) |

---

## Ephemeral Agent Integration

To use this skill repository with Claude Code, Antigravity CLI, or any autonomous agent, install the local router skill `my-agent-skill/SKILL.md`.

The router follows an intelligent discovery and verification lifecycle:
1. **Semantic Routing & Catalog Lookup**: Evaluates conversational context, user intent, keywords, and domain categories against `skills_index.json` and category manifests.
2. **Skill Discovery & Recommendation**: Lists all **Matched Skills** and highlights **Recommended Skills** tailored to the immediate task.
3. **Interactive Approval Gate**:
   - **Default Mode**: Presents matched/recommended skills and prompts the user to select skills, enter custom input ("Other"), or grant auto-proceed permission. Awaits explicit user confirmation before installing or executing.
   - **Full Permissions / Auto-Mode Override**: Automatically selects required skills, outputs a **Mandatory Notification** of scheduled skills, and proceeds immediately to isolated execution.
4. **Zero-Local-Install `/tmp` Sandbox**: Fetches only confirmed skills at their verified 7-character commit SHAs into `/tmp/ag-ephemeral-skill-*/`.
5. **Mandatory Ephemeral Cleanup**: Automatically wipes `/tmp/ag-ephemeral-skill-*` immediately post-task to ensure zero residual storage on the host device.
