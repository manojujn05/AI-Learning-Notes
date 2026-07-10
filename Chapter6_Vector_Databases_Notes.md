# Chapter 6 — Vector Databases (FAISS, Chroma, Azure AI Search)

---

##  1 — Quick Recap: Why We Need This
From Chapter 5 (RAG), every chunk of text becomes an embedding — a list of numbers representing meaning.

```
Chunk 12 → [0.22, -0.81, 0.44, ...]
Chunk 13 → [0.19, -0.76, 0.40, ...]
... (potentially hundreds of thousands of chunks)
```

**The new problem:** how do you search through hundreds of thousands of these number-lists, fast, to find the closest matches?
That's exactly what a **vector database** is built for.

---

##  2 — What a Vector Database Actually Does
A normal database searches by exact match or keyword:
```
SELECT * FROM quotes WHERE material = 'Aluminum'
```

A vector database searches by **similarity** — "which stored vectors are numerically closest to this new vector?"
```
Find the 5 chunks whose embeddings are closest to: [0.21, -0.79, 0.43, ...]
```
- Regular database = exact match
- Vector database = "closest meaning" match

---

##  3 — The Core Concept: Distance in "Meaning Space"
Recall Chapter 2 — similar-meaning words/chunks sit close together in this number-space.

```
"Aluminum bracket, tight tolerance"     → [0.21, -0.79, 0.43]
"Aluminum bracket, aerospace grade"     → [0.22, -0.78, 0.44]  ← very close
"Chocolate cake recipe"                 → [0.95, 0.10, -0.60]  ← very far
```
A vector database's whole job: given a new vector, quickly find the closest existing ones — out of potentially millions.

---

##  4 — Why Not Just Compare Every Vector One-by-One?
- Comparing a new query against every single stored vector (brute-force) works fine for a few thousand chunks
- But at 500,000+ chunks, brute-force comparison becomes slow
- Vector databases use clever indexing structures (e.g. approximate nearest-neighbor algorithms) to skip most of the data and still find near-perfect matches, in milliseconds

> Think of it like a library that's been pre-organized by topic, instead of checking every single book on every shelf.

---

##  5 — Meet FAISS
**FAISS** (Facebook AI Similarity Search) — an open-source library, not a full "database" service.

- Runs locally, in your own code (Python/etc.)
- Extremely fast for pure similarity search
- No built-in server, no user accounts, no cloud hosting — just a search engine you embed inside your app
- Great for: prototyping, learning, small-to-medium projects, or when you want full control

```
Your app → loads FAISS index into memory → searches vectors → returns matches
```

---

##  6 — Meet Chroma
**Chroma** — an open-source vector database, a step up from FAISS in convenience.

- Built specifically for AI/LLM applications (RAG use cases)
- Simple to set up locally, stores data persistently (not just in memory)
- Handles the "store chunks + their metadata + their embeddings" workflow more cleanly than raw FAISS
- Great for: early-stage development, small teams, local testing before going to full cloud infrastructure

```
Chroma stores: chunk text + embedding + metadata (e.g. source doc, date)
   ↓
Query in → Chroma returns closest matching chunks + their original text
```

---

##  7 — Meet Azure AI Search
**Azure AI Search** — a full, managed, enterprise-grade cloud search service (this is what your RFQ proposal specifies).

- Combines **keyword search** (traditional) + **vector search** (embeddings) = "hybrid search"
- Fully managed by Microsoft — scales automatically, integrates with Azure security (Entra ID, RBAC), no server management
- Built for production enterprise systems handling large volumes, multiple languages, and strict access control

```
Hybrid Search = Keyword Match + Vector Similarity Match
              → combined, re-ranked results
```

---

##  8 — Why Hybrid Search Matters (Azure AI Search's Big Advantage)
Pure vector search alone can sometimes miss exact terms that matter (e.g. exact part numbers, specific material codes).

```
Query: "AI-6061-T6 bracket"

Keyword search alone   → finds exact matches for "AI-6061-T6"
Vector search alone    → finds conceptually similar brackets, might miss exact code
Hybrid search          → finds BOTH: exact code matches AND conceptually similar ones
```
This is exactly why the proposal uses Azure AI Search — RFQs often need both exact technical matching (tolerances, material codes) and conceptual matching (similar past jobs).

---

##  9 — Side-by-Side Comparison
| Feature | FAISS | Chroma | Azure AI Search |
|---|---|---|---|
| Type | Library (embed in your code) | Open-source vector DB | Managed cloud service |
| Setup | Local, code-only | Local or small server | Fully managed by Microsoft |
| Search type | Vector only | Vector only | Hybrid (keyword + vector) |
| Scaling | Manual, you manage it | Manual, limited | Automatic, enterprise-scale |
| Security/RBAC | None built-in | Minimal | Full Entra ID / RBAC integration |
| Best for | Learning, prototypes | Small-medium apps | Production enterprise systems |

---

##  10 — Where This Fits in Your RFQ Project
```
Historical RFQs, CAD metadata, SOPs, quotations
        ↓
   Chunked & embedded
        ↓
   Stored in Azure AI Search (hybrid index)
        ↓
New RFQ arrives → embedded → hybrid search runs
        ↓
Top matching historical quotes/documents retrieved
        ↓
Fed into the LLM as context (RAG, Chapter 5)
        ↓
Grounded, human-reviewed quote draft produced
```

---

##  11 — Practical Learning Path (Suggested)
1. **Start with Chroma or FAISS locally** — cheap, fast to experiment, no cloud setup needed
2. Build a tiny RAG pipeline end-to-end on your own machine (a handful of sample documents)
3. Once the concept clicks, move to **Azure AI Search** for the real client-facing build — same core idea, just production-grade and integrated with your Azure ecosystem

> You don't need to master all three — understand the *concept* once (via FAISS/Chroma), then apply it to Azure AI Search for the actual project.

---

##  12 — One Sentence to Remember
> **A vector database is just a specialized search engine for "meaning" — instead of matching exact words, it finds the stored embeddings that sit closest to your new query's embedding, fast, even across millions of documents.**

---

##  13 — What's Next
Next chapter: **AI Agents & Tool Calling** — how an LLM goes from "just answering a question" to actually taking actions (like running a search, calling an API, or triggering the next step in a workflow) — the concept behind your project's multi-agent LangGraph design.
