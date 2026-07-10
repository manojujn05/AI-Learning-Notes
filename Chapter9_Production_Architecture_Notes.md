# Chapter 9 — Production Architecture
### Azure OpenAI, AI Search, LangGraph, Azure SQL, Redis

---

##  1 — Why This Chapter Exists
Everything in Chapters 1–8 works fine for **one user, one request**. Production means:
```
Hundreds of users, submitting RFQs simultaneously,
expecting fast, secure, reliable answers — every single time.
```
This chapter is about the extra layer of engineering needed to make all previous concepts hold up under real load.

---

##  2 — The Full Stack, All Chapters Combined
```
React Frontend
      ↓
.NET 8 Backend API (Chapter 8)
      ↓
   ┌─────────────┬──────────────┬─────────────┬─────────────┐
   ↓             ↓              ↓             ↓             ↓
Azure OpenAI  Azure AI Search  LangGraph   Azure SQL      Redis
(Chapters     (Chapter 6,      (Chapter 7,  Database      (caching,
 1-4)         RAG retrieval)    orchestrator) (storage)    speed layer)
```
Each piece below solves a specific production problem.

---

##  3 — Problem 1: The AI Call is Slow and Expensive
**Solution: Redis (caching layer)**
- Redis is a super-fast, in-memory data store — think of it as short-term memory sitting in front of your slower systems
- Common use in this architecture:
```
Same RFQ text embedded before? → check Redis cache first
   ↓ (cache hit)
Return cached embedding instantly, skip calling Azure OpenAI again
   ↓ (cache miss)
Generate embedding fresh, store it in Redis for next time
```
- Also used to cache: frequent AI responses, session/chat history, rate-limit counters
- **Why it matters:** every Azure OpenAI call costs money and takes time — Redis avoids repeating identical work

---

##  4 — Problem 2: Too Many Requests at Once (Rate Limits)
Azure OpenAI (like all LLM providers) has request-per-minute and token-per-minute limits.
```
100 estimators submit RFQs at 9am Monday morning
   ↓
Without control: requests pile up, some fail, users see errors
   ↓
With control: backend uses a QUEUE (e.g. Azure Service Bus)
```
```
Request comes in → added to queue → processed in order,
respecting Azure OpenAI's rate limits → user notified when ready
```
- Redis is often used here too, to track "how many requests has this user/org made in the last minute?"

---

##  5 — Problem 3: Scaling the Backend Itself
**Solution: Auto-scaling App Services (from your proposal's Section 14)**
```
Low traffic (night)  → 1-2 backend instances running
High traffic (peak)  → Azure automatically spins up more instances
```
```
Load Balancer (Azure Application Gateway)
      ↓
   ┌────────┬────────┬────────┐
Instance 1  Instance 2  Instance 3  ... (scales up/down automatically)
```
- Each instance is stateless (doesn't store data itself) — all real data lives in Azure SQL / Redis / Blob Storage, so any instance can handle any request

---

##  6 — Problem 4: Where Does All the Data Actually Live?
**Solution: Azure SQL Database (structured data) + Blob Storage (files)**

Recall the RFQ data model from your proposal (Section 16):
```
Users → RFQs → Document_Versions → Extracted_Fields → Risk_Register → Audit_Logs
```
```
Azure SQL Database stores:
  - Structured records (RFQ status, extracted fields, risk scores)
  - Relationships between them (foreign keys)

Azure Blob Storage stores:
  - The actual files (PDFs, CAD drawings, historical quote documents)
```
- SQL = for anything you need to query, filter, join, or report on
- Blob = for large, unstructured files themselves

---

##  7 — Problem 5: Searching Across Hundreds of Thousands of Documents
**Solution: Azure AI Search (from Chapter 6)**
```
All chunked/embedded documents → stored in Azure AI Search's hybrid index
   ↓
New RFQ arrives → hybrid search (keyword + vector) runs in milliseconds
   ↓
Top matches retrieved → fed into the LLM as RAG context
```
- This is a **managed service** — Microsoft handles the scaling, indexing, and availability, so you don't manage search servers yourself

---

##  8 — Problem 6: Coordinating Multiple AI Agents Reliably
**Solution: LangGraph (from Chapter 7), running as a managed state machine**
```
Ingestion Agent → Drawing Agent → Capability Agent → Pricing Agent →
Risk Agent → Human Review Agent
```
In production, LangGraph needs to:
- **Track state reliably** — if the process crashes mid-way, it should resume, not restart from scratch
- **Handle failures per-agent** — if the Pricing Agent's tool call fails, retry just that step, not the whole pipeline
- **Log every transition** — for the Audit Logs table, so managers can trace exactly which agent did what, when

```
State saved after each agent step → if server restarts,
LangGraph resumes from the last completed step, not from zero
```

---

##  9 — Problem 7: Keeping Everything Secure
**Solution: Zero-trust networking + centralized identity (from your proposal's Section 6)**
```
Azure Application Gateway (WAF) — blocks malicious traffic at the edge
      ↓
Private VNet — Azure OpenAI, AI Search, SQL, Redis are NOT publicly
                accessible; only reachable from inside your Azure network
      ↓
Microsoft Entra ID — every user request is authenticated + authorized
                     (RBAC: Admin / Reviewer / View-Only)
      ↓
Azure Key Vault — API keys and secrets never live in code; fetched
                  securely at runtime
```
- Nothing here is optional in an enterprise system handling confidential quotes/pricing/engineering data

---

##  10 — Problem 8: Knowing When Something Breaks
**Solution: Azure Monitor + Application Insights (observability)**
```
Every request logs:
  - Response time (latency)
  - Errors / failures
  - Token usage (cost tracking)
  - Which agent/tool was running when something failed
```
```
Dashboard shows: "Pricing Agent tool calls are timing out 15% of the time"
   ↓
Team investigates and fixes before it becomes a bigger problem
```
- This is what powers the "system confidence scores" and dashboards mentioned in your proposal

---

##  11 — Putting It All Together: One Full Request, Start to Finish
```
1. User submits RFQ via React frontend
2. Request hits Azure Application Gateway (WAF check)
3. .NET Backend authenticates user via Entra ID (RBAC)
4. Backend checks Redis cache (has this exact document been processed?)
5. If not cached: LangGraph pipeline starts
      a. Ingestion Agent extracts fields
      b. Drawing Agent parses CAD data
      c. Capability Agent calls a tool to check manufacturing limits
      d. Pricing Agent runs RAG search (Azure AI Search) for similar
         historical quotes, then calls a pricing calculation tool
      e. Risk Agent checks compliance rules
6. Each agent's state is saved (so it can resume if something fails)
7. Structured results are written to Azure SQL; files stay in Blob Storage
8. Every step logged to Audit Logs (Application Insights + SQL)
9. Final review pack sent back to frontend for human approval
10. Approved result cached in Redis for faster access next time
```

---

##  12 — Quick Reference: Which Piece Solves Which Problem
| Component | Problem It Solves |
|---|---|
| Azure OpenAI | Generates text, embeddings, tool-call decisions (Ch 1-4) |
| Azure AI Search | Fast hybrid search across huge document sets (Ch 6) |
| LangGraph | Reliable multi-agent orchestration + state tracking (Ch 7) |
| Azure SQL | Structured, queryable, relational data storage |
| Blob Storage | Storing the actual files (PDFs, CAD, documents) |
| Redis | Caching, speed, rate-limit tracking |
| Entra ID + Key Vault | Authentication, authorization, secret security |
| App Gateway + WAF | Edge security, blocking malicious traffic |
| Azure Monitor | Observability — knowing what's slow/broken/costly |

---

##  13 — One Sentence to Remember
> **Production architecture isn't new AI concepts — it's the same LLM, RAG, and agent ideas from Chapters 1-8, wrapped in caching (Redis), reliable orchestration (LangGraph), secure networking (Entra ID/Key Vault/VNet), scalable storage (Azure SQL/Blob), and observability (Azure Monitor) so it works correctly for hundreds of users at once, not just one.**

---

##  14 — You've Now Covered the Full Learning Path
```
✅ Ch 1: What is an LLM?
✅ Ch 2: Tokens, Embeddings & Transformers
✅ Ch 3: Bias, Attention (Q/K/V), Softmax, Backpropagation
✅ Ch 4: How LLMs generate complex answers
✅ Ch 5: RAG (Retrieval-Augmented Generation)
✅ Ch 6: Vector Databases (FAISS, Chroma, Azure AI Search)
✅ Ch 7: AI Agents & Tool Calling
✅ Ch 8: Backend Integration
✅ Ch 9: Production Architecture
```
This is genuinely the full conceptual foundation needed to understand — and start building — the system described in your RFQ proposal. From here, the best next step is applying it: build the small end-to-end pipeline suggested back in Chapter 1 (single extraction script → add RAG → add one tool call → add basic logging), rather than reading further theory.
