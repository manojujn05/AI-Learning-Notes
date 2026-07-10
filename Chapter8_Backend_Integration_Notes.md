# Chapter 8 — Building AI Applications (Backend Integration)

---

##  1 — Quick Recap: What We've Built Up So Far
```
Chapter 1: LLM = next-token predictor
Chapter 5: RAG = retrieve real data before answering
Chapter 6: Vector DB = fast search for that data
Chapter 7: Agents/Tools = LLM can trigger real actions
```
All of this lives in **theory** so far. This chapter is about the plumbing: **how do you actually wire this into a real backend** that a web dashboard (like your project's React frontend) can call?

---

##  2 — The Golden Rule: Never Call the LLM API From the Frontend
```
❌ WRONG:
React App → directly calls OpenAI/Azure OpenAI API

✅ CORRECT:
React App → Your Backend API → OpenAI/Azure OpenAI API
```
**Why this matters:**
- Your API key would be exposed in the browser if called directly (huge security risk)
- You lose control over cost, logging, rate limiting, and validation
- Your backend needs to inject RAG context, system prompts, and tool results — logic that must stay server-side

---

##  3 — The Basic Flow (Matches Your Project's Stack)
```
Mobile/Web App (React)
      ↓
Backend API (.NET 8 / NestJS)
      ↓
Build the full prompt:
   - System instructions
   - Retrieved RAG context
   - Conversation history
   - User's message
      ↓
Call Azure OpenAI Service
      ↓
Azure OpenAI returns response (or a tool call request)
      ↓
Backend processes response / runs any requested tool
      ↓
Backend sends final result back to the frontend
```
This is the same flow from Chapter 1, just now showing exactly where YOUR code sits in the middle.

---

##  4 — Step 1: Secure API Key Storage
- Never hardcode API keys in your code or commit them to Git
- Store keys in environment variables or a secrets manager

```
For your project specifically: Azure Key Vault
   ↓
Backend reads the key from Key Vault at runtime
   ↓
Key never appears in source code, logs, or frontend
```

---

##  5 — Step 2: Building the Prompt on the Backend
Your backend is responsible for assembling everything the LLM needs to see:
```csharp
// Simplified example (.NET-style pseudocode)
var systemPrompt = "You are an RFQ quoting assistant...";
var retrievedContext = ragService.Search(userQuery);  // Chapter 5/6
var conversationHistory = chatHistoryService.Get(userId);

var fullPrompt = systemPrompt + retrievedContext + conversationHistory + userQuery;

var response = await azureOpenAIClient.GetCompletion(fullPrompt);
```
The user never sees this assembly happen — they just see the final answer.

---

##  6 — Step 3: Calling the AI Service (API Call Basics)
A typical request to Azure OpenAI / OpenAI looks like this (conceptually):
```json
POST /v1/chat/completions
{
  "model": "gpt-4o",
  "messages": [
    {"role": "system", "content": "You are an RFQ assistant..."},
    {"role": "user", "content": "Quote this bracket RFQ..."}
  ],
  "temperature": 0.2,
  "tools": [ ... available tool definitions ... ]
}
```
- `temperature: 0.2` → low, for consistent business answers (Chapter 1)
- `tools` → the list of functions the model is allowed to request (Chapter 7)

---

##  7 — Step 4: Handling Tool Calls on the Backend
When the LLM responds with a tool call instead of plain text, your backend must actually execute it:
```
LLM response: { "tool": "check_manufacturing_limits", "input": {...} }
      ↓
Backend detects this is a tool call, not a final answer
      ↓
Backend runs the real function: CheckManufacturingLimits(material, tolerance)
      ↓
Backend sends the tool's result back to the LLM
      ↓
LLM uses that result to generate the final response
```
This is a back-and-forth loop — your backend may call the LLM multiple times per user request when tools are involved.

---

##  8 — Step 5: Structured Output (Getting Reliable JSON)
For enterprise apps, you often need the LLM's output in a strict format your code can parse — not free-form text.
```
Prompt instruction: "Respond ONLY with valid JSON matching this schema:
{ customer: string, material: string, quantity: number, deadline: string }"
```
```json
{
  "customer": "Jonathan Wong",
  "material": "Aluminum 6061",
  "quantity": 500,
  "deadline": "2026-08-01"
}
```
- Always validate the JSON before trusting it (models can occasionally produce malformed output)
- Wrap parsing in try/catch and have a fallback (e.g., re-ask the model, or flag for human review)

---

##  9 — Step 6: Streaming Responses (Better User Experience)
Instead of making the user wait for the entire answer, you can stream tokens as they're generated:
```
Backend receives tokens one-by-one from the LLM
      ↓
Backend forwards each token immediately to the frontend
      ↓
User sees the answer "typing out" in real time
```
- Improves perceived speed significantly for longer responses (like a full RFQ review pack)

---

##  10 — Step 7: Logging, Auditing & Cost Control
Every AI call should be logged — this directly maps to your project's **Audit Logs** table (Chapter/Section 16 in your proposal):
```
Log per request:
  - user_id
  - timestamp
  - prompt sent (or a reference/summary of it)
  - tokens used (cost tracking)
  - tool calls made
  - final response
```
- Tokens = cost. Azure OpenAI (and most providers) bill per token, so logging token usage lets you monitor and control spend
- Also critical for compliance — proving what the AI saw and decided, for audit trails

---

##  11 — Step 8: Error Handling & Fallbacks
AI calls can fail or behave unexpectedly — your backend must handle this gracefully:
```
Possible failures:
  - API timeout / rate limit hit
  - Malformed JSON response
  - Tool call requests a function that doesn't exist
  - Low-confidence extraction (needs human review)

Fallback strategy:
  - Retry with backoff
  - Flag the record for manual review (Human-in-the-Loop)
  - Never silently show a broken/hallucinated answer to the user
```

---

##  12 — Full Backend Architecture, Put Together
```
React Frontend
      ↓
.NET 8 Backend API
      ├── Auth/RBAC check (Entra ID)
      ├── Build prompt (system + RAG context + history)
      ├── Call Azure OpenAI
      │      ├── If tool call → execute function → send result back to LLM
      │      └── If final answer → validate/parse structured output
      ├── Log request + tokens + result (Audit Logs)
      └── Return response to frontend (streamed or full)
      ↓
React Frontend displays result → Human reviews/approves
```

---

##  13 — One Sentence to Remember
> **Backend integration is the plumbing that keeps your API keys safe, assembles the right context (RAG + history + system prompt) before every LLM call, executes any tools the model requests, validates the output, and logs everything — the frontend never talks to the AI provider directly.**

---

##  14 — What's Next
Next chapter: **Production Architecture** (Azure OpenAI, AI Search, LangGraph, PostgreSQL/Azure SQL, Redis) — how all these backend pieces scale, stay secure, and perform reliably under real enterprise load, tying together everything from Chapters 1–8.
