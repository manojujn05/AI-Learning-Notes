# Chapter 1 (Add-on) — Transformer, Training & Generation
### Simplified Notes

---

## Slide 1 — The Big Question
Are these all part of the Transformer?
- Neural networks, weights, backpropagation, gradient descent, probability calculation, token choice

**Short answer:**
- **Some are part of the Transformer**
- **Some are part of training**
- **Some happen only during generation (answering)**

---

## Slide 2 — Two Phases of an LLM's Life
```
TRAINING PHASE → learns weights using data → Trained Transformer
                                                    ↓
GENERATION PHASE → uses those fixed weights → Answers questions
```
- Training happens once (months of work)
- Generation happens every time you chat with it — **no learning happens here**

---

## Slide 3 — Where Transformer Fits in the AI Family Tree
```
Artificial Intelligence
   → Machine Learning
      → Neural Networks
         → Deep Neural Networks
            → Transformer Architecture
               → LLM (GPT, Claude, Gemini...)
```
- A **Transformer is just a type of neural network** — a specific design

---

## Slide 4 — Weights (Learned Parameters)
- **Yes, part of the Transformer**
- Billions of numbers stored inside the model after training
- Example: `parameter_1 = 0.238`, `parameter_2 = -1.772` ... (billions of these)
- These weights = the model's "knowledge," baked in from training

---

## Slide 5 — Backpropagation & Gradient Descent
- **NOT part of the Transformer itself**
- They are the **teaching method** used only during training

> Analogy: Transformer = student, Backprop/Gradient Descent = teacher.
> The student doesn't contain the teacher.

**How it works during training:**
```
Model guesses wrong → calculate error →
backpropagation finds which weights caused the mistake →
gradient descent nudges those weights →
repeat billions of times
```
- Once training is done, this process is thrown away — only the final weights remain

---

## Slide 6 — Probability Calculation (Which token comes next)
- **Yes, part of the Transformer** — happens at generation time
- Last step of the Transformer produces a probability score for every possible next token

Example:
```
Input: "The capital of France is"
Output scores: Paris 92%, London 3%, Berlin 2%, Tokyo 1%
```
- Produced by the **Output Layer + Softmax** (the final layer of the Transformer)

---

## Slide 7 — Choosing the Token (Decoding)
- **Mostly NOT part of the Transformer** — this is a separate step called **decoding**
- The Transformer only gives probabilities; a separate decoding algorithm picks the actual word

**Decoding methods:**
| Method | What it does |
|---|---|
| Greedy | Always picks the highest-probability token |
| Sampling | Picks somewhat randomly, weighted by probability |
| Temperature | Controls how random/creative the sampling is |

---

## Slide 8 — Full Picture (Training → Generation)
```
TRAINING:
Text data → Tokenizer → Transformer (random weights) →
wrong guess → error → backpropagation → gradient descent →
weights updated → repeat billions of times → Trained Transformer

GENERATION:
User input → Tokenizer → Transformer (fixed learned weights) →
token probabilities → softmax → decoder picks token →
output → repeat until done
```

---

## Slide 9 — Quick Reference Table
| Component | Belongs to | Purpose |
|---|---|---|
| Neural network structure | Transformer | The math/structure itself |
| Attention mechanism | Transformer | Understands relationships between tokens |
| Weights | Transformer | Stores learned knowledge |
| Backpropagation | Training only | Finds what caused mistakes |
| Gradient Descent | Training only | Updates the weights |
| Probability calculation | Transformer (output) | Scores possible next tokens |
| Softmax | Transformer (output) | Converts scores → probabilities |
| Token selection | Decoder (separate step) | Picks the actual next token |

---

## Slide 10 — The One Thing to Never Forget
> **The Transformer does NOT learn while it's answering you.**

When you chat with GPT/Claude:
- ❌ No backpropagation
- ❌ No gradient descent
- ❌ No weight changes

It only does:
```
Input → Transformer (fixed weights) → Probabilities → Pick token → Repeat
```
- All the "learning" already happened months earlier, during training
- Answering = just **using** what it already learned, nothing more
