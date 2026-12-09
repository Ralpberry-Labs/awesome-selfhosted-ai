# Awesome Selfhosted AI: Run ChatGPT-Style Chat, LLMs, Image Generation, Speech and RAG on Your Own Hardware

**Awesome Selfhosted AI** is a curated list of self-hostable, open AI software you can run on your own server, homelab, workstation or laptop: ChatGPT-style chat UIs, local LLM model servers, AI gateways, image generation, speech-to-text and text-to-speech, RAG and "chat with your documents" apps, AI agents, coding assistants, AI search engines, vector databases and LLM observability. It is for homelab fans, privacy-minded teams and developers who want AI without sending data to a third-party cloud.

Last reviewed: December 2026. Every project link was checked on the review date; archived and long-unmaintained projects were removed or listed separately.

## Table of contents

- [Quick start: private ChatGPT in two commands](#quick-start-private-chatgpt-in-two-commands)
- [Best picks](#best-picks)
- [Chat interfaces](#chat-interfaces)
- [Desktop apps for local AI](#desktop-apps-for-local-ai)
- [LLM model servers](#llm-model-servers)
- [AI gateways and proxies](#ai-gateways-and-proxies)
- [Image generation](#image-generation)
- [Speech-to-text](#speech-to-text)
- [Text-to-speech](#text-to-speech)
- [Voice agents](#voice-agents)
- [RAG and chat with your documents](#rag-and-chat-with-your-documents)
- [Low-code AI app and workflow builders](#low-code-ai-app-and-workflow-builders)
- [AI agents and research assistants](#ai-agents-and-research-assistants)
- [Coding assistants and agents](#coding-assistants-and-agents)
- [AI search engines](#ai-search-engines)
- [Document parsing and web scraping](#document-parsing-and-web-scraping)
- [Vector databases and search engines](#vector-databases-and-search-engines)
- [LLM observability and evaluation](#llm-observability-and-evaluation)
- [Everyday self-hosted apps with built-in AI](#everyday-self-hosted-apps-with-built-in-ai)
- [Hardware guide](#hardware-guide)
- [Example stacks](#example-stacks)
- [Security checklist](#security-checklist)
- [Archived or inactive projects](#archived-or-inactive-projects)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)
- [More free resources](#more-free-resources)

## How entries are chosen

- **Self-hostable**: you can run it on hardware you control, usually with Docker or a single binary.
- **Maintained**: commits in the last year and not archived.
- **License shown**: many AI projects use custom, "open core" or source-available licenses. The License column says what the repository states, so you can check before using it commercially. "Open core" means the main code uses the listed license while an enterprise folder has separate terms.

## Quick start: private ChatGPT in two commands

Run a local model server and a web UI with Docker. You need Docker and roughly 8 GB of free RAM for a small model.

```bash
# 1. Ollama: downloads and runs open-weight models, API on port 11434
docker run -d --name ollama -p 11434:11434 -v ollama:/root/.ollama ollama/ollama
docker exec -it ollama ollama pull <model-name>   # pick a small model from ollama.com/library

# 2. Open WebUI: ChatGPT-style interface on http://localhost:3000
docker run -d --name open-webui -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

On a Mac, install the native Ollama app instead of the Docker image so it can use the Apple GPU (Docker on macOS cannot).

## Best picks

| Goal | Pick | Why |
| --- | --- | --- |
| Private ChatGPT for a family or team | Open WebUI + Ollama | Polished UI, users and permissions, RAG, works with local and cloud models |
| Multi-provider chat for a company | LibreChat | Many providers, agents, strong auth options (OAuth, LDAP), MIT license |
| Local LLMs on one machine | Ollama | Easiest install and model management, OpenAI-compatible API |
| Maximum control and efficiency | llama.cpp (`llama-server`) | Runs everywhere, fine-grained settings, GGUF quantization |
| Serving many users on GPUs | vLLM | High throughput with continuous batching |
| One OpenAI-compatible endpoint for everything | LocalAI or LiteLLM | LocalAI runs models; LiteLLM routes to many backends with keys and budgets |
| Image generation workflows | ComfyUI | Supports new models first, node workflows, huge ecosystem |
| Simple image generation UI | InvokeAI | Clean canvas-based UI for artists |
| Transcription | whisper.cpp or Speaches | Fast local Whisper; Speaches gives an OpenAI-compatible speech API |
| Natural local voices | Kokoro-FastAPI or Piper | Kokoro for quality, Piper for very low resource use |
| Chat with your documents | AnythingLLM or RAGFlow | AnythingLLM is simplest; RAGFlow is stronger on complex documents |
| Build AI apps without much code | Dify or Langflow | Visual builders with RAG, agents and APIs |
| AI web search | SearXNG + Vane (formerly Perplexica) | Private metasearch plus an answer engine on top |
| Trace and evaluate LLM apps | Langfuse | Open core, self-hostable, tracing plus prompt management |

## Chat interfaces

Web UIs that give you a ChatGPT-style experience on top of local or hosted models.

| Project | What it does | License |
| --- | --- | --- |
| [Open WebUI](https://github.com/open-webui/open-webui) | Feature-rich chat UI for Ollama and OpenAI-compatible APIs: multi-user, RAG, web search, tools, voice | Custom (Open WebUI License, includes branding terms) |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | Multi-provider chat with agents, MCP, code interpreter, file chat and enterprise auth | MIT |
| [LobeHub](https://github.com/lobehub/lobehub) | Modern chat and agent workspace with plugins and many providers (formerly LobeChat) | Custom (LobeHub Community License) |
| [NextChat](https://github.com/ChatGPTNextWeb/NextChat) | Lightweight, fast chat client you can deploy as a web app | MIT |
| [Hugging Face Chat UI](https://github.com/huggingface/chat-ui) | The open source codebase behind HuggingChat | Apache-2.0 |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | All-in-one chat, document RAG and agents; desktop or Docker | MIT |
| [text-generation-webui](https://github.com/oobabooga/textgen) | Power-user web UI for local models with many backends and extensions | AGPL-3.0 |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Character and roleplay chat front end for local and hosted models | AGPL-3.0 |

Chat UIs compared:

| | Open WebUI | LibreChat | LobeHub | AnythingLLM |
| --- | --- | --- | --- | --- |
| Best for | Homelabs and teams on local models | Companies using many providers | Polished personal workspace | Chat with documents, minimal setup |
| Multi-user and roles | Yes | Yes | Yes | Yes (Docker version) |
| Built-in RAG | Yes | Yes | Yes | Core feature |
| MCP and tools | Yes | Yes | Yes | Yes (agents) |
| License | Custom | MIT | Custom | MIT |

## Desktop apps for local AI

| Project | What it does | License |
| --- | --- | --- |
| [Jan](https://github.com/janhq/jan) | Offline ChatGPT-style desktop app that runs models locally and can expose a local API | Apache-2.0 |
| [AnythingLLM Desktop](https://github.com/Mintplex-Labs/anything-llm) | Same app as above, packaged for Windows, macOS and Linux | MIT |
| [koboldcpp](https://github.com/LostRuins/koboldcpp) | Single-file llama.cpp-based runner with a web UI, popular for writing and roleplay | AGPL-3.0 |
| [llamafile](https://github.com/mozilla-ai/llamafile) | Package a model and runtime into one executable that runs on most operating systems | Apache-2.0 |

## LLM model servers

| Project | What it does | License |
| --- | --- | --- |
| [Ollama](https://github.com/ollama/ollama) | Pull and run open models with one command; REST and OpenAI-compatible API | MIT |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Efficient inference in C/C++ on CPU, Apple silicon, CUDA, ROCm and Vulkan; includes `llama-server` | MIT |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput GPU serving with PagedAttention and an OpenAI-compatible server | Apache-2.0 |
| [SGLang](https://github.com/sgl-project/sglang) | Fast GPU serving for LLMs and vision-language models | Apache-2.0 |
| [LocalAI](https://github.com/mudler/LocalAI) | Drop-in OpenAI-compatible API for text, images, audio and embeddings on consumer hardware | MIT |
| [Xinference](https://github.com/xorbitsai/inference) | Serve LLMs, embedding, image and audio models with one API, single node or cluster | Apache-2.0 |
| [GPUStack](https://github.com/gpustack/gpustack) | Manage a GPU cluster and deploy models across machines | Apache-2.0 |
| [exo](https://github.com/exo-explore/exo) | Split large models across several home devices (Macs, PCs) | Apache-2.0 |
| [llama-swap](https://github.com/mostlygeek/llama-swap) | Proxy that starts and swaps model servers on demand, so several models share one GPU | MIT |
| [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) | Fast serving for embedding and reranker models | Apache-2.0 |

Model servers compared:

| | Ollama | llama.cpp | vLLM | LocalAI |
| --- | --- | --- | --- | --- |
| Setup | One installer | Build or download a release | Python or Docker, NVIDIA/AMD GPU | Docker |
| Hardware | CPU, Apple, NVIDIA, AMD | Almost anything | Datacenter and consumer GPUs | CPU and GPU |
| Concurrency | Moderate | Moderate (parallel slots) | High | Moderate |
| Model format | GGUF (managed) | GGUF | Hugging Face formats | Many backends |
| Best for | Getting started | Tuning and edge devices | Many concurrent users | One API for many model types |

## AI gateways and proxies

| Project | What it does | License |
| --- | --- | --- |
| [LiteLLM](https://github.com/BerriAI/litellm) | Proxy with one OpenAI-format API for 100+ providers and local servers; keys, budgets, rate limits, fallbacks | MIT (open core) |
| [Portkey Gateway](https://github.com/Portkey-AI/gateway) | Fast AI gateway with routing, retries, caching and guardrails | MIT |

## Image generation

| Project | What it does | License |
| --- | --- | --- |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-based workflows for image, video and audio diffusion models | GPL-3.0 |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Professional creative UI with a unified canvas, layers and workflows | Apache-2.0 |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) | Friendly UI that uses ComfyUI as its backend | MIT |
| [Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | The classic Gradio UI for Stable Diffusion with a large extension ecosystem; updates have slowed | AGPL-3.0 |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | Very simple image generation focused on prompts; now in limited maintenance | GPL-3.0 |

## Speech-to-text

| Project | What it does | License |
| --- | --- | --- |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Fast Whisper inference in C/C++, including a small HTTP server | MIT |
| [Speaches](https://github.com/speaches-ai/speaches) | OpenAI-compatible server for speech-to-text and text-to-speech | MIT |

## Text-to-speech

| Project | What it does | License |
| --- | --- | --- |
| [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) | Docker server for the Kokoro TTS model with an OpenAI-compatible speech endpoint | Apache-2.0 |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | Fast, lightweight local TTS used by Home Assistant; runs on a Raspberry Pi | GPL-3.0 |
| [F5-TTS](https://github.com/SWivid/F5-TTS) | Voice cloning TTS from a short reference clip | MIT code (check model weight licenses) |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | Multilingual TTS and voice cloning | Custom (Fish Audio Community License) |

## Voice agents

| Project | What it does | License |
| --- | --- | --- |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Framework for real-time voice and multimodal agents; mix local and hosted STT, LLM and TTS | BSD-2-Clause |
| [LiveKit Agents](https://github.com/livekit/agents) | Build real-time voice agents on the self-hostable LiveKit media server | Apache-2.0 |
| [Home Assistant](https://github.com/home-assistant/core) | Home automation with a local voice assistant pipeline (wake word, speech-to-text, LLM, TTS) | Apache-2.0 |

## RAG and chat with your documents

| Project | What it does | License |
| --- | --- | --- |
| [RAGFlow](https://github.com/infiniflow/ragflow) | RAG engine with deep document understanding (tables, layouts) and agents | Apache-2.0 |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Workspaces of documents you can chat with, using local or cloud models | MIT |
| [Khoj](https://github.com/khoj-ai/khoj) | Personal AI "second brain" over your notes and documents, with web, desktop and Obsidian clients | AGPL-3.0 |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | API and UI for private question answering over documents | Apache-2.0 |
| [Quivr](https://github.com/The-Vibe-Company/quivr) | Opinionated RAG library and app | MIT |
| [mem0](https://github.com/mem0ai/mem0) | Self-hostable memory layer so assistants remember users across sessions | Apache-2.0 |

## Low-code AI app and workflow builders

| Project | What it does | License |
| --- | --- | --- |
| [Dify](https://github.com/langgenius/dify) | Visual platform for LLM apps: workflows, RAG, agents, prompt IDE and APIs | Modified Apache-2.0 (extra conditions) |
| [Langflow](https://github.com/langflow-ai/langflow) | Drag-and-drop builder for agents and RAG flows, deployable as APIs or MCP servers | MIT |
| [n8n](https://github.com/n8n-io/n8n) | Workflow automation with AI agent nodes and hundreds of integrations | Sustainable Use License (fair-code, not OSI open source) |

Builders compared:

| | Dify | Langflow | n8n |
| --- | --- | --- | --- |
| Focus | LLM apps and chatbots | Agent and RAG flows | Business automation with AI steps |
| Integrations | Model providers, tools | Python components | Hundreds of SaaS apps |
| Custom code | Code nodes, plugins | Full Python components | JavaScript and Python nodes |
| License | Modified Apache-2.0 | MIT | Sustainable Use License |

## AI agents and research assistants

| Project | What it does | License |
| --- | --- | --- |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Autonomous agent that researches the web or local documents and writes cited reports | Apache-2.0 |
| [browser-use](https://github.com/browser-use/browser-use) | Let LLM agents control a real browser | MIT |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Automate browser workflows with LLMs and computer vision | AGPL-3.0 |
| [LocalAGI](https://github.com/mudler/LocalAGI) | Self-hosted agent platform that pairs with LocalAI | MIT |

## Coding assistants and agents

| Project | What it does | License |
| --- | --- | --- |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Open software-engineering agent platform you can run on your own infrastructure | MIT |
| [opencode](https://github.com/anomalyco/opencode) | Open source coding agent for the terminal, works with many providers and local models | MIT |
| [Codex CLI](https://github.com/openai/codex) | OpenAI's open source terminal coding agent; can use local models through compatible providers | Apache-2.0 |
| [goose](https://github.com/aaif-goose/goose) | Extensible open source AI agent for development tasks, desktop and CLI | Apache-2.0 |
| [Continue](https://github.com/continuedev/continue) | Open source AI code assistant for VS Code and JetBrains, works with local models | Apache-2.0 |
| [Cline](https://github.com/cline/cline) | Autonomous coding agent in VS Code with your choice of model, including local ones | Apache-2.0 |
| [Tabby](https://github.com/TabbyML/tabby) | Self-hosted code completion server for teams | Apache-2.0 (open core) |
| [Aider](https://github.com/Aider-AI/aider) | AI pair programming in the terminal with Git integration | Apache-2.0 |
| [ProPR](https://github.com/integry/propr) | Runs coding agents in parallel with separate Docker containers and Git worktrees per task and turns labeled GitHub issues into reviewable pull requests | Apache-2.0 |

## AI search engines

| Project | What it does | License |
| --- | --- | --- |
| [SearXNG](https://github.com/searxng/searxng) | Private metasearch engine; also the usual web-search backend for self-hosted AI tools | AGPL-3.0 |
| [Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane) | AI answer engine with cited sources that uses SearXNG and local or hosted models | MIT |

## Document parsing and web scraping

| Project | What it does | License |
| --- | --- | --- |
| [Docling Serve](https://github.com/docling-project/docling-serve) | Run Docling as an API to convert PDFs and office files to Markdown or JSON | MIT |
| [Marker](https://github.com/datalab-to/marker) | High-accuracy PDF to Markdown conversion | Apache-2.0 code; model weights under a separate license with commercial limits |
| [MarkItDown](https://github.com/microsoft/markitdown) | Convert many file formats to Markdown for LLMs, with an MCP server | MIT |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Crawl websites into LLM-ready Markdown; Docker server available | Apache-2.0 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Scrape and crawl sites into clean Markdown or structured data; self-hostable | AGPL-3.0 |
| [Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) | Self-hosted PDF toolkit (OCR, merge, split, convert), handy before RAG ingestion | MIT (open core) |

## Vector databases and search engines

| Project | What it does | License |
| --- | --- | --- |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector database with rich filtering, written in Rust | Apache-2.0 |
| [Milvus](https://github.com/milvus-io/milvus) | Distributed vector database for very large collections | Apache-2.0 |
| [Weaviate](https://github.com/weaviate/weaviate) | Vector database with hybrid search and built-in vectorizer modules | BSD-3-Clause with some parts under the Weaviate License |
| [Chroma](https://github.com/chroma-core/chroma) | Simple embedding database, embedded or as a server | Apache-2.0 |
| [pgvector](https://github.com/pgvector/pgvector) | Vector similarity search inside PostgreSQL | PostgreSQL License |
| [Meilisearch](https://github.com/meilisearch/meilisearch) | Fast search engine with hybrid keyword and vector search | MIT core, enterprise parts under BSL |
| [Typesense](https://github.com/typesense/typesense) | Typo-tolerant search engine with vector and semantic search | GPL-3.0 |

## LLM observability and evaluation

| Project | What it does | License |
| --- | --- | --- |
| [Langfuse](https://github.com/langfuse/langfuse) | Tracing, prompt management, evaluations and cost tracking | MIT (open core) |
| [Opik](https://github.com/comet-ml/opik) | Tracing, evaluation and dashboards for LLM apps and agents | Apache-2.0 |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | OpenTelemetry-based tracing and evaluation, runs locally | Elastic License 2.0 |
| [Helicone](https://github.com/Helicone/helicone) | LLM observability via a proxy or SDK | Apache-2.0 |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Test prompts, compare models and red-team LLM apps from the CLI | MIT |

## Everyday self-hosted apps with built-in AI

Popular self-hosted apps whose AI features run locally or against your own model server.

| Project | AI feature | License |
| --- | --- | --- |
| [Immich](https://github.com/immich-app/immich) | Photo library with local face recognition and smart (CLIP) search | AGPL-3.0 |
| [PhotoPrism](https://github.com/photoprism/photoprism) | Photo app with local image classification and face recognition | AGPL-3.0 |
| [Frigate](https://github.com/blakeblackshear/frigate) | Network video recorder with real-time local object detection | MIT |
| [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | Document archive with OCR and automatic tagging | GPL-3.0 |
| [paperless-gpt](https://github.com/icereed/paperless-gpt) | Adds LLM-powered titles, tags and OCR to Paperless-ngx, with local model support | MIT |
| [Karakeep](https://github.com/karakeep-app/karakeep) | Bookmark manager with AI tagging and summaries via Ollama or hosted models | AGPL-3.0 |
| [Linkwarden](https://github.com/linkwarden/linkwarden) | Collaborative bookmark archive with optional AI tagging | AGPL-3.0 |
| [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) | Self-hosted machine translation API, built on Argos Translate | AGPL-3.0 |
| [Label Studio](https://github.com/HumanSignal/label-studio) | Data labeling for building your own AI datasets | Apache-2.0 |

## Hardware guide

Rough starting points for running quantized (4-bit) open-weight LLMs. Real needs depend on the model, quantization, context length and how many users you serve.

| Hardware | What runs comfortably |
| --- | --- |
| 8 GB RAM laptop, no GPU | Small models (around 1B to 4B parameters) for basic chat and summarization; slow but usable |
| 16 GB RAM, or a GPU with 8 GB VRAM | 7B to 8B models at good speed; Whisper small or medium; SDXL-class image models on the GPU |
| 32 GB unified memory (Apple silicon) or 12 to 16 GB VRAM | 12B to 14B models, larger contexts, faster image generation |
| 64 GB+ unified memory, or 24 GB VRAM | 27B to 32B models, or 70B-class models with heavy quantization or partial offloading |
| Multiple GPUs or 128 GB+ unified memory | 70B-class models at higher quality, mixture-of-experts models, many concurrent users with vLLM |

Rules of thumb:

- Memory needed for weights is about `parameters × bits ÷ 8`: a 7B model at 4-bit needs roughly 4 GB, plus extra for the context (KV cache).
- Memory bandwidth decides generation speed more than raw compute; GPUs and Apple silicon are much faster than CPU RAM.
- For many users, one GPU with vLLM beats several hobby setups; for one user, Ollama or llama.cpp is simpler.
- Speech-to-text and embeddings are light; image and video generation want a recent GPU.

## Example stacks

| Use case | Stack |
| --- | --- |
| Family or small-team private ChatGPT | Ollama + Open WebUI + SearXNG for web search |
| Company assistant with SSO and many providers | LibreChat + LiteLLM (keys, budgets) + Langfuse |
| Chat with company documents | Docling Serve + Qdrant + RAGFlow or AnythingLLM + a vLLM model server |
| Local voice assistant | Home Assistant + whisper.cpp or Speaches + Piper or Kokoro-FastAPI + Ollama |
| Image studio | ComfyUI on a GPU box, InvokeAI for less technical users |
| AI-organized home server | Immich + Paperless-ngx with paperless-gpt + Karakeep, all pointed at one Ollama |
| Developer workstation | Ollama or llama.cpp + Continue or Cline in the editor + opencode in the terminal |

## Security checklist

Self-hosting moves responsibility to you. Before exposing anything beyond localhost:

- **Never expose model servers directly to the internet.** Ollama, llama.cpp and vLLM APIs usually have no authentication by default. Bind them to `127.0.0.1` or a private network.
- **Put a reverse proxy with TLS and authentication** (or a VPN such as WireGuard or Tailscale) in front of web UIs.
- **Turn off open sign-up** in chat UIs after creating your accounts, and use admin approval for new users.
- **Keep containers updated.** AI tools move fast and fix security issues often; pin versions and update deliberately.
- **Treat agents as untrusted code runners.** Run coding and browser agents in containers or VMs without access to secrets, and review what they can reach.
- **Watch for prompt injection** when agents read web pages, emails or documents; limit what tools they can call.
- **Back up volumes** (chat history, vector databases, uploaded files) like any other database.
- **Check licenses** before offering a service to customers: several projects here use custom, fair-code, AGPL or source-available licenses.

## Archived or inactive projects

Older lists still recommend these. As of December 2026 they are archived on GitHub or have not been updated for a long time:

| Project | Status | Consider instead |
| --- | --- | --- |
| [Text Generation Inference](https://github.com/huggingface/text-generation-inference) | Archived | vLLM, SGLang |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Archived | Langflow, Dify |
| [Piper (rhasspy)](https://github.com/rhasspy/piper) | Archived; development moved | [Piper (OHF-Voice)](https://github.com/OHF-Voice/piper1-gpl) |
| [Verba](https://github.com/weaviate/Verba) | Archived | AnythingLLM, RAGFlow |
| [h2oGPT](https://github.com/h2oai/h2ogpt) | Archived | PrivateGPT, AnythingLLM |
| [Coqui TTS](https://github.com/coqui-ai/TTS) | Inactive since 2024 | [Idiap's maintained fork](https://github.com/idiap/coqui-ai-TTS), Kokoro, Piper |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | No updates since mid-2025 | Jan, Ollama |

## FAQ

**Can I run a ChatGPT alternative completely offline?**
Yes. Ollama or llama.cpp with Open WebUI, Jan or AnythingLLM runs fully offline once the model files are downloaded. Quality depends on the model size your hardware can handle.

**Is a self-hosted LLM as good as ChatGPT or Claude?**
The best open-weight models are strong, but the largest ones need serious hardware. Models that fit on a laptop are good for drafting, summarizing, coding help and RAG, and weaker on hard reasoning. Many people self-host for privacy and use a hosted model for the hardest tasks.

**What is the easiest way to self-host AI?**
Install Ollama, pull a small model, and add Open WebUI with Docker (see the [quick start](#quick-start-private-chatgpt-in-two-commands)). On a desktop, Jan or AnythingLLM Desktop are even simpler.

**Do I need a GPU?**
Not to start. Small models run on a CPU, and Apple silicon Macs run medium models well. A GPU makes larger models, image generation and multiple users practical.

**Ollama or llama.cpp?**
Ollama is easier: it manages downloads, model templates and a background service. llama.cpp gives more control and sometimes newer features first. Ollama is a good default; switch when you need a specific llama.cpp option.

**How do I give my local AI web search?**
Run SearXNG and connect it to Open WebUI, Vane or your agent framework. It aggregates results from many engines without an API key.

**Is self-hosting cheaper than using an API?**
For light personal use, hosted APIs are usually cheaper than buying hardware. Self-hosting pays off when you already own the hardware, have steady high usage, or must keep data in-house.

**Are these projects free for commercial use?**
Many are (MIT, Apache-2.0), but check the License column: Open WebUI and LobeHub use custom licenses, Dify has extra conditions, n8n uses a fair-code license, Phoenix uses the Elastic License, and AGPL projects require sharing source if you offer them as a network service with modifications. Model weights have their own licenses too.

## Where to go next

- Browse models in the [Ollama library](https://ollama.com/library) and on [Hugging Face](https://huggingface.co/models).
- Read the [Open WebUI documentation](https://docs.openwebui.com/) for multi-user setup, RAG and web search.
- Learn GGUF quantization types in the [llama.cpp repository](https://github.com/ggml-org/llama.cpp).
- Plan a GPU server with the [vLLM documentation](https://docs.vllm.ai/).
- Explore community workflows on the [ComfyUI documentation site](https://docs.comfy.org/).
- Secure remote access with [Tailscale](https://tailscale.com/kb) or [WireGuard](https://www.wireguard.com/quickstart/).

## Contributing

PRs are welcome. To add a project:

- It must be self-hostable, related to AI, actively maintained and not archived.
- Write a short, factual description in your own words and state the license as the repository declares it.
- Put it in the right section, or propose a new one.
- Keep entries accurate; move projects that stop being maintained to [Archived or inactive](#archived-or-inactive-projects).

## License

Content is licensed under [CC BY 4.0](LICENSE).

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
