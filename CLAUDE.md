# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Course: Build Agents from Scratch

A hands-on live workshop series teaching entrepreneurs/founders to build and deploy AI agents using LangChain + Groq.

## Audience
- Entrepreneurs and founders
- Basic Python assumed (variables, functions, loops)
- Goal: build and deploy real agents for their own startup

## Format
- 4 sessions × 2 hours each — live workshops
- Tools: LangChain + Groq (free API) + LangGraph
- Approach: Problem-Driven (real founder problem solved each session)

---

## Setup

```bash
pip install langchain-groq langchain langchain-community langchain-tavily langgraph tavily-python python-dotenv
cp .env.example .env   # then fill in GROQ_API_KEY and TAVILY_API_KEY
jupyter notebook
```

Run all cells top-to-bottom in `agents_from_scratch.ipynb`. Each section ends with an interactive `while True` loop — type `quit` to exit.

Free API tiers: Groq (14,400 req/day), Tavily (1,000 searches/month).

---

## Notebook Architecture

Everything lives in a single notebook: **`agents_from_scratch.ipynb`** (23 cells). It is structured as four progressive sections, each building on the last.

| Section | Cells | What it teaches |
|---------|-------|----------------|
| **Section 0: Setup** | 3–5 | `pip install`, load `.env`, validate keys, test `ChatGroq` connection |
| **Section 1: Chatbot** | 6–10 | `ChatGroq`, `SystemMessage` / `HumanMessage` / `AIMessage`, manual `chat_history` list, interactive loop |
| **Section 2: Tools Agent** | 11–18 | `@tool` decorator, `TavilySearch`, `create_react_agent`, agentic loop, graph visualization via `draw_mermaid_png()` |
| **Section 3: Memory Agent** | 19–22 | `memory.json` flat-file persistence, `load_memory` / `save_memory` helpers, keyword extraction, context injection |
| **Closing** | 23 | Summary table, suggested next steps (FastAPI, database, more tools) |

Each section follows the same cell pattern: concept-intro markdown → implementation code → interactive loop → "What just happened?" callout.

## Key Implementation Details

- **Calculator tool** uses `eval()` with restricted builtins — intentional for teaching simplicity, not for production.
- **Memory extraction** in Section 3 is keyword-based (looks for "my name is", "i like", "i'm building") — not LLM-based, to keep it simple.
- **`memory.json`** is gitignored and holds runtime state; it is loaded at conversation start and saved on `quit`.
- **Graph visualization** (Section 2) requires `graphviz` or `playwright` installed — skip gracefully if unavailable.

## Stack Notes
- LLM: `ChatGroq` with `llama-3.3-70b-versatile`
- Tools: `@tool` decorator from `langchain_core.tools`
- Web search: `TavilySearch` from `langchain_tavily`
- Agentic loop: `create_react_agent` from `langgraph.prebuilt`
- Memory: `memory.json` flat file (load → inject into system prompt → save)
- API keys: `GROQ_API_KEY` + `TAVILY_API_KEY` in `.env`

## Session Structure (each session)
1. **Concept intro** (20 min)
2. **Live-coded walkthrough** (40 min)
3. **Hands-on build time** (40 min)
4. **Challenge / extension** (20 min)

## Sessions

**Session 1 — Your First Agent:** Customer support chatbot. Concepts: LLM vs agent, system prompts, message roles, manual history.

**Session 2 — Agents That Act:** Research assistant with web search + calculator. Concepts: tool use, `@tool`, agentic loop, tool results.

**Session 3 — Agents That Remember:** Lead qualifier with persistent memory. Concepts: context windows, memory types, `memory.json` state.

**Session 4 — Ship Your Agent:** Student's own startup problem, demoed live. Concepts: patterns recap, wrapping in API/UI, deployment basics.
