### Tushar Malali

Software engineer on the founding team at **Neural Forge Technologies** (Bengaluru), building
**[MemX](https://play.google.com/store/apps/details?id=com.nft.memx)**, an AI memory app, and
**[Agent Ethan](https://memx.app/agent-ethan/about/)**, an on-device agent that carries out multi-step phone tasks.

There I work on the agent's execution harness, multi-stage LLM pipelines, subscriptions and payments, and telemetry,
and I cut our Gemini API spend by 70%. Before that, as an intern at **Hyperface**, I worked on the lending core
(billing, EMI, days-past-due; ingestion at 35K+ transactions a day) and built Hermes, an on-prem assistant on local
LLMs so financial data never left the network.

**Public work**

- **[reconcile](https://github.com/harutoNaiz/reconcile)**: bank-to-invoice matching on a double-entry ledger that
  sends doubts to a person: **0 wrong matches on 261 synthetic credits**, 37 sent for review instead of guessed.
- **[toolcall-lab](https://github.com/harutoNaiz/toolcall-lab)**: small open models on a payments API, scored on what
  they did: **fixing llama3.2's argument types made it unsafe, 0% → 18%**.
- **[tool-shortlist](https://github.com/harutoNaiz/tool-shortlist)**: which of Stripe's 612 API operations should an
  agent see? **88% top-10 recall on our own requests, 53-61% on real Stack Overflow questions.**
- **[intent-router](https://github.com/harutoNaiz/intent-router)**: a cheap classifier first, an LLM only when unsure:
  **for 98.2% of the unsure requests the right intent is in its top 10** (LLM tier built, not yet run).
- **[graph-stream-summarization](https://github.com/harutoNaiz/Distributed-Graph-Stream-Summarization-using-Pattern-and-Rank-Based-Sketch-on-Apache-Spark)**:
  graph-stream sketch on Spark and Kafka, 92% less memory, 10M+ edges, sub-50 ms reachability queries.

**Open-source:** open PRs to [intuit/fasteval](https://github.com/intuit/fasteval):
[#49](https://github.com/intuit/fasteval/pull/49) (optional expected tools were scored as required matches) and
[#50](https://github.com/intuit/fasteval/pull/50) (docs: Azure OpenAI and Ollama judges).

**Work with:** Python, Java/Spring Boot, TypeScript, Postgres · LLM APIs, tool calling, evals · payments
(Play Billing, Razorpay) · Docker, CI
