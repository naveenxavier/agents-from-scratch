# Course: Build Agents from Scratch

A hands-on live workshop series teaching entrepreneurs/founders to build and deploy AI agents using the Claude API and Python.

## Audience
- Entrepreneurs and founders
- Basic Python assumed (variables, functions, loops)
- Goal: build and deploy real agents for their own startup

## Format
- 4 sessions × 2 hours each — live workshops
- Tools: Claude API / Anthropic Python SDK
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

## Claude API Notes
- `system` prompt is a top-level param (separate from `messages`)
- `max_tokens` is required
- Tool results: `role: user` + `type: tool_result` block
- Agentic loop: `while True` until `stop_reason != "tool_use"`
