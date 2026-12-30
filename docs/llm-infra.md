![LLM-інфра — 37 проєктів](../assets/readme/window-llm-infra.svg)

# LLM-інфраструктура, гейтвеї та проксі

Шар під агентами: сервери інференсу, маршрутизатори моделей, проксі для економії токенів і локальні голосові моделі. Це те, що визначає вартість і швидкість усього, що вище. Форки тут — переважно про незалежність від одного провайдера: гейтвеї на 200+ моделей, локальний STT/TTS, обхід rate limit.

| Проєкт | Оригінал | ★ | Мова | Що це |
| --- | --- | --: | --- | --- |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) 🔗 | — | 99 889 | Python | A high-throughput and memory-efficient inference and serving engine for LLMs |
| [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) 🔗 | — | 97 900 | TypeScript | ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token… |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) 🔗 | — | 91 807 | Rust | CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) 🔗 | — | 85 824 | Python | Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more. |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) 🔗 | — | 82 862 | Python | Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now… |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) 🔗 | — | 82 794 | Python | Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.… |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) 🔗 | — | 71 781 | C++ | Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware. |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) 🔗 | — | 70 674 | TypeScript | 10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart… **— автори прямо пишуть: лише для особистих експериментів — умови провайдерів діють і через проксі** |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) 🔗 | — | 61 534 | Go | Wrap Antigravity, ChatGPT Codex, Claude Code, Grok Build, Muse Code, Devin as an OpenAI/Gemini/Claude/Codex compatible API service, allowing you to enjoy the free… |
| [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice) 🔗 | — | 57 976 | Python | Open-Source Frontier Voice AI |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) 🔗⚠️ | — | 50 443 | Python | Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more |
| [exo-explore/exo](https://github.com/exo-explore/exo) 🔗 | — | 49 008 | Python | Run frontier AI locally. **— локальний запуск frontier-моделей; без тем правила не бачать** |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) 🔗 | — | 42 147 | Rust | Hundreds of models & providers. One command to find what runs on your hardware. **— підбирає локальні LLM під залізо; тема skill збиває в skill-паки** |
| [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) 🔗 | — | 36 586 | Python | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router that… |
| [lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) 🔗 | — | 35 962 | Rust | Professional Antigravity Account Manager & Switcher. One-click seamless account switching for Antigravity Tools. Built with Tauri v2 + React (Rust).专业的 Antigravity… **— не просто перемикач акаунтів: під капотом проксі-шлюз диспетчеризації запитів до AI-провайдерів** |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) 🔗 | — | 26 181 | Rust | Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or… |
| [k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice) 🔗 | — | 18 926 | Python | High-Quality Voice Cloning TTS for 600+ Languages **— українська серед 600+ мов; zero-shot клонування голосу локально, без хмари** |
| [FreeToken](https://github.com/AZANIR/FreeToken) | [FlashML-org/FreeToken](https://github.com/FlashML-org/FreeToken) | 18 159 | Python | FreeToken brings datacenter-scale model serving to your desktop. Run massive models locally, fast and efficiently. |
| [altic-dev/FluidVoice](https://github.com/altic-dev/FluidVoice) 🔗 | — | 13 911 | Swift | Fastest and only macOS Dictation app with most accurate on-device STT and custom trained AI cleanup model. Windows, iOS, Android, Linux - Beta ready! A local Wispr… |
| [FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c) 🔗 | — | 13 787 | C | A 2.78-trillion-parameter Kimi K3 running inference on a single CPU in 8.24 GB of RAM. Portable C99: no BLAS, no framework, no GPU. |
| [supertone-oss-archive/supertonic](https://github.com/supertone-oss-archive/supertonic) 🔗⚠️ | — | 13 752 | Swift | Lightning-Fast, On-Device, Multilingual TTS — running natively via ONNX. |
| [arman-bd/guppylm](https://github.com/arman-bd/guppylm) 🔗 | — | 4 162 | Python | A ~9M parameter LLM that talks like a small fish. **— ~9M LLM; слово LLM у описі тягне в агентів** |
| [superlinked/sie](https://github.com/superlinked/sie) 🔗 | — | 3 615 | Python | Open-source inference server and production cluster for all the models your agent needs. |
| [sfumato-ai/tela](https://github.com/sfumato-ai/tela) 🔗 | — | 3 421 | C++ | Bare-metal C++20/CUDA inference engine for MiniMax-H3 — +81% faster than ComfyUI, 3 GB VRAM streaming, native 4–16 MP stills, FL2VA & decoder-free pi-H3 1.5 |
| [automazeio/vibeproxy](https://github.com/automazeio/vibeproxy) 🔗 | — | 3 414 | Swift | Native macOS menu bar app to use your Claude Code & ChatGPT subscriptions with AI coding tools - no API keys needed |
| [liaohch3/claude-tap](https://github.com/liaohch3/claude-tap) 🔗 | — | 3 402 | Python | Intercept and inspect Coding Agent API traffic from Claude Code, Codex CLI, Gemini CLI, Cursor CLI, OpenCode, Kimi/Kimi Code, Pi, and Hermes in a local trace viewer. |
| [TheTom/llama-cpp-turboquant](https://github.com/TheTom/llama-cpp-turboquant) 🔗 | — | 2 462 | C++ | LLM inference in C/C++ **— форк llama.cpp з TurboQuant KV-cache** |
| [techjarves/Portable-Local-Studio](https://github.com/techjarves/Portable-Local-Studio) 🔗 | — | 2 270 | JavaScript | Portable local AI studio for Windows, Linux, and macOS. Zero-setup GUI for Image Generation, GGUF LLMs, Text to Speech & Speech to Text |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) 🔗 | — | 2 105 | Python | A 326M-parameter decoder-only Transformer trained from scratch on 6.4B tokens using a single RTX 3060 Ti. Includes the full pretraining, SFT, and inference pipeline. **— 326M Transformer з нуля: pretrain/SFT/inference; без тем правила не бачать** |
| [jasonxu114514/opencode2api](https://github.com/jasonxu114514/opencode2api) 🔗 | — | 1 592 | Go | A Go-based OpenCode Zen / Zen Go API proxy with OpenAI & Anthropic API compatibility, key/proxy pooling, automatic routing, and WebUI. |
| [elidickinson/pi-claude-bridge](https://github.com/elidickinson/pi-claude-bridge) 🔗 | — | 931 | JavaScript | Claude Code inference provider for Pi. Allows the use of Claude Code of Pro/Max subscriptions from pi.dev. |
| [nyosegawa/irodori-cpu](https://github.com/nyosegawa/irodori-cpu) 🔗 | — | 455 | C++ | CPU だけで動く Irodori-TTS 向けの高速ランタイム。Muse でも使えます / A fast CPU-only runtime for Irodori-TTS v5 that works on Muse |
| [smixs/iva-agent](https://github.com/smixs/iva-agent) 🔗 | — | 331 | TypeScript | AI assistant in Telegram that remembers everything and helps you run your life. Self-hosted in one command. |
| [simeronAI/marlin](https://github.com/simeronAI/marlin) 🔗 | — | 327 | Python | Marlin: Parameter-free recurrent KV memory for looped language models (arXiv:2612.39723) **— рекурентна KV-пам'ять для looped LM; слово memory тягне в пам'ять агента** |
| [inclusionAI/LLaDA3.0-Live](https://github.com/inclusionAI/LLaDA3.0-Live) 🔗 | — | 163 | Python | — **— дифузійна LLM LLaDA Live; без опису правила чіпляються за ai в імені організації** |
| [cneuralnetwork/smol-kimi-k3](https://github.com/cneuralnetwork/smol-kimi-k3) 🔗 | — | 102 | Python | A 49M-parameter Kimi K3-inspired language model trainable on one 8GB GPU **— маленька Kimi K3 для тренування на одній 8GB GPU; без тем правила нічого не бачать** |
| [IMvision12/ZeroModels](https://github.com/IMvision12/ZeroModels) 📋🔗 | — | 55 | Python | ZeroModels: Open-source Keras 3 collection of pretrained models across Vision, LLM, VLM, Depth, Speech, and more **— колекція pretrained Keras-моделей; llm у описі тягне в агентів** |

---

**Інші теки** · [Архів](archive.md) · [Безпека](security.md) · [QA](qa.md) · [Skills](skills.md) · [Пам'ять](memory.md) · [Медіа](media.md) · [Агенти](agents.md) · [DevOps](devops.md) · [Ресурси](resources.md) · [Веб](web.md)

[← На робочий стіл](../README.md)
