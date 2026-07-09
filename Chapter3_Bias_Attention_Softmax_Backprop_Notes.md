# Chapter 3 — Bias, Attention (Q/K/V), Softmax & Backpropagation
### Worked Examples, Simplified Notes

---

## Slide 1 — Where We Are in the Pipeline
```
Text → Token IDs → Embedding Matrix (static vectors) →
Attention (Q, K, V) → Neuron layers (weights + bias + activation) →
Un-embedding → Probabilities for next token
```
This chapter zooms into 4 pieces: **Bias, Attention (Q/K/V), Softmax, Backpropagation**

---

## Slide 2 — Bias (The Simple One)
A neuron does:
```
output = (input × weight) + bias
```
Bias = a fixed number added on top, so the neuron isn't forced to output 0 when inputs are 0.

**Example:**
```
input = 0, weight = 5
Without bias: sum = 0 × 5 = 0        ← stuck at zero
With bias(2): sum = (0 × 5) + 2 = 2  ← can still "fire"
```
> Analogy: bias is like a thermostat's baseline — even at zero input, it can still decide to turn on.

---

## Slide 3 — Attention (Q/K/V) — Setup
Self-Attention lets words dynamically adjust each other's meaning, based on context — unlike normal neurons, which treat every word the same way every time.

Each token's vector is copied and multiplied by 3 separate weight matrices:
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

## Slide 4 — Attention Example: "AI reads"
Toy embeddings (2 numbers instead of real thousands, just to do it by hand):
```
"AI"    → [1, 0]
"reads" → [0, 1]
```

**Step 1 — Create Q, K, V** (using simple toy weight matrices)
```
"AI":    Q_AI = [1, 0]   K_AI = [1, 0]   V_AI = [2, 0]
"reads": Q_reads = [0,1] K_reads = [0,1] V_reads = [0, 2]
```

**Step 2 — Score "AI" against every word (dot product of Query · Key)**
```
Score(AI, AI)    = (1×1)+(0×0) = 1
Score(AI, reads) = (1×0)+(0×1) = 0
```

---

## Slide 5 — Softmax: Turning Scores into Percentages
Softmax's job: convert raw scores into percentages that sum to 100%, keeping the biggest score dominant.

```
Raw scores: [1, 0]
Softmax →   [73%, 27%]
```
So "AI" pays **73% attention to itself, 27% to "reads."**

Another example, standalone:
```
Raw scores:  [2, 1, 0]
Softmax:     [67%, 24%, 9%]
```
Bigger numbers get pushed higher, smaller ones squashed down — but nothing hits a hard 0% or 100%.

---

## Slide 6 — Mixing the Values (Finishing the Attention Step)
Multiply each word's Value by its attention percentage, then add them up:
```
New "AI" vector = 0.73 × V_AI + 0.27 × V_reads
                = 0.73×[2,0] + 0.27×[0,2]
                = [1.46, 0] + [0, 0.54]
                = [1.46, 0.54]
```
This is the new, **context-aware** version of "AI" — no longer just its own isolated value, now blended with relevant context from "reads."

> Real-world version: in "AI reads books," the word "reads" would pull context from both "AI" (the subject) and "books" (the object) — producing a vector that reflects *reading being done by AI, to books*, not just the dictionary meaning of "reads" alone.

---

## Slide 7 — Backpropagation: The Idea (Not Full Calculus)
Backprop only happens during **training** — never while the model is answering you.

**Step 1 — Make a wrong guess**
```
Input: "The sky is"
Model predicts: "green"   (correct answer: "blue")
```

**Step 2 — Measure the error**
A "loss function" gives a bigger number for a bigger mistake.

**Step 3 — Backpropagation: trace the error backward through the layers**
```
Output layer   → how much did THIS layer's weights cause the error?
     ↓ (send blame backward)
Middle layer   → how much did THIS layer's weights cause the error?
     ↓ (send blame backward)
Embedding layer → how much did THIS layer's weights cause the error?
```
For every single weight, this calculates a **gradient**: *"if I nudge this weight up slightly, does the error get better or worse, and by how much?"*

---

## Slide 8 — Gradient Descent: Actually Updating the Weights
```
new_weight = old_weight − (learning_rate × gradient)
```
- Gradient says "worse if increased" → weight nudged down
- Gradient says "better if increased" → weight nudged up
- `learning_rate` = a small number (e.g. 0.001) controlling step size, so it doesn't overcorrect

**The full training loop:**
```
Guess → measure error → backprop finds blame → gradient descent adjusts weights →
guess again → slightly less wrong → repeat billions of times, across billions of examples
```
Over enough repetitions, weights settle so "The sky is ___" reliably predicts "blue" — not memorized, but learned from consistent patterns across millions of similar examples.

---

## Slide 9 — Quick Reference Table
| Concept | One-line meaning | When it happens |
|---|---|---|
| Bias | A nudge added to a neuron's output so it's not stuck at zero | Every neuron, every time |
| Query (Q) | What a token is looking for | Inside attention, every layer |
| Key (K) | What a token offers | Inside attention, every layer |
| Value (V) | The actual content a token carries | Inside attention, every layer |
| Softmax | Converts raw scores into clean percentages | After scoring, in attention & final output |
| Backpropagation | Traces the error backward to find which weights caused it | Training only |
| Gradient Descent | Uses that trace to nudge weights in the right direction | Training only |

---

## Slide 10 — One Sentence to Remember
> **Attention figures out, per word, how much to "borrow" from every other word (via Query/Key scoring + Softmax), then blends in that borrowed meaning (via Value) — while backpropagation and gradient descent are the offline process that taught all those weights to produce useful scores in the first place.**
