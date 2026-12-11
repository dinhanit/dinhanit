<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:7B2FFF,100:FF2CDF&height=220&section=header&text=Ngo%20Dinh%20An&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%7C%20Technical%20Lead&descAlignY=57&animation=fadeIn)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=2800&pause=900&color=7B2FFF&center=true&vCenter=true&width=760&lines=Designing+multi-agent+AI+platforms;A2A+%E2%80%A2+MCP+%E2%80%A2+LiteLLM+%E2%80%A2+LangGraph;Document+AI+%E2%80%A2+RAG+%E2%80%A2+Text-to-SQL;Computer+Vision+from+pixels+to+production;Leading+teams+to+turn+ideas+into+impact)](https://git.io/typing-svg)

[![Profile views](https://komarev.com/ghpvc/?username=dinhanit&label=PROFILE+VIEWS&color=7B2FFF&style=for-the-badge)](https://github.com/dinhanit)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dinhanit/)
[![Email](https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ngodinhan2k3@gmail.com)
![Experience](https://img.shields.io/badge/💼_Experience-2.5%2B_years-22D3EE?style=for-the-badge)

</div>

## 👨‍💻 About me

I'm an **AI Engineer & Technical Lead at FPT Software** with **2.5+ years of hands-on experience** in AI engineering (since April 2024). I design and ship **agentic AI platforms** — taking ideas from a whiteboard sketch to multi-service systems running in production, with the evaluation, observability and documentation that keep them maintainable.

```yaml
role:        AI Engineer · Technical Lead @ FPT Software
experience:  2.5+ years (since April 2024)
focus:       [Multi-agent systems, Document AI, RAG, Text-to-SQL, Computer Vision]
protocols:   [A2A, MCP, OpenAI-compatible gateways]
clouds:      [AWS, Azure, Google Cloud (Vertex AI)]
principles:  [Spec-first design, ADRs for every big decision, evals before "done"]
currently:   Building a shared AI core where every model, agent and tool goes through one gateway
```

- 🧠 **Agentic systems** — orchestrator/sub-agent architectures on LangGraph & Deep Agents, exposed over **A2A** and wired to tools through **MCP**
- 📄 **Document AI** — OCR/layout parsing, schema-driven extraction with citations, classification, review loops and vector matching
- 🔎 **RAG & analytics** — ingestion pipelines, pgvector knowledge bases, and text-to-SQL on top of a curated OLAP layer
- 👁️ **Computer Vision** — detection, tracking and action understanding from video, from research notebooks to APIs
- 🤝 **Leadership** — turning customer requirements into specs, mentoring engineers, and owning delivery end to end

## 🚀 Featured work

> Most of my production work is private or under client NDA, so the summaries below describe the architecture and my role rather than linking to source.

<table>
<tr>
<td width="50%" valign="top">

### 🧩 AI System — shared AI core
A platform for building and running many AI apps on one core. **LiteLLM is the single gateway** to models, agents (A2A) and tools (MCP); agents run in an A2A server with per-agent keys; domain MCP services own documents and knowledge.

**Apps on the core:** English-learning app with contextual AI lookup · batch document extraction with citations & XLSX export · Messenger customer-care bot with human hand-off · HR analytics assistant (text-to-SQL)

`LiteLLM` `A2A` `MCP` `PostgreSQL/pgvector` `MinIO` `Redis` `MinerU` `uv workspace`

<sub>🏗️ Architect & main contributor · 1,200+ commits · design captured in ADRs</sub>

</td>
<td width="50%" valign="top">

### 📄 Document Agents — enterprise document processing
A multi-agent system that takes PDFs, Office files, images and emails, picks a **YAML-defined use case**, then orchestrates specialised agents: **normalizer** (Docling OCR/layout) → **extraction** (JSON Schema) → **classify** → **summary** → **reviewer** → **matching** (pgvector).

Adding a new document type = adding one YAML file. Split into independently deployable per-agent repos with a shared kit.

`Deep Agents` `A2A` `Docling` `JSON Schema` `pgvector` `Docker`

<sub>🏗️ Designer & builder</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛠️ Harness Agent — A2A agent template
A coding agent built on Deep Agents and served over **A2A**, with a terminal CLI, a **Docker sandbox** and approve-before-change by default. Used as the template for new agents: config-driven agent cards, pluggable skills, local tools and MCP servers.

`Deep Agents` `a2a-sdk` `LiteLLM` `LangGraph checkpoints` `Docker`

<sub>🏗️ Author</sub>

</td>
<td width="50%" valign="top">

### 🏭 ERP AI Assistant & Data Platform
An AI assistant for a manufacturing ERP, made of three services:
- **AI worker** — consumes RabbitMQ, builds a deep agent per request, routes to domain sub-agents and **streams tokens via Redis Streams**
- **RAG ingestion** — Docling parsing → chunking → Gemini embeddings → pgvector, with an async queue/worker
- **GOLD data layer** — Dagster assets (bronze → dims/facts → marts) + semantic layer powering **text-to-SQL**

`Vertex AI / Gemini` `RabbitMQ` `Redis Streams` `Dagster` `pgvector` `Next.js`

<sub>🏗️ AI lead</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 Smart Doc Reader — engineering spec analysis
Agents that read long industrial product specifications and proposals: product-expert Q&A, fill-in-sheet automation, document manifests, relevancy checking and quote validation. Every agent is measured with **LLM-as-judge evaluators** tracked in **MLflow**.

`AWS Strands Agents` `Amazon Bedrock` `MLflow on SageMaker` `Streamlit`

<sub>🏗️ AI engineer · client project</sub>

</td>
<td width="50%" valign="top">

### 🎥 Assembly Checker — CV for manual processes
Verifies from video that each assembly step was done **completely, in the right order, with the right count**, and pinpoints which step failed, when and where. Hybrid four-layer pipeline: detection & tracking → hand/pose gating → time-series → **state machine** → annotated report & dashboard.

`YOLO` `ByteTrack` `MediaPipe` `FastAPI` `React`

<sub>🏗️ Designer & builder</sub>

</td>
</tr>
</table>

<details>
<summary><b>➕ More things I've built</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| **AgentHub** | HTTP hub exposing customer-specific agents over A2A, assembled from a shared pool of sub-agents (research, retrieval, extraction, file creation) | FastAPI · A2A · Deep Agents · docling-serve |
| **Chatbot Platform** | Streaming chat UI with multi-agent orchestration and a management UI for sub-agents & skills | Next.js · FastAPI SSE · LangGraph · Azure OpenAI |
| **TriVenture** | AI travel planner with personalised itineraries and destination image retrieval | FastAPI · MongoDB · LangGraph · React · HF Spaces |
| **Deep Agent Worker** | Reusable template for queue-driven AI workers that stream replies into Redis | Deep Agents · RabbitMQ · Redis · Gemini |
| **Multi-cloud agent demos** | The same multi-agent scenario on Azure AI Foundry and AWS Bedrock AgentCore | Azure AI Foundry · AWS AgentCore |
| **AA Assistant** | macOS helper: double-tap a key → screenshot around the cursor → Gemini answer in a transparent overlay | PyObjC · Vertex AI |
| **AI Portfolio** | Personal site with a live agent backend, MCP tools and tracing | React · FastAPI · A2A · MCP · MLflow |
| **AI infra ops** | Self-hosted stack: LiteLLM, Qdrant, RabbitMQ, Redis, Docling, CUDA hosts, Portainer | Docker · Linux · GPU |

</details>

## 🧱 How I build AI systems

```mermaid
flowchart LR
    U[Apps & clients] -->|A2A / MCP| GW[LiteLLM gateway]
    GW --> M[LLM & embedding providers]
    GW -->|A2A| AG[Agent server<br/>orchestrator + sub-agents]
    AG -->|tools| GW
    GW -->|MCP| T[Domain tool services]
    T --> KB[(pgvector knowledge)]
    T --> OBJ[(Object storage)]
    AG --> EV[Evals & tracing<br/>MLflow · LLM-as-judge]
```

- **One gateway** for models, agents and tools → central keys, budgets, routing and logging
- **Agents as services** with agent cards, streaming status and resumable threads
- **Specs & ADRs first**, then tests and evals as the definition of done

## 🧩 Tech stack

<div align="center">

### Agents & GenAI

![LangGraph](https://img.shields.io/badge/LangGraph-111827?style=for-the-badge&logo=langchain&logoColor=1C3C3C)
![LangChain](https://img.shields.io/badge/LangChain-111827?style=for-the-badge&logo=langchain&logoColor=FFFFFF)
![A2A](https://img.shields.io/badge/A2A_Protocol-111827?style=for-the-badge&logo=googlecloud&logoColor=4285F4)
![MCP](https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=anthropic&logoColor=D97757)
![LiteLLM](https://img.shields.io/badge/LiteLLM-111827?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-111827?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![Docling](https://img.shields.io/badge/Docling-111827?style=for-the-badge&logo=readthedocs&logoColor=8CA1AF)
![MLflow](https://img.shields.io/badge/MLflow-111827?style=for-the-badge&logo=mlflow&logoColor=0194E2)

### ML & Computer Vision

![Python](https://img.shields.io/badge/Python-111827?style=for-the-badge&logo=python&logoColor=3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch-111827?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![OpenCV](https://img.shields.io/badge/OpenCV-111827?style=for-the-badge&logo=opencv&logoColor=5C3EE8)
![YOLO](https://img.shields.io/badge/YOLO-111827?style=for-the-badge&logo=yolo&logoColor=00FFFF)
![MediaPipe](https://img.shields.io/badge/MediaPipe-111827?style=for-the-badge&logo=mediapipe&logoColor=0097A7)
![ONNX](https://img.shields.io/badge/ONNX-111827?style=for-the-badge&logo=onnx&logoColor=FFFFFF)
![scikit-learn](https://img.shields.io/badge/scikit--learn-111827?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)

### Backend, Data & Messaging

![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=for-the-badge&logo=fastapi&logoColor=009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-111827?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Qdrant](https://img.shields.io/badge/Qdrant-111827?style=for-the-badge&logo=qdrant&logoColor=DC244C)
![Redis](https://img.shields.io/badge/Redis-111827?style=for-the-badge&logo=redis&logoColor=FF4438)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-111827?style=for-the-badge&logo=rabbitmq&logoColor=FF6600)
![MongoDB](https://img.shields.io/badge/MongoDB-111827?style=for-the-badge&logo=mongodb&logoColor=47A248)
![MinIO](https://img.shields.io/badge/MinIO-111827?style=for-the-badge&logo=minio&logoColor=C72E49)
![Dagster](https://img.shields.io/badge/Dagster-111827?style=for-the-badge)

### Cloud, DevOps & Frontend

![AWS](https://img.shields.io/badge/AWS-111827?style=for-the-badge)
![Azure](https://img.shields.io/badge/Azure-111827?style=for-the-badge)
![Google Cloud](https://img.shields.io/badge/Vertex_AI-111827?style=for-the-badge&logo=googlecloud&logoColor=4285F4)
![Docker](https://img.shields.io/badge/Docker-111827?style=for-the-badge&logo=docker&logoColor=2496ED)
![Kubernetes](https://img.shields.io/badge/Kubernetes-111827?style=for-the-badge&logo=kubernetes&logoColor=326CE5)
![Linux](https://img.shields.io/badge/Linux-111827?style=for-the-badge&logo=linux&logoColor=FCC624)
![Next.js](https://img.shields.io/badge/Next.js-111827?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![React](https://img.shields.io/badge/React-111827?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=for-the-badge&logo=typescript&logoColor=3178C6)

</div>

## 🌱 Open-source & early work

| Repo | Description |
|---|---|
| [Abnormal_Behavior](https://github.com/dinhanit/Abnormal_Behavior) · [api_abnormal](https://github.com/dinhanit/api_abnormal) | Abnormal behaviour detection from video, plus an API to serve it |
| [DeepSortTracking](https://github.com/dinhanit/DeepSortTracking) · [YoloOnnx](https://github.com/dinhanit/YoloOnnx) | Multi-object tracking and ONNX-exported YOLO inference |
| [Chat_PhoBert](https://github.com/dinhanit/Chat_PhoBert) · [FPT_Chat](https://github.com/dinhanit/FPT_Chat) | Vietnamese chatbots built on PhoBERT |
| [transformers_Fscratch](https://github.com/dinhanit/transformers_Fscratch) | A Transformer implemented from scratch |
| [Practice_K8s](https://github.com/dinhanit/Practice_K8s) | Hands-on Kubernetes deployment practice |

## 📊 GitHub in motion

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dinhanit&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dinhanit&theme=github" />
  <img height="175" alt="Ngo Dinh An's GitHub statistics" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dinhanit&theme=github" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com?user=dinhanit&hide_border=true&background=00000000&ring=A855F7&fire=22D3EE&currStreakLabel=A855F7&sideLabels=C9D1D9&dates=8B949E&currStreakNum=C9D1D9&sideNums=C9D1D9" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-streak-stats.herokuapp.com?user=dinhanit&hide_border=true&ring=7B2FFF&fire=0891B2&currStreakLabel=7B2FFF" />
  <img height="175" alt="Ngo Dinh An's contribution streak" src="https://github-readme-streak-stats.herokuapp.com?user=dinhanit&hide_border=true&ring=7B2FFF&fire=0891B2&currStreakLabel=7B2FFF" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dinhanit&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dinhanit&theme=github" />
  <img width="100%" alt="Ngo Dinh An's contribution graph" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dinhanit&theme=github" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dinhanit/dinhanit/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dinhanit/dinhanit/output/github-contribution-grid-snake.svg" />
  <img alt="Snake animation eating the GitHub contribution grid" src="https://raw.githubusercontent.com/dinhanit/dinhanit/output/github-contribution-grid-snake.svg" />
</picture>

</div>

## 🤝 Let's connect

I'm always open to conversations about **agentic AI architecture, document AI, system design, technical leadership, and building AI products that work in the real world**.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-dinhanit-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dinhanit/)
[![Email](https://img.shields.io/badge/Gmail-ngodinhan2k3-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ngodinhan2k3@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-dinhanit-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dinhanit)

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:FF2CDF,50:7B2FFF,100:00C9FF&height=120&section=footer)

</div>
