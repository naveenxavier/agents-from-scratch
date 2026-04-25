# Course: Build Agents from Scratch

A hands-on live workshop series teaching entrepreneurs/founders to build and deploy AI agents using the Claude API and Python.

## Audience
- Entrepreneurs and founders
- Basic Python assumed (variables, functions, loops)
- Goal: build and deploy real agents for their own startup

## Format
- 4 sessions × 2 hours each — live workshops
- Tools: LangChain + Groq (free API) + LangGraph
- Approach: Problem-Driven (real founder problem solved each session)

## Session Structure (each session)
1. **Concept intro** (20 min)
2. **Live-coded walkthrough** (40 min)
3. **Hands-on build time** (40 min)
4. **Challenge / extension** (20 min)

---

## Session 1: Your First Agent
**Problem:** "I need a bot that answers questions about my product"
**Build:** Customer support chatbot with a custom knowledge base
**Concepts:** LLM vs agent, Claude API basics, system prompts, roles

## Session 2: Agents That Act
**Problem:** "I need an agent that researches competitors for me"
**Build:** Research assistant with web search + URL reading tools
**Concepts:** Tool use / function calling, agentic loop, tool results

## Session 3: Agents That Remember
**Problem:** "I need an agent that tracks and qualifies my leads over time"
**Build:** Lead qualifier with persistent memory across conversations
**Concepts:** Context windows, memory types (in-context vs external), state management

## Session 4: Ship Your Agent
**Problem:** Student's own startup problem
**Build:** Their own agent, demoed live to the group
**Concepts:** Patterns recap, wrapping in API/UI, deployment basics

---

## Content Per Session
- Concept slides / notebook intro
- Starter code (instructor walkthrough)
- Solution code (reference)
- Challenge / extension exercise
- README with setup instructions

## Stack Notes
- LLM: `ChatGroq` with `llama-3.3-70b-versatile` (free tier, 14,400 req/day)
- Tools: `@tool` decorator from `langchain_core.tools`
- Web search: `TavilySearch` from `langchain_tavily` (free tier, 1,000 searches/month)
- Agentic loop: `create_react_agent` from `langgraph.prebuilt`
- Memory: `memory.json` flat file (load → inject into system prompt → save)
- API keys: `GROQ_API_KEY` + `TAVILY_API_KEY` in `.env`
