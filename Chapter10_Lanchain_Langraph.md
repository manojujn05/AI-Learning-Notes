# LangChain vs LangGraph — Simple Notes

![LangChain vs LangGraph flow diagram](langchain_vs_langgraph_diagram.png)

## 🧩 LangChain (The Connector)

An AI model alone is just a "brain" — it can't search the web, read your files, or use a database. LangChain gives it the connecting pieces (like Lego bricks) to plug into tools, files, and APIs.

**Example:** You have a 500-page PDF and want an AI to answer questions from it.
LangChain loads the PDF → breaks it into small parts → feeds it to the AI → gives you the answer.

---

## 🕸️ LangGraph (The Coordinator)

LangChain normally works in a straight line: Input → AI → Output.
LangGraph lets the AI loop back, check its own work, and fix mistakes — like a manager overseeing a workflow. This is what makes an "AI Agent" possible.

**Example:** You ask AI to write a Python script.
1. AI writes the code.
2. LangGraph tests the code.
3. If it fails, LangGraph tells the AI: "This broke — fix it."
4. This repeats until the code works, then it's shown to you.

---

## ⚖️ Quick Difference

| | LangChain | LangGraph |
|---|---|---|
| Flow | Straight line (Input → AI → Output) | Loops, branches, can go back and fix things |
| Best for | Simple, one-direction pipelines | Complex tasks needing memory, decisions, multiple agents |
| Feels like | One employee doing a task alone | A team of employees coordinating and double-checking work |

---

## 🤝 Why LangGraph is used for multi-agent systems

**LangChain = one path, one direction**
It's built for a single AI following one line. There's no built-in way for it to hand off work to another AI or loop back and forth. It can't naturally manage multiple agents talking to each other.

**LangGraph = a map, not a line**
LangGraph lets you build a "graph" — like a flowchart where each AI agent is its own stop (a node). This naturally supports:

- **Multiple agents** — each agent is its own node (Researcher, Writer, Reviewer, etc.)
- **Passing control** — one agent hands off the task to another
- **Loops** — agents check each other's work and send it back for fixes
- **Shared memory** — all agents can see what's been done so far, not just their own step

**Simple analogy:**
- LangChain = one employee doing a task alone, step by step.
- LangGraph = a team of employees who talk to each other, double-check work, and loop back — like a real office with a manager coordinating everyone.

---

## 📝 Bottom line

- **LangChain** → good for one agent, simple, straightforward jobs
- **LangGraph** → needed when you have multiple agents, loops, checks, or decision-making involved