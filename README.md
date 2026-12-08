### Tushar Malali

Software engineer on the founding team at **Neural Forge Technologies** (Bengaluru), building
**[MemX](https://play.google.com/store/apps/details?id=com.nft.memx)**, an AI memory app, and
**[Agent Ethan](https://memx.app/agent-ethan/about/)**, an on-device agent that carries out multi-step phone tasks.

There I work on the agent's execution harness, multi-stage LLM pipelines, subscriptions and payments, and telemetry,
and I cut our Gemini API spend by 70%. Before that, as an intern at **Hyperface**, I worked on the lending core
(billing, EMI, days-past-due; ingestion at 35K+ transactions a day) and built Hermes, an on-prem assistant on local
LLMs so financial data never left the network.

**Public work**

- **[reconcile](https://github.com/harutoNaiz/reconcile)**: matches bank credits and Razorpay/Stripe webhooks to
  invoices on a double-entry ledger. Rules refuse when ambiguous, an LLM agent only proposes, a person approves.
  Evaluated against no-LLM baselines, with a chaos table for webhook delivery and an MCP server without an approve tool.
- **[tool-shortlist](https://github.com/harutoNaiz/tool-shortlist)**: which of Stripe's 612 API operations should an
  agent see? Cheap CPU-only shortlists measured on 329 user-language requests, then rechecked on 88 real Stack Overflow
  questions: the setup that gets 88% top-10 recall on its own requests gets 61% and 53% on two random draws of them.
- **[intent-router](https://github.com/harutoNaiz/intent-router)**: a TF-IDF classifier answers the requests it is sure
  about and sends the rest to an LLM. The cost/accuracy curve on CLINC150 (cheap tier 84.9%, 1.7 ms p95, no API
  cost); the LLM tier is built, its run is still to come.
- **[graph-stream-summarization](https://github.com/harutoNaiz/Distributed-Graph-Stream-Summarization-using-Pattern-and-Rank-Based-Sketch-on-Apache-Spark)**:
  graph-stream sketch on Spark and Kafka, 92% less memory, 10M+ edges, sub-50 ms reachability queries.

**Work with:** Python, Java/Spring Boot, TypeScript, Postgres · LLM APIs, tool calling, evals · payments
(Play Billing, Razorpay) · Docker, CI
