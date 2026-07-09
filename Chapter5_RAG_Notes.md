# Chapter 5 — RAG (Retrieval-Augmented Generation)
### Simplified Notes

---

## Slide 1 — The Problem RAG Solves
Recall from Chapter 1: **an LLM cannot read your database.**
```
GymFlow has 500,000 members
Ask GPT: "Show member #45012"
→ GPT has no idea. It was never trained on your data.
```
Also recall from Chapter 4: LLMs answer by generating the **statistically likely shape** of an answer — not by checking real facts. This is why they hallucinate on anything outside their training data.

**RAG fixes both problems** by feeding the model real, relevant data *right before it answers* — instead of relying on what it memorized during training.

---

## Slide 2 — The Core Idea, One Sentence
> **RAG = Look up relevant real information first, then hand it to the LLM as context, so it generates an answer grounded in actual data instead of guessing from memory.**

```
Old way:  Question → LLM guesses from training memory → Answer (maybe wrong)
RAG way:  Question → Search real data → Give LLM the real data + question → Answer (grounded)
```

---

## Slide 3 — Why This Matters for Your RFQ Project
This is exactly the mechanism behind:
- **"94% match to Quote Q-88342"** — the system isn't asking the LLM to remember old quotes, it's *retrieving* the actual matching quote and handing it over
- **Semantic Knowledge Workspace** — searching drawings/SOPs/historical RFQs by meaning, not exact keywords
- **Historical Quotation Repository reuse** — pulling real past pricing/margins into a new quote draft

Without RAG, the AI would just be "making up" plausible-sounding quotes — with RAG, it's citing real historical numbers.

---

## Slide 4 — The RAG Pipeline, Big Picture
```
1. Prepare your documents (chunking)
2. Convert each chunk into an embedding (Chapter 2 concept)
3. Store all embeddings in a vector database
4. When a question comes in, embed the question too
5. Search the vector database for the closest matching chunks
6. Insert those chunks into the LLM's prompt as context
7. LLM generates an answer using that real context
```

---

## Slide 5 — Step 1: Chunking (Preparing Documents)
- Documents are too long to search as one giant block — split into smaller pieces (e.g. paragraphs, or ~200–500 words each)
- Example: a 50-page historical quotation document → split into ~100 small chunks

```
Chunk 12: "Quote Q-88342 — Material: AI-6061-T6, Margin: 28%,
           Note: 4% scrap rate due to thin-wall tolerances..."
```

---

## Slide 6 — Step 2 & 3: Embed Each Chunk, Store in a Vector Database
- Each chunk gets converted into an embedding (a list of numbers capturing its meaning — same concept as Chapter 2, just applied to a whole paragraph instead of one word)
- All these embeddings get stored in a **vector database** (e.g. Azure AI Search, Chroma, FAISS)

```
Chunk 12 → [0.22, -0.81, 0.44, ...]   → stored in vector DB
Chunk 13 → [0.19, -0.76, 0.40, ...]   → stored in vector DB
... (thousands of chunks)
```
Think of the vector database as a giant map where similar-meaning chunks sit close together.

---

## Slide 7 — Step 4 & 5: Search at Question Time
When a new RFQ arrives:
```
New RFQ text: "Aluminum bracket, tight tolerance, similar to past aerospace job"
   ↓
Convert to an embedding too: [0.21, -0.79, 0.43, ...]
   ↓
Compare this vector against ALL stored chunk vectors
   ↓
Find the closest matches (highest similarity)
   ↓
Top match: Chunk 12 (Quote Q-88342) ← 94% similarity
```
This is pure math — comparing how close two vectors are in "meaning space" (Chapter 3's embedding concept, applied at document scale).

---

## Slide 8 — Step 6: Augmenting the Prompt
The retrieved chunk(s) get inserted directly into the prompt sent to the LLM:
```
System: You are a quoting assistant. Use ONLY the reference data below.

Reference Data (retrieved):
"Quote Q-88342 — Material: AI-6061-T6, Margin: 28%,
 Note: 4% scrap rate due to thin-wall tolerances"

User Question:
"Prepare a quote for this new aluminum bracket RFQ."
```
This is the "Augmented" part of Retrieval-**Augmented**-Generation — real data is stitched into the prompt before the model generates anything.

---

## Slide 9 — Step 7: Generation (Now Grounded)
- The LLM now generates its answer, but it's predicting the next token **based on real retrieved data sitting right in its context window** (Chapter 1 concept), not just training memory
- Example output:
```
"Based on similar Quote Q-88342 (28% margin, AI-6061-T6),
 recommend similar margin with adjusted 2026 material pricing.
 Note: expect ~4% scrap allowance due to thin-wall tolerances."
```
- This is dramatically less likely to be hallucinated, because the model is essentially **summarizing real provided text**, not inventing facts from scratch

---

## Slide 10 — Full RAG Flow, Compressed
```
New RFQ
   ↓
Embed the RFQ text
   ↓
Search vector database for similar past chunks
   ↓
Retrieve top matches
   ↓
Insert matches into the LLM prompt (system + retrieved data + question)
   ↓
LLM generates answer, grounded in retrieved real data
   ↓
Human reviews before final approval (Human-in-the-Loop)
```

---

## Slide 11 — RAG vs. No RAG — Quick Comparison
| Without RAG | With RAG |
|---|---|
| LLM answers from training memory only | LLM answers using real, retrieved documents |
| Can't know your company's private data | Can search and use your private data |
| More likely to hallucinate | Grounded in actual retrieved facts |
| No source to verify against | Can cite exactly which document/chunk was used |

---

## Slide 12 — Key Terms Recap
| Term | Meaning |
|---|---|
| Chunking | Splitting documents into smaller searchable pieces |
| Embedding | Turning a chunk of text into a meaning-vector |
| Vector Database | Storage system for embeddings, optimized for similarity search |
| Retrieval | Finding the closest matching chunks to a new query |
| Augmentation | Inserting retrieved chunks into the LLM's prompt |
| Generation | The LLM producing an answer using that grounded context |

---

## Slide 13 — One Sentence to Remember
> **RAG doesn't make the LLM smarter — it makes the LLM's answer grounded, by retrieving real matching data first and handing it over as context before the model generates anything.**

---

## Slide 14 — What's Next
Next chapter: **Vector Databases** (FAISS, Chroma, Azure AI Search) — how these systems actually store and search embeddings efficiently at scale, since a real RFQ repository could have hundreds of thousands of chunks to search through in milliseconds.
