# Watch list: three directions that may matter next

> **Not everything here is ready for production. These are the areas to keep an eye on, with an honest note on how mature each one is.**

⏱ ~8 min read
🔗 needs: [Agent standards](/2026-09/week-8/03-agent-standards/)

Sources in this area are often vendor blogs and preprints, so read each claim as "reported". Check dates and adoption before you build on any of this.

## 1. Data agents

A **data agent** is an AI that does analysis work for you: it plans, writes SQL or Python, runs it, looks at the result and decides the next step.

- A [2026 survey paper](https://arxiv.org/html/2602.04261v1) argues the word "data agent" covers very different systems, and sorts them into levels. The lowest are query helpers that answer one question. The higher ones keep state and call SQL, plotting and retrieval tools.
- Vendors ship notebook agents, such as [Databricks' Data Science Agent](https://docs.databricks.com/aws/en/notebooks/ds-agent), that plan work and **ask you to approve each step**.
- The open problem is **multi-step reliability**: you often must see one result before deciding the next step, and agents drift on long analyses (see [Long-horizon agents](/2026-09/week-8/05-long-horizon-agents/)).

**Try it:** take one analysis you did in this course, give it to an agent, and compare its plan with yours. Where did it need you?

## 2. Models that run in your browser

Small language models can now run **inside the browser**, on your own GPU, through WebGPU. Libraries include [WebLLM](https://arxiv.org/html/2412.15803v2), Transformers.js and wllama.

- **Why it matters:** your data never leaves the device, there is no per-call cost, and it works offline.
- **Limit:** quality. Quantised models under about 2 GB are the realistic size on a typical laptop, and their output is weaker than the big hosted models. Use them for narrow jobs such as classifying, extracting or summarising short text, not open-ended reasoning.
- **Maturity:** browser support for WebGPU has been spreading through 2026, but check the current status before you rely on it.

**Try it:** open a WebLLM demo page, load the smallest model and ask it to extract three fields from a short paragraph. Compare with a hosted model.

## 3. Agent payments and commerce

If agents are going to buy things, they need a way to pay safely. Several competing protocols exist, and [comparisons](https://www.fireblocks.com/blog/agentic-payment-protocols-compared) describe them as layers more than rivals:

| Protocol | Idea |
|---|---|
| **x402** (Coinbase) | Put a payment inside an ordinary HTTP request, using stablecoins. |
| **AP2** (Google) | Signed "mandates" that say exactly what an agent may buy. |
| **ACP** (OpenAI and Stripe) | A checkout protocol that works with existing payment systems. |
| **Stripe MPP** | Machine payments built around sessions. |

Maturity is **unsettled**. Sources disagree on which protocol has real transaction volume and which is mostly a partner list. The security lesson holds either way: an agent that can spend money needs **hard limits, an audit trail and a human gate**, just like any other outbound action.

## How to follow this

```text
Pick one direction.  Build the smallest working example.  Write down what surprised you.
Revisit in three months. Check what changed, and what no longer matters.
```
