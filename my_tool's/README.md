# My Tools

Complete Markdown inventory of all locally used CLI tools, agent skill repositories, and core runtimes, organized by task and workflow stage.

> Only public repositories and official tool URLs are listed here. Private session/credential stores are intentionally excluded.

---

## 1. Media Production Workflow (Chronological Order)

### A. Cutting, Trimming, Download & Prep
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **FFmpeg** | [ffmpeg.org](https://ffmpeg.org/) ([FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg)) | `ffmpeg` | `6.1.1-3ubuntu5` | Core cutting, trimming, joining, silence removal, encoding, and stream muxing. |
| **FFprobe** | [ffmpeg.org/ffprobe.html](https://ffmpeg.org/ffprobe.html) | `ffprobe` | wrapper over `ffmpeg` | Media probing (duration, resolution, FPS, codecs, bitrate, audio streams). |
| **ffmpeg-skill** | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | `ffmpeg-skill` | `4.40.44` (`sha: 6e452fe`) | 41–42 local Python/MCP tools over FFmpeg for cutting, captions, reframing, loudness, and platform exports. |
| **yt-dlp** | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | `yt-dlp` | `2026.12.12` (`sha: 525b8eb`) | Downloads video, audio, subtitles, chapters, and metadata from 1000+ sites. |
| **rea-video** | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | `rea-video` | `sha: 80deb2b` | Shot-by-shot reverse engineering of reference videos (cuts, overlays, audio timing, remake plan). |

### B. Composition, Editing & Procedural Animation
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **HyperFrames** | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `hyperframes` + 9 skills (`figma`, `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `slideshow`, `style-sampling`) | CLI `0.10.63` (`sha: 2d96e28`) | HTML/CSS/JS video composition engine, registry overlays/transitions, and MP4 renderer. |
| **Remotion Agent Skills** | [remotion-dev/skills](https://github.com/remotion-dev/skills) | 14 `remotion-*` skills (`best-practices`, `captions`, `create`, `docs`, `elements`, `interactivity`, `license`, `maps`, `markup`, `multimedia`, `render`, `saas`, `studio`, `upgrade`) | `sha: 2d81424` | Official React programmatic video editing, elements, maps, captions, studio, and rendering skills. |
| **Animate** | [cth9191/animate](https://github.com/cth9191/animate) | `animate` | `sha: 7e5eb56` | Procedural single-file `<canvas>` animation skill (7 built-in styles, storyboarding, beat-mapped timing, MP4 export). |

### C. Effects, Assets, Transcription & Captions
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Openverse** | [WordPress/openverse](https://github.com/WordPress/openverse) | [Public API](https://api.openverse.org/v1/) | `sha: a361cd4` | Openly licensed stock images and audio/SFX assets via REST API (note: local `ov` server requires Docker). |
| **OpenAI Whisper** | [openai/whisper](https://github.com/openai/whisper) | `whisper` | `20250625` (`sha: 8609812`) | Local speech-to-text transcription and subtitle generation (`base.pt`, `tiny.pt`). |
| **faster-whisper** | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Python (`faster_whisper`) | `1.2.1` (`sha: 6195942`) | Fast CTranslate2 Whisper engine with word-level timestamps for captions and `animate` voice sync. |
| **edge-tts** | [rany2/edge-tts](https://github.com/rany2/edge-tts) | `edge-tts` / `edge-playback` | `7.3.1` (in `/opt/whisper-env`) | Optional neural text-to-speech voiceover generation. |

### D. Sound Effects, Foley & Audio Post-Production
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **earshot** | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | `earshot`, `real-sound` | `1.0.0` (`sha: 613c867`) | Procedural/modeled SFX synthesis (UI cues, foley, ambience, drums) plus audio listening/mix QA and soundtrack workflow. |
| **Clipwing Skills (real-sfx)** | [Clipwing/skills](https://github.com/Clipwing/skills) | `real-sfx` | `sha: edbefcb` | Frame-accurate real recorded SFX placement on rendered MP4/HyperFrames videos (ships 78 CC0 UI sounds). |

---

## 2. Browser Automation, Scraping & Intelligence
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Obscura** | [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) | `obscura`, `obscura-worker` | `0.2.9` (`sha: 0f93485`) | Native Rust stealth headless CDP browser engine (Playwright drop-in replacement for Chromium). |
| **Agent-Reach** | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | `agent-reach` | `sha: 1571cbd` | Read-only platform intelligence across YouTube, Bilibili, X/Twitter, Reddit, GitHub, V2EX, and job boards. |
| **API-Anything** | [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | `api-anything` (CLI + MCP) | `sha: 79e4eef` | Turns GUI-only websites into callable typed APIs by capturing and replaying frontend requests. |

---

## 3. Security, Reverse Engineering & Code Migration
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **NVIDIA SkillSpector** | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | `skillspector` (CLI + MCP) | `v2.12.0` (`sha: c41a67a`) | Audits AI agent skills for prompt injection, over-permissioned tools, and malicious code. |
| **REA (`rea-agents`)** | [morluto/rea](https://github.com/morluto/rea) | `rea` (CLI + MCP) | `6.5.0` | Multi-target reverse engineering for native, managed, Electron/JS, APKs, firmware, and browser bundles. |
| **Craft Anything** | [storytold/craft-anything](https://github.com/storytold/craft-anything) | `craft-anything`, `craft-anything-cli` (MCP) | `0.6.1` (`sha: f28af4e`) | Evidence-backed shipped-software investigation workflow with durable briefs, plans, hypotheses, and findings. |
| **Rust Anything** | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | `rust-anything` (CLI + MCP) | `5.0.1` (`sha: b6bc1c3`) | Profiles, bridges, records, ports, diffs, benchmarks, shadows, and gates migrations from other languages to Rust. |

---

## 4. Agent Routing, Maintenance & Cloud DevOps
| Tool / Repo | URL | Skill / CLI | Version / Verified SHA | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **My Agent Skills** | [spotOmee/my-agent-skills](https://github.com/spotOmee/my-agent-skills) | `my-agent-skill`, `my-agent-skill-audit` | this repo | Commit-pinned ephemeral skill catalog and intelligent task router. |
| **Find Skills** | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `find-skills` | `sha: 50894c1` | Discovers and installs agent skills from the open ecosystem. |
| **Deep Cleanup** | [spotOmee/deep-cleanup](https://github.com/spotOmee/deep-cleanup) | `deep-cleanup` | `sha: 161b910` | Universal agent-agnostic developer cache and storage bloat cleaner with protected allowlists. |
| **Git Commit** | [spotOmee/git-commit](https://github.com/spotOmee/git-commit) | `git-commit` | `sha: 4d6607a` | Zero-storage-bloat GitHub sync skill with auto-README generation and secret/large-file guards. |
| **GitHub Actions APK Build** | [spotOmee/github-actions-apk-build](https://github.com/spotOmee/github-actions-apk-build) | `github-actions-apk-build` | `sha: e16ee80` | Autonomous cloud Android APK builder via GitHub Actions with Release/Telegram delivery. |

---

## 5. Core Runtimes & System CLI Engines
| Tool | URL | Version | Role |
| :--- | :--- | :--- | :--- |
| **Node.js** | [nodejs.org](https://nodejs.org/) | `v22.23.3` | JavaScript runtime for CLI tools, MCP servers, and video tooling. |
| **npm** | [npmjs.com](https://www.npmjs.com/) | `10.9.9` | Node package manager. |
| **Bun** | [bun.sh](https://bun.sh/) | `1.4.4` | Fast JS/TS runtime and package engine. |
| **Python** | [python.org](https://www.python.org/) | `3.12.3` | Runtime for audio, video, Whisper, `earshot`, `rea-video`, and cleanup tooling. |
| **uv** | [github.com/astral-sh/uv](https://github.com/astral-sh/uv) | `0.13.1` | Fast Python package, virtualenv, and CLI tool installer. |
| **Git** | [git-scm.com](https://git-scm.com/) | `2.43.0` | Version control (shallow `--depth 1` fetches/clones). |
| **GitHub CLI** | [cli.github.com](https://cli.github.com/) | `2.45.0` | GitHub repository inspection, releases, and automation. |
| **Rust / Cargo** | [rust-lang.org](https://www.rust-lang.org/) | `1.100.0` | Rust toolchain powering builds and `rust-anything` workflows. |
