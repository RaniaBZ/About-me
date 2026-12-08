# Hi there, I'm Rania Binth Zubair 👋

I'm a **GenAI / LLM Engineer** based in Hyderabad, India. I build production LLM systems: RAG, NL-to-SQL analytics, multilingual and voice assistants, and multi-agent workflows. I like making AI that is measurable, safe to run, and cheap enough to keep running.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

## 👀 About Me

- 🔭 **Working on:** multi-agent systems with human approval gates, scheduled monitoring agents with alerts, and LLM evaluation.
- 💼 **Experience:** ~2 years building LLM products at a software company in Hyderabad, from NL-to-SQL analytics to document Q&A (RAG), served on both hosted APIs and self-hosted open-source models.
- 🌱 **Learning:** agent orchestration (LangGraph), reranking, and LLM-as-judge evaluation.
- 🌐 **Interested in:** Indic-language AI (Hindi, Telugu, Gujarati), speech, and trustworthy, cited answers.

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **LLMs & GenAI** | OpenAI (GPT-4o family), Gemini, Claude, Qwen, SQLCoder, Whisper, IndicTrans2; prompt engineering, RAG, hybrid search, query routing, LLM evaluation |
| **Agents & frameworks** | OpenAI Agents SDK, CrewAI, LangChain, LangGraph, LlamaIndex, Pydantic AI, MCP servers |
| **Fine-tuning & vision** | PyTorch, PEFT (LoRA), timm, Hugging Face Datasets, Vision Transformers, evaluation with confidence intervals and calibration |
| **Retrieval** | ChromaDB, FAISS, BM25, embeddings, Reciprocal Rank Fusion, Tesseract OCR |
| **Serving & MLOps** | GGUF model serving, OpenAI-compatible endpoints, Langfuse, LangSmith, OpenTelemetry, Prometheus/Grafana, Docker, Jenkins, AWS |
| **Backend & data** | Python, FastAPI, Flask, Redis, PostgreSQL, Oracle, MySQL |

## 🚀 Featured Projects

| Project | What it is |
|---|---|
| **[research-agents](https://github.com/RaniaBZ/research-agents)** | Multi-agent research assistant on the OpenAI Agents SDK. Planner, researcher, writer and critic agents produce cited reports, with SSRF-safe fetching, citation validation, a human-approval gate and a Streamlit UI. On a 10-question seed set it published 5 of 6 research reports with valid citations and blocked 2 of 2 unsafe requests. |
| **[Indian-food-classifier](https://github.com/RaniaBZ/Indian-food-classifier)** | Fine-tuned a Vision Transformer (ViT-Small) on 15 Indian dishes with LoRA (2.1% of parameters trained), compared with a frozen baseline and full fine-tuning: 94.7% to 97.7% test accuracy, matching full fine-tuning. Includes error analysis, confidence-based abstention and a Gradio demo. |
| **[expense-mcp-server](https://github.com/RaniaBZ/expense-mcp-server)** | An MCP (Model Context Protocol) server that lets an AI assistant record and query personal expenses in rupees. Three typed tools, input validation with clear errors, exact money handling, a read-only mode, and 82 tests that pass on Linux and Windows, including a real stdio session. |
| **[release-watch](https://github.com/RaniaBZ/release-watch)** | A scheduled CrewAI crew that watches GitHub releases of agent frameworks and emails only breaking changes and security fixes. An analyst agent must quote the release notes, and code drops any finding it cannot verify. On 21 hand-labelled real releases it classified 20 correctly, including cases a keyword search gets wrong. Runs daily on GitHub Actions. |
| _More coming_ | Further short projects. |

> My professional work (NL-to-SQL analytics and enterprise document Q&A) is proprietary, so it is not on GitHub. Happy to walk through the design in an interview.

## 🤝 I'm Looking to Collaborate On

- 🧪 LLM evaluation: golden sets, LLM-as-judge, regression testing
- 🤖 Agentic workflows with real guardrails and human-in-the-loop controls
- 🗣️ Indic-language and voice AI

## 📫 How to Reach Me

- ✉️ Email: [raniabinthzubair@gmail.com](mailto:raniabinthzubair@gmail.com)
- 💼 LinkedIn: https://in.linkedin.com/in/rania-binth-zubair-1275a725b

## 😄 Fun fact

Every project I ship has to answer one question first: *how will I know it's working?*
