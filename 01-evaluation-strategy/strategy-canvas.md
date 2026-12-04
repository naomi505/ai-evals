# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For the user, Ascend IQ promises to ensure timely access to robust and fair responses so that  VPs and product leaders at large institutions can access market intelligent easily. 

**Top 3 trust metrics:**
- **Latency**, Response speed (P95 / P99). Slow kills engagement.
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **Robustness**, Coherence on messy, adversarial, out-of-scope inputs.

**Why these three:** [Hallucination Rate]: False responses defeats the purpose of this tool and decreases user trust causing retention loss.  
[Robustness]: Since users are across different industries within top companies, the same data will need to interpreted differently and against a plethora of industry specific information, requiring handling of various inputs.
[Latency]: If a response is not given in a few seconds, users may drop off to dig for information instead. 

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Latency
We prioritize Hallucination Rate over Latency because medium latency compared to manually digging up info is not enough to reduce engagement for a B2B solution. Hallucination, however, will break trust prompting users to manually fig up info anyway to cross verify.

### Trade-off 2 · Hallucination Rate ↔ Robustness
We prioritize Hallucination Rate over Robustness because delivering incorrect information to strategists and product leaders to make decisions has more negative consequences than delivering incomplete information or explaining that something can not be answered.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
