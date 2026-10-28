# 📸 Visual Tour by Modules

**[🇬🇧 English](Visual-Tour.md)** &nbsp;·&nbsp; **[🇪🇸 Español](Visual-Tour.es.md)**

Every module of **Splash Monitor** is designed and optimized for a native Apple Silicon macOS experience.

## 1. 🕹️ Server Controls & Agent Launchers (with Claude Cowork & DeepSeek Harness)

<img src="screenshots/module-server.png" width="850" alt="Server Controls and Code Agent Launchers" />

<b>Server Control Module:</b> Start and stop the Splash server with one click, hot-swap models without restarting, configure custom ports, GDN recurrent state format in BF16 (-50% RAM), reasoning token budget, persistent SSD prefix cache, and launch autonomous coding agents: <b>Claude Cowork</b> (native AppKit launch with model aliases to prevent 404 errors), <b>Claude Code CLI</b>, <b>OpenCode</b>, <b>Codex</b>, <b>Hermes</b>, <b>Pi Agent</b>, and <b>DeepSeek Harness (`dsh`)</b>.

## 2. 📊 Real-Time Token & Metal Performance Dashboard

<img src="screenshots/module-dashboard.png" width="850" alt="Real-Time Token & Metal Performance Dashboard" />

<b>Real-Time Performance Module:</b> Live token generation speed telemetry (DECODE and PREFILL in tok/s), KV Cache hit ratio and token reuse, token deduplication metrics, DFlash 2 speculative decoding acceptance rates, TTFT/ITL latencies, and Apple Silicon Metal unified memory usage (M3/M4/M5).

## 3. 🔌 Connected Applications & Active TCP Clients

<img src="screenshots/module-connectedApps.png" width="850" alt="Connected Applications and Active Clients" />

<b>Connected Clients Module:</b> Automatic inspection of active TCP sockets against the inference port, recognizing clients such as <b>Claude Desktop / Cowork</b>, <b>DeepSeek Harness</b>, Cursor IDE, VS Code, and Chatbots with their native macOS application icons and stream state.

## 4. 📖 Client Connection Guide & Local Gateway

<img src="screenshots/module-connectedApps-guide.png" width="850" alt="Client Connection Guide" />

<b>Connection Guide Module:</b> Quick setup instructions and one-click copyable configuration snippets for Claude Desktop, Cursor IDE, VS Code (Cline/Continue), Chatbox, and Python scripts (OpenAI SDK / LangChain).

## 5. 📦 Hugging Face Model Manager & Download Telemetry

<img src="screenshots/module-models.png" width="850" alt="Hugging Face Local Model Manager" />

<b>Model Management Module:</b> Disk footprint inspection for local models, hot-swap deployment, and Hugging Face catalog exploration with support for official NVIDIA quantized models (NVFP4 / FP8), GGUF variants, assisted guidance for protected repositories (403 Gated Models), and `--language-only` mode for Coder/text models.

<img src="screenshots/module-modelDownload.png" width="850" alt="Live Download Telemetry" />

<b>Real-Time Download Telemetry:</b> Live transfer speed measurement in MB/s (`⚡️ 34.8 MB/s`), continuous progress bar, exact GB downloaded counter vs expected total, and phase detection (DFlash2 speculative accelerator, model weights, and Splash engine assembly).

## 6. 🧪 Model Testing & Diagnostics Lab

<img src="screenshots/module-modelTesting.png" width="850" alt="Model Testing & Diagnostics Lab" />

<b>Model Testing Module:</b> Complete one-click verification suite with Smoke Testing (server health, Metal engine readiness, Jinja templates, OpenAI Chat, Anthropic Messages, and Tool Calling/JSON validation), Metal speed benchmarking with KV Cache speedup factor calculation, and an interactive local inference Playground.

## 7. ⚙️ System Preferences & Settings

<img src="screenshots/module-settings.png" width="850" alt="System Preferences and Settings" />

<b>Settings Module:</b> Language selector (Dominican Spanish 🇩🇴 / English 🇬🇧 / macOS auto-sync), customizable macOS menu bar item display modes, and background polling interval controls.

## 8. ℹ️ About Splash Monitor

<img src="screenshots/module-about.png" width="850" alt="About Splash Monitor" />

<b>About Module:</b> Version information, native Swift 6 and Metal architecture details, MIT open-source license, and project credits.
