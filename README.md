<div align="center">

# Awesome Free AI

**A curated list of free & open-source AI tools, models, APIs and learning resources for developers.**
No paywalls. No fluff. Only things you can actually use today.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

Most "AI tool" lists are bloated with paid products and dead links. This one focuses on **free and open-source** software you can run, self-host, or call through a free tier — chat UIs, coding agents, runtimes, image/audio models, vector databases and more. Every entry links to the real project. Star counts are approximate and there to signal maturity, not a ranking.

## How to use this list

1. Jump to a category from the contents below, or use your browser's find (`Ctrl+F`) to search for a tool by name.
2. Every entry links to the upstream project, so you install and run it from its own README.
3. Star counts are a rough popularity signal, not a ranking — check the licence and last release before you depend on something.

There is nothing to build here: this repo is a curated Markdown list. To read it locally, clone the repo and open `README.md`; to suggest an addition, open a pull request with one entry in the matching category.

## Contents

- [💬 Chat Assistants](#chat-assistants)
- [🧑💻 Coding Assistants](#coding-assistants)
- [⚙️ Local Inference and Runtimes](#local-inference-and-runtimes)
- [🤖 Agents and Automation](#agents-and-automation)
- [🧩 Frameworks and SDKs](#frameworks-and-sdks)
- [🎨 Image Generation](#image-generation)
- [🔊 Audio and Speech](#audio-and-speech)
- [🎬 Video](#video)
- [🗄️ RAG and Vector Databases](#rag-and-vector-databases)
- [📚 Learning Resources](#learning-resources)
- [🔌 Free AI APIs and Platforms](#free-ai-apis-and-platforms)
- [Contributing](#contributing)
- [License](#license)

## Chat Assistants

- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** `⭐ 156k` — Feature-rich, self-hosted web UI that works with Ollama and any OpenAI-compatible API.
- **[ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)** `⭐ 89k` — Zero-config chat client for web and desktop with support for 100+ models.
- **[lobehub/lobehub](https://github.com/lobehub/lobehub)** `⭐ 83k` — Agent-centric workspace with a polished UI for chatting, plugins and teams of agents.
- **[mudler/LocalAI](https://github.com/mudler/LocalAI)** `⭐ 50k` — Drop-in, self-hosted OpenAI replacement: run LLMs, vision, voice and image models on any hardware.
- **[oobabooga/textgen](https://github.com/oobabooga/textgen)** `⭐ 48k` — Desktop app for local LLMs with text, vision, tool-calling and an OpenAI-compatible API.
- **[janhq/jan](https://github.com/janhq/jan)** `⭐ 45k` — Offline, open-source ChatGPT alternative that runs entirely on your machine.
- **[huggingface/chat-ui](https://github.com/huggingface/chat-ui)** `⭐ 11k` — The open-source chat interface that powers HuggingChat.

## Coding Assistants

- **[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)** `⭐ 91k` — Agentic developer environment that can write, run and debug code.
- **[cline/cline](https://github.com/cline/cline)** `⭐ 70k` — Autonomous coding agent available as an SDK, IDE extension or CLI.
- **[AntonOsika/gpt-engineer](https://github.com/AntonOsika/gpt-engineer)** `⭐ 55k` — CLI to experiment with code generation straight from a prompt.
- **[Aider-AI/aider](https://github.com/Aider-AI/aider)** `⭐ 50k` — AI pair programming in your terminal that edits your repo directly.
- **[continuedev/continue](https://github.com/continuedev/continue)** `⭐ 36k` — Open-source coding agent you can plug into your editor.
- **[voideditor/void](https://github.com/voideditor/void)** `⭐ 29k` — Open-source AI-native code editor (a Cursor alternative).

## Local Inference and Runtimes

- **[ollama/ollama](https://github.com/ollama/ollama)** `⭐ 184k` — One-command local runtime for Llama, DeepSeek, Qwen, Gemma and many more models.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** `⭐ 131k` — LLM inference in pure C/C++ with almost no dependencies.
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** `⭐ 94k` — High-throughput, memory-efficient serving engine for LLMs.
- **[mozilla-ai/llamafile](https://github.com/mozilla-ai/llamafile)** `⭐ 26k` — Distribute and run LLMs with a single executable file.

## Agents and Automation

- **[n8n-io/n8n](https://github.com/n8n-io/n8n)** `⭐ 208k` — Fair-code workflow automation with native AI capabilities and 400+ integrations.
- **[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)** `⭐ 188k` — Platform for building and running autonomous AI agents.
- **[langgenius/dify](https://github.com/langgenius/dify)** `⭐ 159k` — Build agentic workflows and RAG pipelines on one collaborative workspace.
- **[FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT)** `⭐ 71k` — Multi-agent framework that assigns agents roles to build software.
- **[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)** `⭐ 60k` — Framework for orchestrating role-playing, collaborative AI agents.
- **[FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise)** `⭐ 56k` — Drag-and-drop UI to build AI agents and LLM flows.

## Frameworks and SDKs

- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** `⭐ 148k` — The agent engineering platform for composing LLM-powered applications.
- **[microsoft/autogen](https://github.com/microsoft/autogen)** `⭐ 61k` — Programming framework for building agentic AI systems.
- **[BerriAI/litellm](https://github.com/BerriAI/litellm)** `⭐ 61k` — Fast AI gateway: call 100+ LLM APIs in OpenAI format with cost tracking and guardrails.
- **[run-llama/llama_index](https://github.com/run-llama/llama_index)** `⭐ 53k` — Document processing and data framework for LLM applications.
- **[openai/openai-python](https://github.com/openai/openai-python)** `⭐ 32k` — Official Python library for the OpenAI API.
- **[vercel/ai](https://github.com/vercel/ai)** `⭐ 27k` — Free open-source toolkit for building AI apps and agents in TypeScript.
- **[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)** `⭐ 26k` — Test prompts, agents and RAGs; red-team and compare models with CI/CD integration.

## Image Generation

- **[AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)** `⭐ 165k` — The classic, extensible Stable Diffusion web interface.
- **[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)** `⭐ 138k` — Node/graph-based GUI and backend for diffusion models — the fastest local engine.
- **[lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus)** `⭐ 54k` — Simplified, prompt-focused interface for offline image generation.
- **[huggingface/diffusers](https://github.com/huggingface/diffusers)** `⭐ 35k` — State-of-the-art diffusion models for image, video and audio in PyTorch.
- **[invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI)** `⭐ 29k` — Creative engine and pro-grade WebUI for Stable Diffusion models.
- **[FreeImageAI](https://freeimageai.org)** — Free AI image generator, no signup required, no watermark.

## Audio and Speech

- **[openai/whisper](https://github.com/openai/whisper)** `⭐ 111k` — Robust multilingual speech recognition and translation.
- **[coqui-ai/TTS](https://github.com/coqui-ai/TTS)** `⭐ 46k` — Deep-learning toolkit for text-to-speech, battle-tested in production.
- **[RVC-Project/Retrieval-based-Voice-Conversion-WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)** `⭐ 39k` — Train a voice-conversion model with under 10 minutes of audio.
- **[SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper)** `⭐ 26k` — Reimplementation of Whisper with CTranslate2 — up to 4x faster.
- **[rhasspy/piper](https://github.com/rhasspy/piper)** `⭐ 11k` — Fast, local neural text-to-speech system.

## Video

- **[hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)** `⭐ 97k` — Real-time face swap and one-click video deepfake from a single image.

## RAG and Vector Databases

- **[milvus-io/milvus](https://github.com/milvus-io/milvus)** `⭐ 46k` — Cloud-native vector database for scalable ANN search.
- **[facebookresearch/faiss](https://github.com/facebookresearch/faiss)** `⭐ 41k` — Library for efficient similarity search and clustering of dense vectors.
- **[qdrant/qdrant](https://github.com/qdrant/qdrant)** `⭐ 35k` — High-performance vector database and search engine.
- **[chroma-core/chroma](https://github.com/chroma-core/chroma)** `⭐ 30k` — Embedding database and search infrastructure for AI.
- **[pgvector/pgvector](https://github.com/pgvector/pgvector)** `⭐ 23k` — Open-source vector similarity search for Postgres.
- **[weaviate/weaviate](https://github.com/weaviate/weaviate)** `⭐ 17k` — Cloud-native vector database with keyword and vector search.

## Learning Resources

- **[f/prompts.chat](https://github.com/f/prompts.chat)** `⭐ 173k` — Community-driven collection of prompts (f.k.a. Awesome ChatGPT Prompts).
- **[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)** `⭐ 121k` — 21 lessons to start building generative AI applications.
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** `⭐ 107k` — Implement a ChatGPT-like LLM in PyTorch, step by step.
- **[mlabonne/llm-course](https://github.com/mlabonne/llm-course)** `⭐ 84k` — Roadmap and Colab notebooks to get into LLMs.
- **[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** `⭐ 79k` — Guides, papers and notebooks for prompt engineering, RAG and agents.
- **[karpathy/nanoGPT](https://github.com/karpathy/nanoGPT)** `⭐ 64k` — The simplest, fastest repo for training or finetuning GPT models.
- **[eugeneyan/applied-ml](https://github.com/eugeneyan/applied-ml)** `⭐ 31k` — Papers and blogs on ML in production from real companies.

## Free AI APIs and Platforms

Hosted services with a **free tier** or **free and open models** — great for prototyping without a bill.

- **[Groq](https://groq.com)** — Ultra-fast inference on open models with a generous free tier.
- **[OpenRouter](https://openrouter.ai)** — One API for hundreds of models, many of them free.
- **[Hugging Face](https://huggingface.co)** — Models, datasets, Spaces and a free Inference API.
- **[Google AI Studio](https://ai.google.dev)** — Free access to Gemini models and an API key in a click.
- **[Together AI](https://www.together.ai)** — Open-model inference with a free starter tier.
- **[Cohere](https://cohere.com)** — Free trial tier for chat, embeddings and rerank.
- **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)** — Run models at the edge with a free daily allowance.
- **[Replicate](https://replicate.com)** — Run thousands of community models through a simple API.
- **[fal.ai](https://fal.ai)** — Fast inference for image, video and audio models.
- **[Mistral](https://mistral.ai)** — Open-weight models with a free API tier.
- **[healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)** `⭐ 1` — Zero-auth Remote MCP (`https://healthvietnam.com/mcp`), OpenAPI 3.1 medical search API, 16 core browser-private clinical calculators, 5 `SKILL.md` skills, and 15-language health directory with no signup or API key.

## Contributing

Contributions are what keep a list like this alive. Please read the [contributing guidelines](CONTRIBUTING.md) before opening a pull request.

- Suggest a tool: open an issue or PR with a link and one-line description.
- Remove a dead or now-paid entry: same deal.
- Keep entries **free or open-source** and **actively maintained**.

## License

[MIT](LICENSE) © 2026 Faizan — free to use, share and remix.
