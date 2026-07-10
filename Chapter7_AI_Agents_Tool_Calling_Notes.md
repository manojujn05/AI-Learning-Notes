# Chapter 7 — AI Agents & Tool Calling

---

##  1 — Quick Recap: What We've Covered So Far
```
Chapter 1: LLM = next-token predictor, no memory, no DB access
Chapter 5: RAG = retrieve real data, feed it to the LLM as context
Chapter 6: Vector DB = fast search engine for that retrieved data
```
All of this still describes the LLM as a **passive answer generator** — you ask, it responds. This chapter is about the next leap: **letting the LLM take actions**, not just answer.

---

##  2 — The Problem: LLMs Can't DO Anything By Default
An LLM, on its own, can only produce text. It cannot:
```
❌ Query a real database
❌ Call an API
❌ Search the live web
❌ Run a calculation
❌ Trigger the next step in a workflow
```
It can only **describe** what it thinks should happen — it has no hands.

**Tool Calling** is what gives it hands.

---

##  3 — What is Tool Calling?
> **Tool Calling = your app gives the LLM a list of "tools" (functions) it's allowed to request, and the LLM decides WHEN to ask your app to run one — but your app is the one that actually runs it.**

```
You: "What's the current price of Aluminum 6061?"
   ↓
LLM thinks: "I don't know current prices. I should use the 'get_material_price' tool."
   ↓
LLM outputs: { tool: "get_material_price", input: "Aluminum 6061" }
   ↓
Your backend actually runs that function, gets real data
   ↓
Result sent back to the LLM
   ↓
LLM uses that real result to write its final answer
```
The LLM never runs code itself — it just **requests** that your app run something, then uses the result.

---

##  4 — Concrete Example: RFQ Risk Check
Imagine one step in your project: checking if a requested tolerance is achievable.

```
LLM is given tools:
  - check_manufacturing_limits(material, tolerance)
  - get_historical_quote(similar_specs)
  - calculate_margin(cost, price)

User: "Can we quote this bracket at 0.001mm tolerance in Aluminum 6061?"
   ↓
LLM decides: "I need to check manufacturing limits first."
   ↓
Calls: check_manufacturing_limits("Aluminum 6061", "0.001mm")
   ↓
Your backend runs the real check → returns: "Not achievable, min tolerance is 0.01mm"
   ↓
LLM uses that real result to write:
"This tolerance exceeds our manufacturing capability (min 0.01mm).
 Recommend flagging this as a risk before quoting."
```
Without tool calling, the LLM would just **guess** whether 0.001mm is feasible — possibly wrong. With tool calling, it checks a real system first.

---

##  5 — How the LLM Actually "Decides" to Use a Tool
Nothing magical here — it's still next-token prediction (Chapter 1), just with special training so it recognizes when to output a structured "tool call" instead of a normal sentence.

```
Normal response:  "The sky is blue."
Tool call response: { "tool": "get_weather", "input": "Singapore" }
```
The model was trained on many examples of "when a question needs external data, output a tool call in this format instead of guessing." That pattern becomes just another thing it's learned to predict.

---

##  6 — What is an "AI Agent," Then?
> **An Agent = an LLM + a set of tools + a loop that lets it call tools, look at results, and decide what to do next — repeatedly — until the task is done.**

```
Single LLM call:  Question → Answer (one shot)
Agent:            Question → Think → Call Tool → Get Result →
                   Think again → Call another Tool → Get Result →
                   ... → Final Answer
```
The key difference from a plain chatbot: an agent can take **multiple steps**, using real information at each step, before producing a final answer.

---

##  7 — Example Agent Loop (RFQ Ingestion)
```
Step 1: Read the RFQ document → extract fields (tool: OCR/extraction service)
Step 2: Check extracted material against manufacturing limits (tool: capability check)
Step 3: Search historical quotes for similar jobs (tool: vector search / RAG)
Step 4: Calculate a suggested price using historical margin data (tool: pricing calculator)
Step 5: Compile everything into a review pack (no tool needed — just generate text)
Step 6: Hand off to human for approval
```
Each step may call a different tool, and the agent decides what to do next based on each result — this is the "reasoning loop."

---

##  8 — Multi-Agent Systems (Why Split Into Multiple Agents?)
Instead of one giant agent trying to do everything, split responsibilities — exactly like your project's design:
```
RFQ Ingestion Agent        → only handles raw extraction
Engineering Drawing Agent  → only handles CAD/technical parsing
Manufacturing Capability Agent → only checks feasibility
Commercial Pricing Agent   → only handles pricing logic
Compliance & Risk Agent    → only checks legal/risk issues
Human-in-the-Loop Agent    → manages the final review handoff
```
**Why split them up instead of one mega-agent?**
- Each agent gets a focused, simpler prompt → more reliable
- Easier to test, debug, and improve one piece without breaking others
- Mirrors how a real team would divide this work among specialists

---

##  9 — What is LangGraph, Then? (Named in Your Proposal)
LangGraph is just a library that manages this multi-step, multi-agent flow as a **state machine** — a defined map of "what happens after what."

```
[Ingestion Agent] → [Drawing Agent] → [Capability Agent]
                                            ↓
                          [Risk Agent] ← [Pricing Agent]
                                            ↓
                                [Human Review Agent]
```
- Each box = one agent (one LLM call + its tools)
- Arrows = the defined path of what happens next
- LangGraph tracks the current "state" (all the data collected so far) as it moves between agents, and can even loop back or branch based on results (e.g. if risk is high, route back for another review)

---

##  10 — Tool Calling vs. RAG — Don't Confuse Them
| | RAG (Chapter 5) | Tool Calling |
|---|---|---|
| Purpose | Retrieve relevant text/data for context | Take an action or fetch live/dynamic data |
| Example | "Find similar past quotes" | "Calculate this price," "Check live material cost" |
| Output | Text chunks inserted into the prompt | A function result the LLM uses in its next step |
| Timing | Usually happens once, before generation | Can happen multiple times, mid-conversation, in a loop |

> In practice, a real agent often uses **both** — RAG to pull historical context, and tool calling to check live rules/prices/systems.

---

##  11 — Full Example, Put Together
```
New RFQ arrives
   ↓
Agent 1 (Ingestion): extracts fields from the document
   ↓
Agent 2 (Drawing): parses CAD file for tolerances/materials (tool: CAD parser)
   ↓
Agent 3 (Capability): tool call → check_manufacturing_limits()
   ↓
Agent 4 (Pricing): RAG → retrieve similar historical quotes
                   tool call → calculate_margin()
   ↓
Agent 5 (Risk): tool call → check_compliance_rules()
   ↓
Agent 6 (Human-in-the-Loop): compiles everything into a review pack,
                              routes to a human for final approval
```

---

##  12 — One Sentence to Remember
> **Tool calling gives an LLM "hands" to fetch real data or trigger real actions instead of guessing; an agent is an LLM that loops through multiple tool calls and decisions to complete a multi-step task; a multi-agent system (like LangGraph) simply organizes several focused agents into a defined workflow.**

---

##  13 — What's Next
Next chapter: **Building AI Applications (Backend Integration)** — how all of this (LLM calls, RAG, tool calling, agents) actually gets wired into a real backend (e.g. .NET/NestJS API), so it can be called from a web dashboard like the one in your proposal.
