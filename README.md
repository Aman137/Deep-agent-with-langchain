# Deep-agent-with-langchain

> A conversational chatbot built on the **`deepagents`** framework — planning, a
> virtual file system, swappable memory backends, skills, and subagents, all
> wired into a Streamlit chat UI.

<p align="center">
  <img src="./architecture-diagram.svg" alt="Deep Agents Chatbot architecture diagram" width="100%" />
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-%3E%3D3.13-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/orchestration-LangGraph-1c1440">
  <img alt="deepagents" src="https://img.shields.io/badge/framework-deepagents-7c5cff">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-41d1a8">
</p>

---

## ✨ What this project demonstrates

This app is a single Streamlit surface that exercises **every core feature**
of the `deepagents` framework, mapped to the four companion notebooks it was
built alongside:

| Notebook | Feature area | Where it shows up in the app |
|---|---|---|
| `1-basicsdeepagent.ipynb` | Custom model, custom system prompt, custom tools, built-in planning (`write_todos`), virtual files | Model picker, system prompt box, `internet_search` tool |
| `2-contextengineering.ipynb` | `AGENTS.md` context file, `memory=`, checkpointer + `thread_id`, Skills (`/skills/`) | "Load AGENTS.md" toggle, "Skills" toggle, thread indicator |
| `3-backends.ipynb` | `StateBackend` / `FilesystemBackend` / `StoreBackend` | Backend radio selector in the sidebar |
| `4-subagents.ipynb` | Custom subagents + structured output (Pydantic `response_format`) | `research-agent`, `structured-researcher` |

---

## 🏗️ Architecture

```
User ──▶ Streamlit Chat UI ──▶ Deep Agent Core ──▶ LangGraph Runtime
                                     │                    │
                                     ▼                    ▼
                        ┌── Backends ──┐          checkpointer (thread memory)
                        │ State        │
                        │ Filesystem   │
                        │ Store        │
                        └──────────────┘
                                     │
                                     ▼
                    ┌── Subagents & Tools ──┐
                    │ research-agent        │
                    │ structured-researcher │
                    │ internet_search       │
                    └────────────────────────┘
```

The full diagram above (`architecture-diagram.svg`) is generated as a
standalone vector file — feel free to open it directly or re-theme the colors.

---

## 🧰 Tech stack

| Layer | Tool | Purpose |
|---|---|---|
| Agent framework | [`deepagents`](https://pypi.org/project/deepagents/) | Planning, virtual FS, subagents, pluggable backends |
| Orchestration | `langgraph` | Graph execution, checkpointing, cross-thread store |
| Models | `langchain-openai`, `langchain-groq` | GPT-4.1 / GPT-5.x and Groq-hosted models (e.g. Qwen) |
| Search tool | `tavily-python` | Real-time web search for the agent and subagents |
| JS sandbox | `langchain-quickjs` | Sandboxed JavaScript execution tool |
| UI | `streamlit` | Chat interface, sidebar config, live tool-call tracing |
| Config | `python-dotenv` | Loads API keys from `.env` |
| Data models | `pydantic` | Structured subagent output (`ResearchFindings`) |
| Notebooks | `ipykernel` | Runs the companion teaching notebooks |

---

## 🚀 Getting started

### 1. Install dependencies

```bash
# using uv (matches pyproject.toml)
uv sync

# or with pip
pip install -r requirements.txt
```

### 2. Configure API keys

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...
TAVILY_API_KEY=tvly-...
```

> The app will show inline warnings in the sidebar if a required key is
> missing for the model or tool you've selected.

### 3. Run the app

```bash
streamlit run streamlit_app.py
```

---

## 🎛️ Using the sidebar

- **Model** — switch between OpenAI and Groq models on the fly.
- **Backend** — choose where the agent's files and memory live:
  - `StateBackend` — ephemeral, scoped to the current thread.
  - `FilesystemBackend` — real files under `deepagentsdemo/`, sandboxed.
  - `StoreBackend` — durable, survives across threads via a LangGraph store.
- **Features** — toggle `AGENTS.md` context loading, Skills, and Subagents independently.
- **New thread / Reset all** — start a fresh conversation, or wipe checkpointer + store entirely.

Every tool call the agent makes (web search, file read/write, subagent
delegation) is rendered as an expandable trace panel so you can watch the
agent think.

---

## 📁 Project structure

```
.
├── streamlit_app.py     # Main chat UI + agent factory
├── main.py               # Minimal entrypoint script
├── pyproject.toml        # uv/pip project + dependency manifest
├── requirements.txt      # pip-installable dependency list
├── architecture-diagram.svg
└── deepagentsdemo/
    ├── projects/AGENTS.md
    └── skills/*.md
```

---

## 📄 License

MIT — use freely for learning, teaching, or building on top of.
