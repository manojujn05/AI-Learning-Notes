# Chapter 2 — The Mechanics: Tokens → Embeddings → Neurons → Attention
### Simplified Notes

---

## Slide 1 — The Big Picture
Text has to become math before an LLM can do anything with it. The journey is:
```
Text → Tokens (numbers) → Embeddings (meaning vectors) →
Neurons (process the numbers) → Attention (add context) →
Prediction (next token)
```
Each step below is one stage in that pipeline.

---

## Slide 2 — Step 1: Tokenization
- The model has a fixed dictionary (**vocabulary**) — usually 32,000–100,000 entries
- Text gets sliced into pieces and matched to that dictionary

```
"Deep learning" → ["Deep", " learning"]
"Deep"      → Token ID 14203
" learning" → Token ID 4112
```
- These IDs are just lookup numbers — not meaningful on their own yet

---

## Slide 3 — Step 2: Static Embeddings (Giving Numbers Meaning)
- A raw ID like `14203` means nothing to the math — it needs to become a **vector** (list of decimals)
- The model has a giant grid called the **Embedding Weight Matrix**:
  - Rows = every word in the vocabulary (e.g. 50,000)
  - Columns = the "dimension" of meaning (e.g. 4,096 numbers per word)

```
Token ID 14203 → look up row 14203 in the grid →
pull out: [0.15, 0.93, -0.22, ... 0.54]  ← this is "Deep"'s vector
```
- Every number in this grid is a **weight** the model adjusted during training
- This vector is the token's **starting** meaning — before any context is applied

---

## Slide 4 — Step 3: Inside a Neuron (The Basic Building Block)
A neuron does 3 simple things to its inputs:
```
1. Multiply each input by its own weight
2. Add them all up + add a "bias" number
3. Pass the result through an activation function (a filter)
```
Math version:
```
sum = (x1 × w1) + (x2 × w2) + (x3 × w3) + bias
```

- **Weights** = how important each input is
- **Bias** = a nudge up/down, so the neuron isn't stuck at zero
- **Activation function** (e.g. GELU) = decides whether to pass the signal forward or suppress it
  - Without this filter, the whole network could only learn simple straight-line patterns — not language

---

## Slide 5 — Step 4: Self-Attention (Where Context Comes In)
- Normal neurons treat every word the same way, every time
- **Self-Attention** is the special Transformer trick that lets words dynamically affect each other based on context

Each token's vector gets copied and multiplied by 3 different weight matrices, producing 3 new vectors:
| Vector | Meaning |
|---|---|
| **Query (Q)** | What this token is "looking for" |
| **Key (K)** | What this token "offers" |
| **Value (V)** | The actual content this token carries |

```
Token vector ──→ × W_q ──→ Query
             ──→ × W_k ──→ Key
             ──→ × W_v ──→ Value
```

---

## Slide 6 — How Attention Actually Works (Step by Step)
1. Multiply "Deep"'s **Query** by "learning"'s **Key** → get a raw score
2. Do this for every word-pair in the sentence
3. Run all scores through **Softmax** → converts them into clean percentages
   - e.g. "Deep" focuses 85% on "learning," 15% on other words
4. Multiply those percentages by each word's **Value** vector
5. Result: a brand-new, **context-aware** version of the original embedding

**Why this matters:**
```
"bank" next to "money"  → pulled toward a financial meaning
"bank" next to "river"  → pulled toward a geography meaning
```
Same starting word, different final vector — because attention adjusted it based on neighbors.

---

## Slide 7 — Full Pipeline, Numbers Only
```
Text: "AI reads"
   ↓
Token IDs: [342, 891]
   ↓
Embedding Matrix → static vectors for each token
   ↓
Attention (Q, K, V weights) → tokens mix info based on context
   ↓
Neuron layers → multiply, add bias, apply activation, extract patterns
   ↓
Un-embedding → compare final vector back against the whole vocabulary
   ↓
Probabilities for the next token
```

---

## Slide 8 — Key Distinctions to Remember
| Concept | What it is | When it happens |
|---|---|---|
| Tokenization | Splitting text into known chunks | Before any math |
| Embedding | Turning a token ID into a meaning-vector | Right after tokenization (static, from a lookup table) |
| Neuron | Multiply → add bias → filter | Inside every layer |
| Self-Attention | Lets words adjust each other's meaning using context | Inside every Transformer layer |
| Un-embedding | Converts final vector back into token probabilities | Last step, before choosing output |

---

## Slide 9 — One Sentence to Remember
> **Embeddings give each word a starting "meaning" as numbers; attention then rewrites those numbers based on the surrounding words, so the same word can mean different things depending on context — all before a single neuron even does its multiply-add-filter job.**

---

## Slide 10 — Optional Next Topics (from source material)
If you want to go deeper later, these are natural follow-ups:
- **Backpropagation math** — exactly how weights get corrected after a wrong guess
- **Multi-Head Attention** — running the Q/K/V attention process several times in parallel, each "head" catching a different kind of relationship
- **Parameter counts** — how the number of weights compares between big models (like GPT-4) and smaller open-source ones
