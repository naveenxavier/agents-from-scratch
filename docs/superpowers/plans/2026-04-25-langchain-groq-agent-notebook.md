# LangChain + Groq Agent Notebook Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single Jupyter notebook that progressively teaches three agent types (chatbot → tools agent → memory agent) using LangChain + Groq.

**Architecture:** Linear notebook where each section adds exactly one new concept on top of the previous. Section 0 handles setup and key validation. Sections 1–3 each end with a "what just changed" markdown callout cell.

**Tech Stack:** `langchain-groq`, `langchain`, `langgraph`, `tavily-python`, `python-dotenv`, Jupyter

---

## File Structure

```
agents_from_scratch.ipynb   — the main notebook (all sections)
.env                        — GROQ_API_KEY and TAVILY_API_KEY (never committed)
.env.example                — template showing required keys
memory.json                 — created at runtime by Section 3
```

---

### Task 1: Project scaffold and .env setup

**Files:**
- Create: `agents_from_scratch.ipynb`
- Create: `.env.example`

- [ ] **Step 1: Create `.env.example`**

```
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

- [ ] **Step 2: Create `.env` with your real keys**

Copy `.env.example` to `.env` and fill in your actual keys:
```
GROQ_API_KEY=gsk_...
TAVILY_API_KEY=tvly-...
```

- [ ] **Step 3: Create the notebook with a title cell**

Create `agents_from_scratch.ipynb`. Add a markdown cell:

```markdown
# Agents From Scratch
### LangChain + Groq — Progressive workshop notebook

Built for the *Build Agents from Scratch* course.  
Each section adds one new concept. Run top to bottom.
```

- [ ] **Step 4: Commit**

```bash
git add .env.example agents_from_scratch.ipynb
git commit -m "chore: scaffold notebook and env template"
```

---

### Task 2: Section 0 — Setup and key validation

**Files:**
- Modify: `agents_from_scratch.ipynb`

- [ ] **Step 1: Add install cell**

Add a code cell:

```python
%pip install -q langchain-groq langchain langgraph tavily-python python-dotenv
```

- [ ] **Step 2: Add imports and key validation cell**

Add a code cell:

```python
import os
from dotenv import load_dotenv

load_dotenv()

groq_key = os.getenv("GROQ_API_KEY")
tavily_key = os.getenv("TAVILY_API_KEY")

if not groq_key:
    raise ValueError("GROQ_API_KEY not found. Add it to your .env file.")
if not tavily_key:
    raise ValueError("TAVILY_API_KEY not found. Add it to your .env file.")

print("✓ GROQ_API_KEY loaded")
print("✓ TAVILY_API_KEY loaded")
```

- [ ] **Step 3: Add connection test cell**

Add a code cell:

```python
from langchain_groq import ChatGroq
from langchain_core.messages import HumanMessage

llm = ChatGroq(model="llama-3.1-8b-instant", api_key=groq_key)

try:
    response = llm.invoke([HumanMessage(content="Say 'connection OK' and nothing else.")])
    print("✓ Groq connection:", response.content)
except Exception as e:
    print("✗ Groq connection failed:", e)
```

- [ ] **Step 4: Run all cells top to bottom**

Expected output:
```
✓ GROQ_API_KEY loaded
✓ TAVILY_API_KEY loaded
✓ Groq connection: connection OK
```

- [ ] **Step 5: Commit**

```bash
git add agents_from_scratch.ipynb
git commit -m "feat: add setup section with key validation and connection test"
```

---

### Task 3: Section 1 — Chatbot

**Files:**
- Modify: `agents_from_scratch.ipynb`

- [ ] **Step 1: Add section header cell**

Add a markdown cell:

```markdown
---
## Section 1: Chatbot

**Concept:** LLM + system prompt + message history = a chatbot.

**New ideas:**
- `SystemMessage` sets the agent's persona
- `HumanMessage` / `AIMessage` build the conversation history
- You pass the full history on every call (the LLM has no memory of its own)
```

- [ ] **Step 2: Add chatbot setup cell**

Add a code cell:

```python
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage

# The LLM remembers nothing between calls — we track history ourselves
chat_history = []

system_prompt = SystemMessage(content="""You are a helpful product assistant for a startup.
You answer questions clearly and concisely.
If you don't know something, say so honestly.""")
```

- [ ] **Step 3: Add single-turn test cell**

Add a code cell:

```python
# Single turn — test the LLM responds correctly
user_msg = HumanMessage(content="What is an AI agent?")
chat_history.append(user_msg)

response = llm.invoke([system_prompt] + chat_history)
chat_history.append(AIMessage(content=response.content))

print("User:", user_msg.content)
print("Assistant:", response.content)
```

- [ ] **Step 4: Run cell and verify response**

Expected: a clear explanation of AI agents. No errors.

- [ ] **Step 5: Add multi-turn conversation loop cell**

Add a code cell:

```python
# Multi-turn loop — keeps conversation going until user types 'quit'
chat_history = []  # reset history

print("Chatbot ready. Type 'quit' to exit.\n")

while True:
    user_input = input("You: ").strip()
    if user_input.lower() == "quit":
        print("Goodbye!")
        break
    if not user_input:
        continue

    chat_history.append(HumanMessage(content=user_input))

    try:
        response = llm.invoke([system_prompt] + chat_history)
        chat_history.append(AIMessage(content=response.content))
        print(f"Assistant: {response.content}\n")
    except Exception as e:
        print(f"Error: {e}\n")
```

- [ ] **Step 6: Run the loop, test 2 turns, then quit**

Test prompts:
1. "What is your name?"
2. "What did I just ask you?" (tests that history works)
3. "quit"

Expected: assistant answers both, second answer references the first question.

- [ ] **Step 7: Add "what just changed" callout cell**

Add a markdown cell:

```markdown
### 🔑 What just happened?

| Concept | What it does |
|---|---|
| `SystemMessage` | Sets the assistant's persona — sent on every call |
| `HumanMessage` | Wraps user input |
| `AIMessage` | Wraps model responses — stored in history |
| `chat_history` | List you manage manually — the LLM has no built-in memory |

**Key insight:** The LLM is stateless. You simulate memory by passing the full history every time.
```

- [ ] **Step 8: Commit**

```bash
git add agents_from_scratch.ipynb
git commit -m "feat: add Section 1 chatbot with multi-turn conversation loop"
```

---

### Task 4: Section 2 — Tools Agent

**Files:**
- Modify: `agents_from_scratch.ipynb`

- [ ] **Step 1: Add section header cell**

Add a markdown cell:

```markdown
---
## Section 2: Tools Agent

**Concept:** Give the LLM tools it can call. It decides when to use them.

**New ideas:**
- `@tool` turns a Python function into something the LLM can call
- `create_react_agent` wraps the LLM + tools into an agent
- The agent loops: think → call tool → observe result → think again → respond
```

- [ ] **Step 2: Add tool definitions cell**

Add a code cell:

```python
from langchain_core.tools import tool
from langchain_community.tools.tavily_search import TavilySearchResults

# Tool 1: calculator — a plain Python function the LLM can call
@tool
def calculator(expression: str) -> str:
    """Evaluates a basic math expression. Input must be a valid Python math expression like '2 + 2' or '15 * 4'."""
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return str(result)
    except Exception as e:
        return f"Error evaluating expression: {e}"

# Tool 2: web search — uses Tavily free API
search = TavilySearchResults(max_results=3, tavily_api_key=tavily_key)

tools = [calculator, search]
print("Tools ready:", [t.name for t in tools])
```

- [ ] **Step 3: Run cell and verify**

Expected output:
```
Tools ready: ['calculator', 'tavily_search_results_json']
```

- [ ] **Step 4: Add agent creation cell**

Add a code cell:

```python
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(llm, tools)
print("Agent ready")
```

- [ ] **Step 5: Add single-turn agent test cell**

Add a code cell:

```python
# Test: requires calculator tool
result = agent.invoke({
    "messages": [HumanMessage(content="What is 1234 * 5678?")]
})

# The last message is the final answer
print("Answer:", result["messages"][-1].content)
```

- [ ] **Step 6: Run cell and verify**

Expected: the agent calls the calculator tool and returns `7,006,652`. No errors.

- [ ] **Step 7: Add web search test cell**

Add a code cell:

```python
# Test: requires web search tool
result = agent.invoke({
    "messages": [HumanMessage(content="What is the latest version of Python?")]
})

print("Answer:", result["messages"][-1].content)
```

- [ ] **Step 8: Run cell and verify**

Expected: the agent calls Tavily search and returns a current answer about Python versioning.

- [ ] **Step 9: Add interactive agent loop cell**

Add a code cell:

```python
print("Tools Agent ready. Type 'quit' to exit.\n")
print("Try: 'What is 999 * 888?' or 'Who is the current CEO of OpenAI?'\n")

while True:
    user_input = input("You: ").strip()
    if user_input.lower() == "quit":
        print("Goodbye!")
        break
    if not user_input:
        continue

    try:
        result = agent.invoke({"messages": [HumanMessage(content=user_input)]})
        print(f"Agent: {result['messages'][-1].content}\n")
    except Exception as e:
        print(f"Error: {e}\n")
```

- [ ] **Step 10: Run loop, test calculator and search, then quit**

- [ ] **Step 11: Add "what just changed" callout cell**

Add a markdown cell:

```markdown
### 🔑 What just happened?

| Concept | What it does |
|---|---|
| `@tool` | Turns a Python function into a tool the LLM can call |
| `create_react_agent` | Wraps LLM + tools — handles the loop automatically |
| Agentic loop | Think → call tool → observe → think → respond (repeats until done) |
| Tool result | Returned to the agent, not the user — agent decides what to do next |

**Key insight:** You didn't write the loop. `create_react_agent` runs it. The LLM decides which tool to call and when to stop.
```

- [ ] **Step 12: Commit**

```bash
git add agents_from_scratch.ipynb
git commit -m "feat: add Section 2 tools agent with calculator and web search"
```

---

### Task 5: Section 3 — Memory Agent

**Files:**
- Modify: `agents_from_scratch.ipynb`

- [ ] **Step 1: Add section header cell**

Add a markdown cell:

```markdown
---
## Section 3: Memory Agent

**Concept:** Persist context across sessions by saving it to a file.

**New ideas:**
- External memory = state that outlives the Python process
- Load memory at start → inject into system prompt → save at end
- The context window has limits — memory management is a real problem
```

- [ ] **Step 2: Add memory load/save helpers cell**

Add a code cell:

```python
import json
from pathlib import Path

MEMORY_FILE = Path("memory.json")

def load_memory() -> dict:
    """Load memory from file, return empty dict if file doesn't exist."""
    if MEMORY_FILE.exists():
        with open(MEMORY_FILE) as f:
            return json.load(f)
    return {}

def save_memory(memory: dict) -> None:
    """Save memory dict to file."""
    with open(MEMORY_FILE, "w") as f:
        json.dump(memory, f, indent=2)

def memory_to_prompt(memory: dict) -> str:
    """Convert memory dict to a string for injection into system prompt."""
    if not memory:
        return "No prior context."
    lines = [f"- {k}: {v}" for k, v in memory.items()]
    return "\n".join(lines)

# Test the helpers
save_memory({"test": "memory works"})
print("Memory saved:", load_memory())
MEMORY_FILE.unlink()  # clean up test file
print("Memory helpers ready")
```

- [ ] **Step 3: Run cell and verify**

Expected output:
```
Memory saved: {'test': 'memory works'}
Memory helpers ready
```

- [ ] **Step 4: Add memory agent cell**

Add a code cell:

```python
# Load any existing memory
memory = load_memory()
print(f"Loaded memory: {memory if memory else '(empty — first run)'}\n")

# Build system prompt with memory injected
memory_system = SystemMessage(content=f"""You are a helpful assistant that remembers things about the user.

What you remember so far:
{memory_to_prompt(memory)}

When the user tells you something about themselves (name, preferences, goals), 
remember it by saying "Got it, I'll remember that." 
Always use what you remember to personalize your responses.""")

print("Memory Agent ready. Type 'quit' to exit.")
print("Try: 'My name is [your name]' then quit and re-run this cell.\n")

while True:
    user_input = input("You: ").strip()
    if user_input.lower() == "quit":
        save_memory(memory)
        print(f"Memory saved: {memory}")
        print("Goodbye!")
        break
    if not user_input:
        continue

    try:
        response = llm.invoke([memory_system, HumanMessage(content=user_input)])
        reply = response.content
        print(f"Agent: {reply}\n")

        # Simple memory extraction: if user stated their name, save it
        if "my name is" in user_input.lower():
            name = user_input.lower().split("my name is")[-1].strip().split()[0].capitalize()
            memory["name"] = name
        if "i like" in user_input.lower():
            preference = user_input.lower().split("i like")[-1].strip()
            memory["likes"] = preference
        if "i am building" in user_input.lower() or "i'm building" in user_input.lower():
            project = user_input.lower().split("building")[-1].strip()
            memory["project"] = project

    except Exception as e:
        print(f"Error: {e}\n")
```

- [ ] **Step 5: First run — introduce yourself**

Run the cell. Tell the agent:
1. "My name is [your name]"
2. "I like building AI products"
3. "quit"

Expected: agent acknowledges each fact. `memory.json` is created.

- [ ] **Step 6: Second run — verify memory persists**

Re-run the same cell without restarting the kernel (or restart and re-run from Task 2 Step 2 onward).

Expected: agent greets you by name and references your preferences without you repeating them.

- [ ] **Step 7: Add "what just changed" callout cell**

Add a markdown cell:

```markdown
### 🔑 What just happened?

| Concept | What it does |
|---|---|
| `memory.json` | State that survives between Python sessions |
| `load_memory()` | Reads prior context at startup |
| Memory injection | Prior context added to system prompt before each call |
| `save_memory()` | Writes updated state on exit |

**Key insight:** The LLM still has no built-in memory. You simulated it by injecting past facts into the prompt. This is how most production agents work at the core.

**Real-world upgrade:** Replace `memory.json` with a database (SQLite, Redis, Postgres) and add semantic search (vector DB) to retrieve only *relevant* memories — not everything at once.
```

- [ ] **Step 8: Commit**

```bash
git add agents_from_scratch.ipynb memory.json
git commit -m "feat: add Section 3 memory agent with persistent memory.json"
```

---

### Task 6: Final polish

**Files:**
- Modify: `agents_from_scratch.ipynb`
- Create: `README.md` (setup instructions only)

- [ ] **Step 1: Add a closing summary cell at end of notebook**

Add a markdown cell:

```markdown
---
## What You Built

| Section | Agent Type | Key Concept |
|---|---|---|
| 1 | Chatbot | LLM + system prompt + message history |
| 2 | Tools Agent | @tool + agentic loop + external data |
| 3 | Memory Agent | External state + context injection |

**Next steps:**
- Wrap Section 1 in a FastAPI endpoint → deployed chatbot
- Add more tools to Section 2 (email, calendar, database)
- Replace `memory.json` in Section 3 with a real database + vector search
```

- [ ] **Step 2: Create `README.md`**

```markdown
# Agents From Scratch

A progressive Jupyter notebook teaching three agent types using LangChain + Groq.

## Setup

1. Install dependencies:
   ```bash
   pip install langchain-groq langchain langgraph tavily-python python-dotenv jupyter
   ```

2. Copy `.env.example` to `.env` and add your keys:
   - `GROQ_API_KEY` — free at [console.groq.com](https://console.groq.com)
   - `TAVILY_API_KEY` — free at [app.tavily.com](https://app.tavily.com)

3. Launch Jupyter and open `agents_from_scratch.ipynb`:
   ```bash
   jupyter notebook
   ```

4. Run all cells top to bottom.
```

- [ ] **Step 3: Run entire notebook top to bottom one final time**

Expected: all cells run without errors, all three agents respond correctly.

- [ ] **Step 4: Final commit**

```bash
git add agents_from_scratch.ipynb README.md
git commit -m "feat: add notebook summary and README setup instructions"
```
