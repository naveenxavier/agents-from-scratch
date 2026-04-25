# Design: LangChain + Groq Agent Notebook

**Date:** 2026-04-25  
**Status:** Approved

## Overview

A single Jupyter notebook (`agents_from_scratch.ipynb`) that progressively builds three agent types using LangChain + Groq (free API). Designed for the "Build Agents from Scratch" workshop — founders follow along live as each section adds one new concept on top of the last.

## Stack

- `langchain-groq` — Groq LLM integration
- `langchain` — chains, tools, agents
- `langgraph` — agentic loop (Sections 2+)
- `tavily-python` — free web search tool
- `python-dotenv` — API key management

## Notebook Structure

```
0. Setup         — pip install, set GROQ_API_KEY + TAVILY_API_KEY, test connection
1. Chatbot        — LLM + system prompt + multi-turn conversation loop
2. Tools Agent    — add calculator + web search tools, agentic loop
3. Memory Agent   — add persistent memory via memory.json
```

Each section ends with a "what just changed" callout cell highlighting the new concept introduced.

## Section 1 — Chatbot

**Data flow:**
```
User input → ChatGroq(system_prompt) → response → append to history → repeat
```

**Key concepts:** `ChatGroq`, `SystemMessage`, `HumanMessage`, `AIMessage`, message history list  
**What changes from nothing:** adds LLM call + system prompt + message history

## Section 2 — Tools Agent

**Data flow:**
```
User input → Agent → decide: call tool OR respond
                ↓              ↓
           tool result    final answer
                ↓
         back to Agent (loop until done)
```

**Tools:**
- `calculator` — simple Python function decorated with `@tool`
- `TavilySearch` — web search via Tavily free API key

**Key concepts:** `@tool` decorator, `create_react_agent`, agentic loop, tool results  
**What changes from Section 1:** wraps LLM in an agent, adds tools, adds loop

## Section 3 — Memory Agent

**Data flow:**
```
User input → load memory.json → Agent → respond → save memory.json → repeat
```

**Storage:** `memory.json` flat file (no database — keeps it simple for teaching)  
**Key concepts:** external memory, reading/writing state, context window limits  
**What changes from Section 2:** loads prior context at start, saves new context at end

## API Keys Required

| Key | Where to get | Free tier |
|---|---|---|
| `GROQ_API_KEY` | console.groq.com | 14,400 req/day |
| `TAVILY_API_KEY` | app.tavily.com | 1,000 searches/month |

## Error Handling

- Section 0 validates both API keys before proceeding
- Each section catches and prints API errors with a clear message
- No silent failures — students should see exactly what breaks

## Success Criteria

- Student can run all cells top-to-bottom without errors
- Each section's agent responds correctly to a test prompt
- Section 3 agent recalls information from a prior "session" (re-run of section 3 cells)
